# GUIDE DÉPLOIEMENT ANSIBLE PRA - CONTEXTE VM

**Important** : Vous êtes actuellement sur une **VM VirtualBox Debian 13**.  
Le playbook Ansible doit être déployé sur le **SERVEUR PHYSIQUE** qui héberge les VMs.

---

## 🎯 COMPRENDRE L'ARCHITECTURE

### Situation actuelle

```
┌─────────────────────────────────────────────────────────────┐
│ SERVEUR PHYSIQUE (École IRIS Nice)                         │
│ ┌─────────────────────────────────────────────────────┐     │
│ │ VIRTUALBOX / KVM                                    │     │
│ │                                                     │     │
│ │ ┌─────────────────────────────────────┐             │     │
│ │ │ VM Debian 13 (VOUS ÊTES ICI ✋)      │             │     │
│ │ │ - Tests manuels PRA                 │             │     │
│ │ │ - OpenLDAP installé                 │             │     │
│ │ └─────────────────────────────────────┘             │     │
│ │                                                     │     │
│ │ ┌─────────────────────────────────────┐             │     │
│ │ │ VM Étudiant 01                      │             │     │
│ │ └─────────────────────────────────────┘             │     │
│ │                                                     │     │
│ │ ┌─────────────────────────────────────┐             │     │
│ │ │ VM Étudiant 02...15                 │             │     │
│ │ └─────────────────────────────────────┘             │     │
│ └─────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Où déployer Ansible ?

**❌ PAS sur votre VM actuelle** (vous êtes à l'intérieur)  
**✅ SUR le serveur physique** qui héberge les VMs

---

## 📋 OPTION 1 : DÉPLOIEMENT SUR SERVEUR PHYSIQUE (RECOMMANDÉ)

### Étape 1 : Transférer fichiers vers serveur physique

Depuis votre **PC Windows** (où sont les fichiers) :

```powershell
# Si serveur physique accessible en SSH
scp C:\Users\remss\Desktop\BTS\RP-2-PRA\ansible-pra-tests.yml root@serveur-physique:/tmp/
scp C:\Users\remss\Desktop\BTS\RP-2-PRA\ansible-templates-pv-test-pra.md.j2 root@serveur-physique:/tmp/
```

Ou **copie manuelle** :
1. Copier fichiers sur clé USB
2. Insérer sur serveur physique
3. Copier dans `/tmp/`

### Étape 2 : Se connecter au serveur physique

```bash
# Depuis votre PC ou depuis la VM
ssh root@ip-serveur-physique
# Ou accès console physique directe
```

### Étape 3 : Installer Ansible sur serveur physique

```bash
# Sur le SERVEUR PHYSIQUE
sudo apt update
sudo apt install -y ansible python3-pip postfix mailutils

# Vérifier version
ansible --version
# Doit afficher: ansible [core 2.14+]
```

### Étape 4 : Créer structure répertoires

```bash
# Sur le SERVEUR PHYSIQUE
sudo mkdir -p /etc/ansible/templates
sudo mkdir -p /var/log/pra-tests
sudo mkdir -p /var/pra/pv
sudo mkdir -p /backup

# Permissions
sudo chmod 755 /var/log/pra-tests
sudo chmod 755 /var/pra/pv
```

### Étape 5 : Copier playbook et template

```bash
# Sur le SERVEUR PHYSIQUE
sudo cp /tmp/ansible-pra-tests.yml /etc/ansible/pra-tests.yml
sudo cp /tmp/ansible-templates-pv-test-pra.md.j2 /etc/ansible/templates/pv-test-pra.md.j2

# Permissions sécurisées
sudo chmod 600 /etc/ansible/pra-tests.yml
sudo chmod 644 /etc/ansible/templates/pv-test-pra.md.j2
```

### Étape 6 : Adapter variables playbook

**⚠️ IMPORTANT : Modifier les variables selon votre environnement**

```bash
# Éditer playbook
sudo nano /etc/ansible/pra-tests.yml
```

Modifier section `vars:` :

```yaml
vars:
  # Configuration VM KVM
  vm_name: "vm-debian-test"           # ⚠️ CHANGER avec nom réel VM à tester
  vm_backup_path: "/backup/vm-debian-test.xml"
  vm_disk_backup: "/backup/vm-debian-test.qcow2"
  
  # Configuration OpenLDAP
  ldap_base_dn: "dc=iris-nice,dc=local"  # ⚠️ Adapter à votre domaine
  
  # Email
  email_to: "yan@iris-nice.fr"        # ⚠️ Email réel destinataire
