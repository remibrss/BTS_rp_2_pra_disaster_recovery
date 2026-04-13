# Guide Test PRA sur VM VirtualBox — École IRIS Nice
## Environnement de Test Local pour Validation Procédures

**Version :** 1.4 (Debian 13 — Tests PRA Complets)  
**Date :** 7 avril 2026  
**Auteur :** Rémi BEARS — BTS SIO SISR  
**Hyperviseur :** Oracle VirtualBox (Windows host)  
**OS VM :** Debian 13 "Trixie"

**Changelog v1.4 :**
- ✅ Durée réelle test VM KVM : **16 secondes** (vs RTO 4h)
- ✅ PV test VM créé : `PV-Test-VM-20260407-RBEARS.md`
- ✅ Mise à jour estimations durée restauration VM (qcow2 < 1 min pour disques < 1 GB)

**Changelog v1.3 :**
- ✅ Procédure restauration LDAP CORRIGÉE (option `-c` ajoutée)
- ✅ Ajout étape critique : Vider `/var/lib/ldap/*` APRÈS dpkg-reconfigure
- ✅ Documentation erreur MDB_KEYEXIST (normale avec `-c`)
- ✅ Durée réelle observée OpenLDAP : 17 min (vs RTO 2h)

**Changelog v1.2 :**
- ✅ Username corrigé : `remss` (partout dans le document)
- ✅ Section troubleshooting enrichie (7 problèmes documentés)
- ✅ Note virtualisation imbriquée : `egrep=0` est NORMAL avec VirtualBox
- ✅ Procédure réseau libvirt `default` ajoutée (étape critique)
- ✅ Solution OpenLDAP "Omitting configuration" détaillée
- ✅ Clarification `virsh list --all` (VM éteinte = Id "-" normal)

---

## OBJECTIF

Créer un **environnement de test local** pour valider les procédures PRA sans risque sur infrastructure réelle :

1. ✅ Installer serveur Debian 13 avec OpenLDAP + KVM (VMs imbriquées)
2. ✅ Configurer backups automatisés (LDAP, configs)
3. ✅ Tester restauration OpenLDAP (procédure `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`)
4. ✅ Tester restauration VMs KVM (procédure `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md`)
5. ✅ Chronométrer durées réelles et comparer aux RTO définis
6. ✅ Rédiger PV de test (template `PV_TESTS_RESTAURATION.md`)

**Durée installation :** 2-3h (configuration complète)  
**Durée tests :** 1-2h (validation procédures)

**Note Debian 13 :** Version "Trixie" (testing) — Plus récente qu'Ubuntu 22.04, paquets à jour.

---

## PRÉREQUIS

### Logiciels à Installer

- [x] **VirtualBox** 7.0+ : https://www.virtualbox.org/wiki/Downloads
- [x] **VirtualBox Extension Pack** (pour meilleure compatibilité réseau)
- [ ] **ISO Debian 13 "Trixie" netinst** : https://www.debian.org/devel/debian-installer/ (600-800 MB)

### Ressources Matérielles Requises

| Composant | Minimum | Recommandé | Ton PC |
|-----------|---------|------------|--------|
| **RAM hôte** | 8 GB | 16 GB | ✅ 8GB+ |
| **RAM VM** | 4 GB | 6 GB | Allocation : 4 GB |
| **Disque dur** | 50 GB | 100 GB | ✅ 100GB+ |
| **CPU** | 2 cœurs | 4 cœurs | À allouer : 2 cœurs |

**Vérification ressources PC :**

```powershell
# Vérifier RAM totale
Get-CimInstance Win32_PhysicalMemory | Measure-Object -Property Capacity -Sum | Select-Object @{Name="Total RAM (GB)"; Expression={[math]::Round($_.Sum/1GB,2)}}

# Vérifier espace disque
Get-PSDrive C | Select-Object Used,Free,@{Name="Free (GB)"; Expression={[math]::Round($_.Free/1GB,2)}}
```

---

## PHASE 1 : CRÉATION VM DEBIAN 13 (45 min)

### Étape 1.1 : Télécharger ISO Debian

```powershell
# Créer dossier ISOs
New-Item -Path "C:\VMs\ISOs" -ItemType Directory -Force

# Télécharger Debian 13 "Trixie" netinst (via navigateur)
Start-Process "https://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/iso-cd/"
# Fichier : debian-testing-amd64-netinst.iso (~600-800 MB)
# Sauvegarder dans : C:\VMs\ISOs\

# OU lien direct (change selon date build):
# https://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/iso-cd/debian-testing-amd64-netinst.iso
```

**Pendant téléchargement (~5 min avec bonne connexion, netinst plus léger) :**

### Étape 1.2 : Créer VM VirtualBox

**Via Interface Graphique VirtualBox :**

1. **Ouvrir VirtualBox** → Clic `Nouvelle` (bouton bleu)

2. **Configuration VM :**
   - **Nom :** `PRA-Test-Debian-13`
   - **Dossier :** `C:\VMs\`
   - **Type :** Linux
   - **Version :** Debian (64-bit)
   - Clic `Suivant`

3. **Mémoire (RAM) :**
   - **Allocation :** 4096 MB (4 GB)
   - Clic `Suivant`

4. **Disque dur :**
   - Sélectionner : `Créer un disque dur virtuel maintenant`
   - Clic `Créer`
   - **Type :** VDI (VirtualBox Disk Image)
   - **Stockage :** Dynamiquement alloué
   - **Taille :** 80 GB
   - Clic `Créer`

5. **Configuration Réseau :**
   - Clic droit sur VM `PRA-Test-Debian-13` → `Configuration`
   - Onglet **Réseau** :
     - **Carte 1 :** NAT (accès internet)
     - Clic `Avancé` → `Redirection de ports`
       - Nouvelle règle :
         - **Nom :** SSH
         - **Protocole :** TCP
         - **IP hôte :** 127.0.0.1
         - **Port hôte :** 2222
         - **IP invité :** (vide)
         - **Port invité :** 22
       - **Pourquoi ?** Permet SSH depuis Windows : `ssh -p 2222 ubuntu@localhost`

6. **Configuration Processeur :**
   - Onglet **Système** → **Processeur**
   - **CPU :** 2 cœurs
   - ✅ Cocher `Activer PAE/NX`

7. **Activer Virtualisation Imbriquée (KVM dans VM) :**
   - **CRUCIAL pour tester VMs KVM**
   - Fermer VirtualBox
   - **PowerShell Admin :**

```powershell
# Activer virtualisation imbriquée VirtualBox
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage modifyvm "PRA-Test-Debian-13" --nested-hw-virt on
# Sortie : "Settings for 'PRA-Test-Debian-13' modified successfully."
```

### Étape 1.3 : Installer Debian 13

1. **Démarrer VM** → Sélectionner ISO téléchargée : `debian-testing-amd64-netinst.iso`

2. **Installation Debian (choix texte/graphique) :**

**⚠️ Choisir "Install" (texte) ou "Graphical Install" selon préférence**

| Écran | Choix | Notes |
|-------|-------|-------|
| **Langue** | Français (ou English) | Français OK pour Debian |
| **Pays** | France | Fuseau horaire Europe/Paris |
| **Clavier** | Français | Layout clavier |
| **Nom machine** | `pra-test` | Hostname serveur |
| **Domaine** | (vide) | Pas de domaine externe |
| **Root password** | **[choisis mdp fort ROOT]** | ⚠️ NOTER ce password ! |
| **Créer utilisateur** | Nom complet : `Rémi BEARS`<br>Username : `remss`<br>Password : **[mdp user]** | User non-root quotidien |
| **Réseau** | DHCP auto (enp0s3) | IP 10.0.2.15 (NAT VirtualBox) |
| **Miroir Debian** | France → `deb.debian.org` | Dépôts Debian testing |
| **Proxy** | (vide) | Pas de proxy |
| **Partitionnement** | **Assisté - utiliser tout le disque avec LVM** | **CRUCIAL pour snapshots** |
| **Schéma partition** | Tout dans une partition | Simple, 80 GB |
| **Écrire changements** | OUI | Confirmer LVM |
| **Logiciels à installer** | ✅ **Serveur SSH**<br>✅ **Utilitaires usuels**<br>❌ Environnement bureau<br>❌ Serveur web, etc. | SSH obligatoire, reste à la main |

**Durée installation :** 10-15 min

**Durée installation Debian :** 15-25 min (netinst télécharge paquets pendant install)

3. **Finalisation :**
   - Attendre `Installation terminée`
   - Redémarrage automatique
   - **Éjecter ISO** (VM → Périphériques → Lecteurs optiques → Retirer disque)

4. **Premier Boot :**
   - Login : `remss` (user créé) OU `root`
   - Password : [ton mdp user]
   - Prompt : `remss@pra-test:~$` ✅

**⚠️ Note Debian :** User `remss` pas dans groupe `sudo` par défaut. On va configurer ça.

### Étape 1.4 : Configuration Initiale Debian

**Configurer sudo pour user non-root :**

```bash
# Login en ROOT (console VirtualBox)
# Login: root
# Password: [mdp root défini install]

# Installer sudo
apt update
apt install -y sudo

# Ajouter user 'remss' au groupe sudo
usermod -aG sudo remss

# Vérifier
groups remss
# Doit afficher : remss : remss sudo

# Se déconnecter root
exit
```

**Login user normal et tester sudo :**

```bash
# Login: remss
# Password: [mdp user]