```

### Étape 7 : Créer backups de test

```bash
# Sur le SERVEUR PHYSIQUE

# 1. Backup VM (choisir une petite VM pour tests)
virsh list --all
# Choisir une VM test, exemple: vm-etudiant-01

# Créer backup XML
virsh dumpxml vm-etudiant-01 > /backup/vm-etudiant-01.xml

# Backup disque (si VM arrêtée)
cp /var/lib/libvirt/images/vm-etudiant-01.qcow2 /backup/vm-etudiant-01.qcow2

# 2. Backup OpenLDAP (si installé sur serveur physique)
sudo slapcat -l /backup/openldap-backup.ldif
```

### Étape 8 : Test manuel playbook

```bash
# Sur le SERVEUR PHYSIQUE

# Test syntaxe YAML
sudo ansible-playbook /etc/ansible/pra-tests.yml --syntax-check

# Test dry-run (sans exécution)
sudo ansible-playbook /etc/ansible/pra-tests.yml --check

# Exécution réelle (verbose)
sudo ansible-playbook /etc/ansible/pra-tests.yml -vvv
```

### Étape 9 : Vérifier résultats

```bash
# Sur le SERVEUR PHYSIQUE

# 1. Vérifier PV généré
ls -lh /var/pra/pv/
cat /var/pra/pv/PV-Test-PRA-$(date +%Y-%m-%d).md

# 2. Vérifier logs JSON
cat /var/log/pra-tests/vm-result-$(date +%Y-%m-%d).json
cat /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json

# 3. Vérifier email envoyé
sudo tail -20 /var/log/mail.log

# 4. Vérifier VM restaurée
virsh list --all
virsh domstate vm-etudiant-01  # Doit être "running"
```

### Étape 10 : Configurer cron mensuel

```bash
# Sur le SERVEUR PHYSIQUE

sudo tee /etc/cron.d/pra-tests <<'EOF'
# Tests PRA automatisés mensuels
# Exécution : 1er jour du mois à 02h00
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

0 2 1 * * root /usr/bin/ansible-playbook /etc/ansible/pra-tests.yml >> /var/log/pra-tests/cron.log 2>&1
EOF

# Permissions
sudo chmod 644 /etc/cron.d/pra-tests

# Vérifier
cat /etc/cron.d/pra-tests
```

---

## 📋 OPTION 2 : TEST DEPUIS VOTRE VM (LIMITÉ)

**⚠️ Limitation** : Vous ne pouvez PAS tester la restauration de VM KVM depuis l'intérieur d'une VM.

Mais vous pouvez tester **uniquement la partie OpenLDAP** :

### Étape 1 : Installer Ansible sur votre VM

```bash
# Sur votre VM Debian 13
sudo apt update
sudo apt install -y ansible python3-pip

ansible --version
```

### Étape 2 : Copier playbook modifié

Créer version **LDAP uniquement** :

```bash
# Sur votre VM
sudo mkdir -p /etc/ansible/templates
sudo mkdir -p /var/log/pra-tests
sudo mkdir -p /var/pra/pv
sudo mkdir -p /backup
```

### Étape 3 : Créer backup OpenLDAP

```bash
# Sur votre VM (si OpenLDAP installé)
sudo slapcat -l /backup/openldap-backup.ldif

# Vérifier backup
cat /backup/openldap-backup.ldif | grep "^dn:"
# Doit afficher vos entrées LDAP
```

### Étape 4 : Exécuter uniquement tag LDAP

```bash
# Copier playbook
sudo cp /mnt/hgfs/Shared/ansible-pra-tests.yml /etc/ansible/pra-tests.yml
sudo cp /mnt/hgfs/Shared/ansible-templates-pv-test-pra.md.j2 /etc/ansible/templates/pv-test-pra.md.j2

# Exécuter UNIQUEMENT test LDAP (skip VM)
sudo ansible-playbook /etc/ansible/pra-tests.yml --tags ldap,pv,notification
```

**Note** : Le test VM sera skippé, vous aurez un résultat "PARTIAL".

---

## 🔍 COMMANDES VÉRIFICATION

### Vérifier environnement actuel

```bash
# Où suis-je ?
hostname
# Si retourne "debian" ou nom VM → vous êtes sur VM
# Si retourne nom serveur physique → OK pour déploiement

# Vérifier si libvirt accessible
virsh list --all
# Si erreur "cannot connect to libvirt" → vous êtes sur VM
# Si liste VMs → OK, vous êtes sur serveur physique