# Tester sudo
sudo apt update
# Entrer password remss → Doit fonctionner

# Si OK :
remss@pra-test:~$ echo "Sudo OK"
```

### Étape 1.5 : Configuration Réseau SSH

**Test SSH depuis Windows PowerShell :**

```powershell
# Tester connexion SSH (port 2222 redirigé vers VM:22)
ssh -p 2222 remss@localhost
# Accepter fingerprint (yes)
# Entrer password

# Si connexion OK :
remss@pra-test:~$ echo "SSH OK"
```

**Si échec SSH :**

```bash
# Dans console VM VirtualBox, vérifier SSH actif
sudo systemctl status ssh
# Doit afficher "active (running)"

# Si inactif :
sudo systemctl start ssh
sudo systemctl enable ssh
```

---

## PHASE 2 : INSTALLATION SERVICES PRA (1h)

**Connexion SSH depuis Windows (plus confortable que console VirtualBox) :**

```powershell
ssh -p 2222 remss@localhost
```

### Étape 2.1 : Mise à Jour Système

```bash
# Mise à jour paquets
sudo apt update && sudo apt upgrade -y

# Installation utilitaires de base
sudo apt install -y vim curl wget git htop tree net-tools

# Durée : 5-10 min
```

### Étape 2.2 : Installation OpenLDAP

```bash
# === Installation slapd (OpenLDAP server) ===
sudo apt install -y slapd ldap-utils

# Durant installation, définir :
# - Administrator password : [NOTER CE PASSWORD !]

# === Reconfiguration complète ===
sudo dpkg-reconfigure slapd

# Réponses assistant :
# - Omit LDAP server configuration? NO  ⚠️ IMPORTANT : Répondre "NO" !
# - DNS domain name: iris-nice.local
# - Organization name: École IRIS Nice
# - Administrator password: [MÊME PASSWORD]
# - Database backend: MDB
# - Remove database when slapd is purged? NO
# - Move old database? YES
```

**⚠️ Si Erreur "Omitting slapd configuration" :**

```bash
# Si tu as répondu "YES" par erreur, purger complètement :
sudo apt purge -y slapd
sudo rm -rf /var/lib/ldap /etc/ldap/slapd.d

# Réinstaller proprement :
sudo apt install -y slapd ldap-utils
# Cette fois, répondre NO à "Omit configuration"

# Puis reconfigurer :
sudo dpkg-reconfigure slapd
```

**Validation OpenLDAP :**

```bash
# Test connexion LDAP locale
ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local"

# Doit afficher :
# dn: dc=iris-nice,dc=local
# objectClass: top
# objectClass: dcObject
# objectClass: organization
# o: École IRIS Nice
# dc: iris-nice
```

### Étape 2.3 : Peuplement LDAP avec Utilisateurs Test

```bash
# === Créer structure LDAP (OUs) ===
cat > /tmp/ldap-structure.ldif <<'EOF'
dn: ou=users,dc=iris-nice,dc=local
objectClass: organizationalUnit
ou: users

dn: ou=groups,dc=iris-nice,dc=local
objectClass: organizationalUnit
ou: groups
EOF

sudo ldapadd -x -D "cn=admin,dc=iris-nice,dc=local" -W -f /tmp/ldap-structure.ldif
# Entrer password admin LDAP

# === Créer utilisateurs test (5 étudiants fictifs) ===
cat > /tmp/ldap-users.ldif <<'EOF'
dn: uid=etudiant1,ou=users,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
uid: etudiant1
cn: Étudiant Un
sn: Un
uidNumber: 10001
gidNumber: 10001
homeDirectory: /home/etudiant1
loginShell: /bin/bash
userPassword: password123

dn: uid=etudiant2,ou=users,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
uid: etudiant2
cn: Étudiant Deux
sn: Deux
uidNumber: 10002
gidNumber: 10002
homeDirectory: /home/etudiant2
loginShell: /bin/bash
userPassword: password123

dn: uid=etudiant3,ou=users,dc=iris-nice,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
uid: etudiant3
cn: Étudiant Trois
sn: Trois
uidNumber: 10003
gidNumber: 10003
homeDirectory: /home/etudiant3
loginShell: /bin/bash
userPassword: password123
EOF

sudo ldapadd -x -D "cn=admin,dc=iris-nice,dc=local" -W -f /tmp/ldap-users.ldif
```

**Vérification utilisateurs créés :**

```bash
ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)" uid cn
# Doit afficher 3 utilisateurs
```

### Étape 2.4 : Installation KVM/libvirt (VMs Imbriquées)

```bash
# === Installation KVM + libvirt ===
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients bridge-utils virtinst

# Ajouter user remss aux groupes libvirt et kvm
sudo usermod -aG libvirt remss
sudo usermod -aG kvm remss

# Redémarrer session (logout/login SSH)
exit
```

**Reconnexion SSH :**

```powershell
ssh -p 2222 remss@localhost
```

**Vérification KVM :**

```bash
# Vérifier virtualisation imbriquée active
egrep -c '(vmx|svm)' /proc/cpuinfo
# ⚠️ Si affiche 0 → Normal avec VirtualBox ! On utilisera QEMU émulation (voir ci-dessous)
# Si affiche ≥1 → Virtualisation imbriquée OK, on peut utiliser KVM accéléré

# Vérifier libvirt actif
sudo systemctl status libvirtd
# Doit afficher "active (running)"

# Vérifier groupes user
groups
# Doit afficher : remss sudo libvirt kvm

# Lister VMs (vide pour l'instant)
sudo virsh list --all
# Sortie : "Id   Name   State" (tableau vide OK)
```

**⚠️ Note Virtualisation Imbriquée avec VirtualBox :**

Si `egrep` affiche **0** (CPU virtualisation pas exposée) :
- **C'est NORMAL avec VirtualBox** (limitation hyperviseur)
- On va utiliser `--virt-type qemu` (émulation) au lieu de `--virt-type kvm` (accélération)
- **Aucun impact sur tests PRA** : backups/restaurations identiques, juste VMs plus lentes
- Procédures 100% valides même en mode émulation ✅

**Créer 1 VM KVM test simple :**

```bash
# === ÉTAPE 1 : Activer réseau libvirt "default" (CRUCIAL) ===
sudo virsh net-list --all
# Si "default" est "inactive" :
sudo virsh net-start default
sudo virsh net-autostart default

# Vérifier réseau actif
sudo virsh net-list
# Doit afficher : default   active   yes   yes

# === ÉTAPE 2 : Créer disque VM ===
sudo qemu-img create -f qcow2 /var/lib/libvirt/images/vm-test-01.qcow2 5G

# Permissions
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/vm-test-01.qcow2
sudo chmod 600 /var/lib/libvirt/images/vm-test-01.qcow2

# === ÉTAPE 3 : Créer VM avec virt-install ===
# Note : On utilise --virt-type qemu (émulation) car egrep=0
sudo virt-install \
  --name vm-test-01 \
  --memory 512 \
  --vcpus 1 \
  --disk /var/lib/libvirt/images/vm-test-01.qcow2 \
  --virt-type qemu \
  --os-variant debiantesting \
  --graphics none \
  --network network=default \
  --boot hd \
  --noautoconsole

# === ÉTAPE 4 : Vérifier VM créée ===
sudo virsh list --all
# Doit afficher :
#  Id   Name         State
# --------------------------
#  -    vm-test-01   shut off
#
# ✅ Le "-" dans colonne Id est NORMAL (VM éteinte n'a pas d'ID)
```

**Validation Complète :**

```bash
# Infos VM
sudo virsh dominfo vm-test-01
# Doit afficher : RAM, CPU, état "shut off"

# Fichier qcow2 créé
ls -lh /var/lib/libvirt/images/vm-test-01.qcow2
# Doit afficher : ~200K (disque vide compressé)

# Test démarrage VM (optionnel, juste pour valider)
sudo virsh start vm-test-01
sudo virsh list
# Si affiche "running" → ✅ Parfait !
# Puis arrêter :
sudo virsh destroy vm-test-01
```

### Étape 2.5 : Configuration Backups Automatisés

```bash
# === Créer dossier backups ===
sudo mkdir -p /mnt/backup/{ldap,vms,configs}
sudo chown -R remss:remss /mnt/backup

# === Script backup OpenLDAP ===
sudo tee /usr/local/bin/backup-ldap.sh > /dev/null <<'EOF'
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
slapcat -n 1 -l /mnt/backup/ldap/backup_${DATE}.ldif
# Garder 7 derniers backups
find /mnt/backup/ldap/ -name "backup_*.ldif" -mtime +7 -delete
echo "[$(date)] Backup LDAP OK" | logger -t backup-ldap
EOF

sudo chmod +x /usr/local/bin/backup-ldap.sh

# === Script backup VMs (snapshots LVM + qcow2) ===
sudo tee /usr/local/bin/backup-vms.sh > /dev/null <<'EOF'
#!/bin/bash
DATE=$(date +%Y%m%d)

# Backup définitions XML VMs
for vm in $(virsh list --name --all); do
  virsh dumpxml $vm > /mnt/backup/vms/${vm}.xml
done