# Vérifier si KVM disponible
egrep -c '(vmx|svm)' /proc/cpuinfo
# Si 0 + sur VirtualBox → NESTED VIRT, vous êtes sur VM
# Si >0 → serveur physique (ou VM avec nested virt)
```

### Vérifier backups présents

```bash
# Lister backups
ls -lh /backup/

# Vérifier backup VM
file /backup/vm-*.xml
# Doit afficher: XML document

# Vérifier backup LDAP
head -20 /backup/openldap-backup.ldif
# Doit afficher: dn: dc=...
```

---

## 🎯 RECOMMANDATION FINALE

### Pour tests complets (VM + LDAP)

**✅ DÉPLOYER sur SERVEUR PHYSIQUE** :
1. Transférer fichiers Ansible sur serveur physique
2. Installer Ansible sur serveur physique
3. Créer backups VM + LDAP
4. Exécuter playbook complet
5. Valider résultats

### Pour tests partiels (LDAP uniquement)

**⚠️ Rester sur VM actuelle** :
1. Installer Ansible sur VM
2. Créer backup LDAP
3. Exécuter `--tags ldap` uniquement
4. Valider restauration LDAP

---

## 📞 AIDE DÉCISION

### Question 1 : Avez-vous accès au serveur physique ?

- **OUI** → Suivre **OPTION 1** (déploiement serveur physique)
- **NON** → Suivre **OPTION 2** (test LDAP uniquement sur VM)

### Question 2 : Quel est votre objectif ?

- **Tester solution complète avant production** → OPTION 1
- **Valider code Ansible fonctionne** → OPTION 2 acceptable

### Question 3 : Où est installé OpenLDAP ?

- **Sur serveur physique** → OPTION 1 obligatoire
- **Sur votre VM de test** → OPTION 2 possible
- **Pas installé** → Créer données LDAP test (5 entrées minimum)

---

## 🚨 ERREURS À ÉVITER

### ❌ NE PAS FAIRE

1. Exécuter playbook complet sur VM (test VM échouera)
2. Tester restauration sur VM de production (risque perte données)
3. Exécuter sans backup préalable
4. Hardcoder mots de passe dans playbook (utiliser variables)

### ✅ BONNES PRATIQUES

1. Toujours tester sur **VM de test dédiée** (pas production)
2. Créer backups AVANT chaque test
3. Vérifier syntaxe YAML avant exécution (`--syntax-check`)
4. Utiliser mode verbose première fois (`-vvv`)
5. Lire logs erreurs dans `/var/log/pra-tests/`

---

## 📝 SCRIPT DÉPLOIEMENT COMPLET (SERVEUR PHYSIQUE)

```bash
#!/bin/bash
# Script déploiement Ansible PRA sur serveur physique

set -e  # Arrêter si erreur

echo "=== DÉPLOIEMENT ANSIBLE PRA ==="

# 1. Vérifier on est sur serveur physique
if ! virsh list --all &>/dev/null; then
    echo "❌ ERREUR: virsh non accessible. Êtes-vous sur le serveur physique ?"
    exit 1
fi

# 2. Installer dépendances
echo "📦 Installation Ansible..."
apt update
apt install -y ansible python3-pip postfix mailutils

# 3. Créer répertoires
echo "📂 Création répertoires..."
mkdir -p /etc/ansible/templates
mkdir -p /var/log/pra-tests
mkdir -p /var/pra/pv
mkdir -p /backup

# 4. Copier fichiers
echo "📋 Copie playbook..."
cp /tmp/ansible-pra-tests.yml /etc/ansible/pra-tests.yml
cp /tmp/ansible-templates-pv-test-pra.md.j2 /etc/ansible/templates/pv-test-pra.md.j2

# 5. Permissions
chmod 600 /etc/ansible/pra-tests.yml
chmod 644 /etc/ansible/templates/pv-test-pra.md.j2

# 6. Test syntaxe
echo "✅ Vérification syntaxe..."
ansible-playbook /etc/ansible/pra-tests.yml --syntax-check

echo "=== DÉPLOIEMENT TERMINÉ ==="
echo ""
echo "Prochaines étapes:"
echo "1. Créer backups: virsh dumpxml VM > /backup/vm.xml"
echo "2. Adapter variables dans /etc/ansible/pra-tests.yml"
echo "3. Tester: ansible-playbook /etc/ansible/pra-tests.yml -vvv"
```

Copier ce script sur serveur physique et exécuter :

```bash
sudo bash deploy-ansible-pra.sh
```

---

**Document rédigé par** : Rémi BEARS  
**Date** : 08/04/2026  
**Contexte** : Déploiement depuis VM VirtualBox vers serveur physique