# Copier qcow2 (backup complet)
cp /var/lib/libvirt/images/*.qcow2 /mnt/backup/vms/ 2>/dev/null

echo "[$(date)] Backup VMs OK" | logger -t backup-vms
EOF

sudo chmod +x /usr/local/bin/backup-vms.sh

# === Tester scripts backup manuellement ===
sudo /usr/local/bin/backup-ldap.sh
sudo /usr/local/bin/backup-vms.sh

# Vérifier backups créés
ls -lh /mnt/backup/ldap/
ls -lh /mnt/backup/vms/
```

**Cron backups automatiques (optionnel pour tests) :**

```bash
# Backup LDAP toutes les 4h (simulation production)
(sudo crontab -l 2>/dev/null; echo "0 */4 * * * /usr/local/bin/backup-ldap.sh") | sudo crontab -

# Backup VMs quotidien (23h00)
(sudo crontab -l 2>/dev/null; echo "0 23 * * * /usr/local/bin/backup-vms.sh") | sudo crontab -
```

---

## PHASE 3 : TESTS RESTAURATION PRA (1-2h)

### Test #1 : Restauration OpenLDAP (45 min)

**Objectif :** Valider procédure `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`

#### Sous-étape 3.1.1 : Créer Backup Initial Valide

```bash
# Créer backup LDAP "avant corruption"
sudo /usr/local/bin/backup-ldap.sh

# Noter nom fichier backup
BACKUP_LDAP=$(ls -t /mnt/backup/ldap/backup_*.ldif | head -1)
echo "Backup utilisé : $BACKUP_LDAP"
```

#### Sous-étape 3.1.2 : Simuler Corruption Base LDAP

```bash
# === SIMULER CORRUPTION (DESTRUCTIF !) ===
# Arrêter LDAP
sudo systemctl stop slapd

# Supprimer base (simulation corruption totale)
sudo rm -rf /var/lib/ldap/*
sudo rm -rf /etc/ldap/slapd.d/*

# Vérifier LDAP cassé
sudo systemctl start slapd
sudo systemctl status slapd
# Doit échouer ou démarrer avec base vide

ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)"
# Doit retourner vide ou erreur
```

**✅ POINT DE DÉPART TEST :** Base LDAP corrompue/vide.

#### Sous-étape 3.1.3 : Appliquer Procédure Restauration

**Ouvrir document :** `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md` (sur Windows)

**Suivre procédure EXACTEMENT, en chronométrant :**

```bash
# === CHRONOMÉTRAGE ===
START_TIME=$(date +%s)

# [Suivre Phase 1 à Phase 6 de la procédure]
# Procédure complète corrigée (après troubleshooting) :

# 1. Arrêter service
sudo systemctl stop slapd

# 2. Purger complètement (réinstallation propre)
sudo apt purge -y slapd
sudo rm -rf /var/lib/ldap /etc/ldap

# 3. Réinstaller
sudo apt install -y slapd ldap-utils
# Définir password admin lors de l'install

# 4. Reconfigurer proprement
sudo dpkg-reconfigure slapd
# - Omit configuration? NO
# - Domain: iris-nice.local
# - Org: École IRIS Nice
# - Password: [password admin]
# - Backend: MDB
# - Remove when purged? NO
# - Move old? YES

# 5. Vider base créée par dpkg-reconfigure (CRUCIAL)
sudo systemctl stop slapd
sudo rm -rf /var/lib/ldap/*

# 6. Import backup avec option -c (continue on error)
BACKUP_LDAP=$(ls -t /mnt/backup/ldap/backup_*.ldif | head -1)
sudo slapadd -F /etc/ldap/slapd.d -n 1 -c -l $BACKUP_LDAP
# ⚠️ Erreur "MDB_KEYEXIST: dc=iris-nice,dc=local" est NORMALE
# Option -c permet de continuer et d'importer le reste (utilisateurs, OUs)

# 7. Permissions
sudo chown -R openldap:openldap /var/lib/ldap /etc/ldap/slapd.d

# 8. Redémarrage
sudo systemctl start slapd

# === FIN CHRONO ===
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))
echo "Durée restauration : $((DURATION / 60)) min $((DURATION % 60)) sec"
```

**⚠️ Note Importante : Option `-c` (Continue on Error)**

L'erreur `MDB_KEYEXIST: Key/data pair already exists (-30799) "dc=iris-nice,dc=local"` est **ATTENDUE et SANS IMPACT** :

- dpkg-reconfigure crée l'entrée root `dc=iris-nice,dc=local`
- slapadd avec `-c` ignore cette erreur et continue
- Résultat : Base complète avec tous les utilisateurs restaurés ✅

#### Sous-étape 3.1.4 : Validation Restauration

```bash
# Test 1 : ldapsearch utilisateurs
ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)" uid | grep "uid:"
# Doit afficher : etudiant1, etudiant2, etudiant3

# Test 2 : Comptage entrées
ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(objectClass=*)" | grep -c "dn:"
# Doit afficher : ~10 (selon nb entrées backup)

# Test 3 : Auth admin
ldapwhoami -x -D "cn=admin,dc=iris-nice,dc=local" -W
# Entrer password → Doit afficher : dn:cn=admin,dc=iris-nice,dc=local
```

**✅ Si tous tests OK → Restauration réussie !**

#### Sous-étape 3.1.5 : Rédiger PV Test

**Copier template :** `PV_TESTS_RESTAURATION.md` section 4

**Remplir :**
- Date/heure début/fin
- Durée totale (chrono)
- Commandes exécutées
- Erreurs rencontrées
- Tests validation
- **Comparaison RTO :** Objectif 2h vs Réel ___ min

**Sauvegarder PV :** `PV-Test-LDAP-2026-04-07.md`

---

### Test #2 : Restauration VM KVM (< 1 min — Durée réelle : 16 sec)

**Objectif :** Valider procédure `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md` (Méthode 2 - qcow2)

**Note :** Durée réelle observée = **16 secondes** (disque 684 MB). VMs production jusqu'à 50 GB : estimer 5-8 min.

#### Sous-étape 3.2.1 : Préparer Backup VM

```bash
# Vérifier VM existe
virsh list --all | grep vm-test-01

# Créer backup qcow2
sudo /usr/local/bin/backup-vms.sh

# Vérifier backups
ls -lh /mnt/backup/vms/vm-test-01*
# Doit afficher : vm-test-01.qcow2, vm-test-01.xml
```

#### Sous-étape 3.2.2 : Simuler Suppression VM

```bash
# === CHRONOMÉTRAGE ===
START_TIME=$(date +%s)

# Supprimer VM (simulation perte accidentelle)
sudo virsh destroy vm-test-01 2>/dev/null
sudo virsh undefine vm-test-01 --remove-all-storage

# Vérifier VM disparue
virsh list --all
# vm-test-01 ne doit PAS apparaître

ls /var/lib/libvirt/images/vm-test-01.qcow2
# Doit afficher "No such file"
```

#### Sous-étape 3.2.3 : Restaurer VM depuis Backup

**Suivre procédure `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md` Méthode 2 :**

```bash
# Copier qcow2 backup
sudo cp /mnt/backup/vms/vm-test-01.qcow2 /var/lib/libvirt/images/

# Permissions
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/vm-test-01.qcow2
sudo chmod 600 /var/lib/libvirt/images/vm-test-01.qcow2

# Réimporter XML
sudo virsh define /mnt/backup/vms/vm-test-01.xml

# Démarrer VM
sudo virsh start vm-test-01

# === FIN CHRONO ===
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))
echo "Durée restauration : $((DURATION / 60)) min $((DURATION % 60)) sec"
```

#### Sous-étape 3.2.4 : Validation

```bash
# Vérifier VM active
virsh list --all | grep vm-test-01
# Doit afficher : "running"

# Récupérer IP VM (si DHCP actif)
virsh domifaddr vm-test-01
# Note : VMs cloud images Ubuntu nécessitent config cloud-init (hors scope test simple)
```

**✅ Si VM démarre → Restauration réussie !**

#### Sous-étape 3.2.5 : Rédiger PV Test

**Remplir template PV section 3 :** `PV_TESTS_RESTAURATION.md`

**Comparaison RTO :** Objectif 1h (1 VM) vs Réel ___ min

---

## PHASE 4 : NETTOYAGE ET DOCUMENTATION (30 min)

### Étape 4.1 : Snapshots VM VirtualBox (Sauvegarde État)

**Avant détruire VM test, créer snapshot VirtualBox :**

1. **Arrêter VM proprement :**

```bash
# Dans SSH VM
sudo shutdown -h now
```

2. **Dans VirtualBox (Windows) :**
   - Clic droit VM `PRA-Test-Debian-13`
   - `Instantanés` → `Prendre`
   - **Nom :** `Config-Complete-LDAP-KVM-Backups`
   - **Description :** `Serveur Debian 13 avec OpenLDAP (3 users) + KVM (1 VM test) + Scripts backups. Prêt tests PRA.`

**Pourquoi ?** Tu peux restaurer cet état pour refaire tests PRA plus tard.

### Étape 4.2 : Exporter VM (Partage/Sauvegarde)

**Optionnel — Sauvegarder VM pour réutilisation :**

```powershell
# Dans Windows PowerShell
cd "C:\Program Files\Oracle\VirtualBox"

# Exporter VM au format OVA (portable)
.\VBoxManage export PRA-Test-Debian-13 -o "C:\VMs\Exports\PRA-Test-Debian-13.ova"

# Durée : 10-15 min (compression ~20 GB → 8 GB)
```

**Utilité :** Partager VM avec collègue BTS, ou réimporter sur autre PC.

### Étape 4.3 : Synthèse Tests — Tableau Récapitulatif

**Créer fichier :** `C:\Users\remss\Desktop\BTS\RP 2 - PRA\RESULTATS_TESTS_PRA_VM.md`

```markdown
# Résultats Tests PRA sur VM VirtualBox

**Date tests :** 7 avril 2026  
**Environnement :** VM VirtualBox Debian 13 "Trixie"  
**Testeur :** Rémi BEARS

---

## Synthèse

| Test | Service | RTO Objectif | Durée Réelle | Statut | PV |
|------|---------|--------------|--------------|--------|-----|
| #1 | OpenLDAP | 2h | ___ min | ✅ OK / ❌ FAIL | PV-Test-LDAP.md |
| #2 | VM KVM | 1h (1 VM) | ___ min | ✅ OK / ❌ FAIL | PV-Test-VM.md |

---

## Observations

### Test OpenLDAP
- **Points positifs :**
  - [Ex : Procédure claire, restauration rapide]
- **Difficultés rencontrées :**
  - [Ex : Erreur permissions, résolue avec chown]
- **Améliorations procédure :**
  - [Ex : Ajouter vérification backup avant suppression base]

### Test VM KVM
- **Points positifs :**
  - [...]
- **Difficultés :**
  - [...]

---

## Conclusions

1. **Procédures validées :** OUI / NON / PARTIEL
2. **RTO respectés :** OUI / NON
3. **Prêt production :** OUI / NON
4. **Actions correctives :** [Liste si nécessaire]

---

**Validation :** Rémi BEARS — 07/04/2026
```

---

## ANNEXE A : COMMANDES UTILES VM

### Gestion VM VirtualBox (PowerShell Windows)

```powershell
# Lister VMs
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list vms

# Démarrer VM sans GUI (headless)
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" startvm "PRA-Test-Debian-13" --type headless

# Arrêter VM proprement
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" controlvm "PRA-Test-Debian-13" acpipowerbutton

# Forcer arrêt (si bloquée)
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" controlvm "PRA-Test-Debian-13" poweroff
```

### Connexion SSH Rapide

**Créer alias PowerShell :**

```powershell
# Éditer profil PowerShell
notepad $PROFILE

# Ajouter ligne :
function ssh-pra { ssh -p 2222 remss@localhost }

# Sauvegarder et recharger :
. $PROFILE

# Utiliser :
ssh-pra
```

### Logs Ubuntu dans VM

```bash
# Logs LDAP
sudo tail -f /var/log/syslog | grep slapd

# Logs KVM
sudo tail -f /var/log/libvirt/qemu/vm-test-01.log

# Logs backups
sudo tail -f /var/log/syslog | grep backup
```

---

## ANNEXE B : TROUBLESHOOTING

### Problème 1 : Virtualisation Imbriquée Pas Activée (egrep = 0)

**Symptôme :** `egrep -c '(vmx|svm)' /proc/cpuinfo` retourne 0

**⚠️ Note Importante : C'EST NORMAL avec VirtualBox !**

VirtualBox n'expose pas toujours les instructions CPU de virtualisation aux VMs invitées, même avec `--nested-hw-virt on`.

**Solutions (par ordre de préférence) :**

**Solution 1 : Utiliser QEMU Émulation (RECOMMANDÉ) ✅**

```bash
# Utiliser --virt-type qemu au lieu de kvm
sudo virt-install \
  --name vm-test-01 \
  --memory 512 \
  --vcpus 1 \
  --disk /var/lib/libvirt/images/vm-test-01.qcow2 \
  --virt-type qemu \
  --os-variant debiantesting \
  --graphics none \
  --network network=default \
  --boot hd \
  --noautoconsole

# ✅ Aucun impact sur tests PRA (backups/restaurations identiques)
# Performance : VMs plus lentes mais procédures 100% valides
```

**Solution 2 : Essayer d'Activer Nested (peut ne pas fonctionner)**

```powershell
# Windows PowerShell Admin (VM arrêtée)
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage modifyvm "PRA-Test-Debian-13" --nested-hw-virt on

# Vérifier setting
.\VBoxManage showvminfo "PRA-Test-Debian-13" | Select-String "nested"
# Doit afficher : Nested Paging: on, Nested VT-x/AMD-V: on
```

Redémarrer VM, puis vérifier : `egrep -c '(vmx|svm)' /proc/cpuinfo`  
Si toujours 0 → Utiliser Solution 1 (QEMU émulation).

---

### Problème 2 : Réseau libvirt "default" Inactif

**Symptôme :** `virt-install` échoue avec "le réseau 'default' n'est pas actif"

**Solution :**

```bash
# Lister réseaux
sudo virsh net-list --all

# Si "default" est "inactive" :
sudo virsh net-start default
sudo virsh net-autostart default

# Vérifier réseau actif
sudo virsh net-list
# Doit afficher : default   active   yes   yes

# Puis relancer virt-install
```

---

### Problème 3 : VM Pas Visible dans `virsh list`

**Symptôme :** `virsh list` vide après `virt-install`

**Solutions :**

```bash
# 1. Utiliser --all pour voir VMs éteintes
sudo virsh list --all
# VM éteinte affiche "-" dans colonne Id → NORMAL

# 2. Vérifier groupes user
groups
# Doit afficher : remss sudo libvirt kvm
# Si manquant :
sudo usermod -aG libvirt,kvm remss
exit  # Puis reconnecter SSH

# 3. Vérifier libvirtd actif
sudo systemctl status libvirtd
# Si inactif :
sudo systemctl start libvirtd
sudo systemctl enable libvirtd
```

---

### Problème 4 : OpenLDAP "Omitting slapd configuration"

**Symptôme :** `dpkg-reconfigure slapd` n'affiche aucune question

**Cause :** Tu as répondu "YES" à "Omit LDAP server configuration?" lors de l'installation initiale.

**Solution : Purger Complètement LDAP**

```bash
# 1. Supprimer package + données
sudo apt purge -y slapd
sudo rm -rf /var/lib/ldap /etc/ldap/slapd.d

# 2. Réinstaller proprement
sudo apt install -y slapd ldap-utils
# ⚠️ Répondre "NO" à "Omit OpenLDAP server configuration?"

# 3. Reconfigurer
sudo dpkg-reconfigure slapd
# Répondre :
# - Omit configuration? NO
# - Domain: iris-nice.local
# - Org: École IRIS Nice
# - Password: [ton password admin]
# - Backend: MDB
# - Remove when purged? NO
# - Move old database? YES

# 4. Valider
ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local"
# Doit afficher la base root créée
```

---

### Problème 5 : SSH Refuse Connexion (Port 2222)

**Symptôme :** `ssh: connect to host localhost port 2222: Connection refused`

**Solutions :**

```bash
# 1. Vérifier SSH actif dans VM (console VirtualBox)
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable ssh

# 2. Tester depuis la VM
ssh remss@localhost
# Si OK localement → Problème redirection port VirtualBox

# 3. Vérifier redirection port VirtualBox
# Interface VirtualBox → VM → Configuration → Réseau → Avancé → Redirection de ports
# Doit exister : SSH | TCP | 127.0.0.1 | 2222 | (vide) | 22
```

---

### Problème 6 : LDAP Import Échoue "Database Already Contains Entries"

**Cause :** Base LDAP non vidée avant import

**Solution :**

```bash
sudo systemctl stop slapd
sudo rm -rf /var/lib/ldap/*
sudo rm -rf /etc/ldap/slapd.d/*
# Recommencer procédure dpkg-reconfigure + slapadd
```

---

### Problème 7 : Espace Disque VM Plein

**Vérification :**

```bash
df -h
# Si / ou /var à >90% :
```

**Libérer espace :**

```bash
# Nettoyer APT cache
sudo apt clean
sudo apt autoremove

# Supprimer vieux backups
sudo find /mnt/backup/ldap/ -name "backup_*.ldif" -mtime +2 -delete

# Supprimer logs anciens
sudo journalctl --vacuum-time=7d
```

---

## ANNEXE C : CHECKLIST PRÉ-TEST

**Avant lancer tests PRA, vérifier :**

- [ ] VM Debian démarrée et accessible SSH (`ssh -p 2222 remss@localhost`)
- [ ] OpenLDAP actif (`sudo systemctl status slapd`)
- [ ] Utilisateurs LDAP présents (`ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)"`)
- [ ] KVM fonctionnel (`virsh list --all`)
- [ ] VM test créée (`vm-test-01`)
- [ ] Backups créés (`ls /mnt/backup/{ldap,vms}/`)
- [ ] Scripts backup exécutables (`sudo /usr/local/bin/backup-ldap.sh`)
- [ ] Documentation procédures ouverte (fichiers `.md` RP-02)
- [ ] Chronomètre prêt (pour mesurer RTO)
- [ ] Template PV tests ouvert (`PV_TESTS_RESTAURATION.md`)

---

## PROCHAINES ÉTAPES

1. **Exécuter tests PRA** (Phases 3)
2. **Rédiger PV tests** (compléter templates)
3. **Comparer RTO réels vs objectifs** (valider dimensionnement)
4. **Identifier améliorations procédures** (si erreurs/lenteurs)
5. **Préparer démonstration** (si présentation orale BTS)

---

**Bon courage pour les tests ! 🚀**

**Questions/Blocages :** Revenir vers moi avec logs/captures erreurs.
