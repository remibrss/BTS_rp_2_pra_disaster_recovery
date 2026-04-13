# DOCUMENTATION TECHNIQUE - AUTOMATISATION PRA ANSIBLE

**Projet** : RP-02 Plan de Reprise d'Activité  
**Auteur** : Rémi BEARS (BTS SIO SISR)  
**Date** : 08/04/2026  
**Version** : 1.0  
**École** : IRIS Nice (Mediaschool)

---

## 1. ARCHITECTURE GLOBALE

### 1.1 Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────┐
│                    SERVEUR DEBIAN 13 "TRIXIE"                   │
│                                                                 │
│  ┌───────────────┐      ┌─────────────────────────────────┐    │
│  │  CRON         │─────>│  ANSIBLE PLAYBOOK               │    │
│  │  (mensuel)    │      │  /etc/ansible/pra-tests.yml     │    │
│  └───────────────┘      └─────────────────────────────────┘    │
│                                   │                             │
│                                   ▼                             │
│                    ┌──────────────────────────┐                 │
│                    │   MODULES ANSIBLE        │                 │
│                    ├──────────────────────────┤                 │
│                    │ • virsh (VM KVM)         │                 │
│                    │ • systemd (slapd)        │                 │
│                    │ • shell (slapadd)        │                 │
│                    │ • template (Jinja2)      │                 │
│                    │ • mail (SMTP)            │                 │
│                    └──────────────────────────┘                 │
│                                   │                             │
│                    ┌──────────────┴──────────────┐              │
│                    ▼                             ▼              │
│         ┌──────────────────┐          ┌──────────────────┐     │
│         │  VM KVM          │          │  OpenLDAP        │     │
│         │  (libvirt)       │          │  (slapd)         │     │
│         └──────────────────┘          └──────────────────┘     │
│                    │                             │              │
│                    ▼                             ▼              │
│         ┌──────────────────────────────────────────────┐       │
│         │          RÉSULTATS TESTS                     │       │
│         ├──────────────────────────────────────────────┤       │
│         │ • PV Markdown (/var/pra/pv/)                 │       │
│         │ • Logs JSON (/var/log/pra-tests/)            │       │
│         │ • Email SMTP (yan@iris-nice.fr)              │       │
│         └──────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Flux d'exécution

```
┌────────────────────────────────────────────────────────────────┐
│ 1. DÉCLENCHEMENT                                               │
│    cron : 0 2 1 * * (1er du mois, 02h00)                       │
└────────────────────────────────────────────────────────────────┘
                            ▼
┌────────────────────────────────────────────────────────────────┐
│ 2. PRÉPARATION                                                 │
│    • Créer répertoires (/var/log/pra-tests, /var/pra/pv)      │
│    • Vérifier backups existent                                 │
│    • Timestamp début                                           │
└────────────────────────────────────────────────────────────────┘
                            ▼
┌────────────────────────────────────────────────────────────────┐
│ 3. TEST VM KVM (bloc rescue)                                   │
│    • Détruire VM existante                                     │
│    • Restaurer depuis /backup/vm-debian-test.xml               │
│    • Vérifier état running                                     │
│    • Mesurer durée vs RTO 4h                                   │
│    → Résultat: SUCCESS/FAILED + durée                          │
└────────────────────────────────────────────────────────────────┘
                            ▼
┌────────────────────────────────────────────────────────────────┐
│ 4. TEST OPENLDAP (bloc rescue)                                 │
│    • Arrêter slapd                                             │
│    • Vider /var/lib/ldap/                                      │
│    • dpkg-reconfigure slapd                                    │
│    • slapadd -c -l /backup/openldap-backup.ldif                │
│    • Démarrer slapd                                            │
│    • Tester ldapsearch                                         │
│    • Mesurer durée vs RTO 2h                                   │
│    → Résultat: SUCCESS/FAILED + durée + nb entrées             │
└────────────────────────────────────────────────────────────────┘
                            ▼
┌────────────────────────────────────────────────────────────────┐
│ 5. GÉNÉRATION PV                                               │
│    • Template Jinja2 (/etc/ansible/templates/pv-test-pra.md.j2)│
│    • Variables: statuts, durées, RTO, erreurs                  │
│    • Sortie: /var/pra/pv/PV-Test-PRA-YYYY-MM-DD.md             │
└────────────────────────────────────────────────────────────────┘
                            ▼
┌────────────────────────────────────────────────────────────────┐
│ 6. NOTIFICATION EMAIL                                          │
│    • SMTP localhost:25                                         │
│    • Succès: [PRA] Tests réussis                               │
│    • Échec: [PRA] ÉCHEC tests → ACTION REQUISE                 │
│    • Destinataire: yan@iris-nice.fr                            │
└────────────────────────────────────────────────────────────────┘
                            ▼
┌────────────────────────────────────────────────────────────────┐
│ 7. NETTOYAGE                                                   │
│    • Supprimer /var/pra/temp/                                  │
│    • Archiver logs >90 jours (gzip)                            │
└────────────────────────────────────────────────────────────────┘
```

---

## 2. INSTALLATION

### 2.1 Prérequis système

| Composant | Version minimum | Installation |
|-----------|----------------|--------------|
| Debian | 13 "Trixie" (testing) | Installé ✅ |
| Ansible | 2.14+ | `apt install ansible` |
| libvirt | 9.0+ | `apt install libvirt-daemon-system` |
| OpenLDAP | 2.6+ | `apt install slapd ldap-utils` |
| Python | 3.11+ | Installé par défaut Debian 13 |
| Postfix/SMTP | Any | `apt install postfix mailutils` |

### 2.2 Installation Ansible

```bash
# 1. Installer Ansible
sudo apt update
sudo apt install -y ansible python3-pip

# 2. Vérifier version
ansible --version
# Attendu: ansible [core 2.14+]

# 3. Créer répertoires
sudo mkdir -p /etc/ansible/templates
sudo mkdir -p /var/log/pra-tests
sudo mkdir -p /var/pra/pv
sudo mkdir -p /backup

# 4. Copier playbook
sudo cp ansible-pra-tests.yml /etc/ansible/pra-tests.yml

# 5. Copier template
sudo cp ansible-templates-pv-test-pra.md.j2 /etc/ansible/templates/pv-test-pra.md.j2

# 6. Permissions
sudo chmod 644 /etc/ansible/pra-tests.yml
sudo chmod 644 /etc/ansible/templates/pv-test-pra.md.j2
sudo chmod 755 /var/log/pra-tests
sudo chmod 755 /var/pra/pv
```

### 2.3 Configuration SMTP (notifications email)

```bash
# 1. Installer Postfix (si pas déjà fait)
sudo apt install -y postfix mailutils

# Configuration Postfix (choisir "Local only")
sudo dpkg-reconfigure postfix

# 2. Tester envoi email
echo "Test PRA notification" | mail -s "Test Ansible" yan@iris-nice.fr

# 3. Vérifier logs Postfix
sudo tail -f /var/log/mail.log
```

### 2.4 Configuration cron

```bash
# Créer fichier cron
sudo tee /etc/cron.d/pra-tests <<EOF
# Tests PRA automatisés mensuels
# Exécution : 1er jour du mois à 02h00
# Responsable : Yan (yan@iris-nice.fr)

SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# Tests PRA mensuels
0 2 1 * * root /usr/bin/ansible-playbook /etc/ansible/pra-tests.yml >> /var/log/pra-tests/cron.log 2>&1
EOF

# Permissions
sudo chmod 644 /etc/cron.d/pra-tests

# Vérifier syntaxe cron
cat /etc/cron.d/pra-tests
```

---

## 3. CONFIGURATION

### 3.1 Variables Ansible (ansible-pra-tests.yml)

```yaml
vars:
  # Répertoires
  pra_backup_dir: "/backup"              # Backups VM + LDAP
  pra_log_dir: "/var/log/pra-tests"      # Logs JSON + erreurs
  pra_pv_dir: "/var/pra/pv"              # PV générés
  
  # VM KVM
  vm_name: "vm-debian-test"              # Nom VM à restaurer
  vm_backup_path: "/backup/vm-debian-test.xml"
  vm_disk_backup: "/backup/vm-debian-test.qcow2"
  
  # OpenLDAP
  ldap_backup_path: "/backup/openldap-backup.ldif"
  ldap_base_dn: "dc=iris-nice,dc=local"
  ldap_admin_password: "{{ lookup('env', 'LDAP_ADMIN_PASSWORD') }}"
  
  # Email
  smtp_host: "localhost"                 # Serveur SMTP
  smtp_port: 25
  email_from: "pra-tests@iris-nice.local"
  email_to: "yan@iris-nice.fr"           # Destinataire alertes
```

**⚠️ Important** : Adapter ces variables à votre environnement.

### 3.2 Mot de passe LDAP sécurisé

Option 1 : Variable d'environnement (recommandé)

```bash
# Ajouter dans /etc/environment
echo 'LDAP_ADMIN_PASSWORD="VotreMotDePasse"' | sudo tee -a /etc/environment
source /etc/environment
```

Option 2 : Ansible Vault (production)

```bash
# Créer fichier vault
ansible-vault create /etc/ansible/vault.yml

# Contenu:
# ldap_admin_password: "VotreMotDePasse"

# Modifier playbook pour inclure:
# vars_files:
#   - /etc/ansible/vault.yml

# Exécuter avec:
# ansible-playbook /etc/ansible/pra-tests.yml --ask-vault-pass
```

### 3.3 Adaptation template Jinja2

Fichier : `/etc/ansible/templates/pv-test-pra.md.j2`

Variables disponibles :
- `{{ test_timestamp }}` : Date/heure ISO 8601
- `{{ vm_test_status }}` : SUCCESS/FAILED
- `{{ vm_restore_duration }}` : Durée secondes
- `{{ ldap_test_status }}` : SUCCESS/FAILED
- `{{ ldap_restore_duration }}` : Durée secondes
- `{{ ldap_entries_restored }}` : Nombre entrées
- `{{ global_test_status }}` : SUCCESS/PARTIAL/FAILED

---

## 4. UTILISATION

### 4.1 Exécution manuelle

```bash
# Test complet
sudo ansible-playbook /etc/ansible/pra-tests.yml

# Test VM uniquement
sudo ansible-playbook /etc/ansible/pra-tests.yml --tags vm

# Test LDAP uniquement
sudo ansible-playbook /etc/ansible/pra-tests.yml --tags ldap

# Générer PV sans tests (dry-run)
sudo ansible-playbook /etc/ansible/pra-tests.yml --check

# Mode verbose (debug)
sudo ansible-playbook /etc/ansible/pra-tests.yml -vvv
```

### 4.2 Vérification résultats

```bash
# Consulter PV généré
cat /var/pra/pv/PV-Test-PRA-$(date +%Y-%m-%d).md

# Consulter logs JSON
cat /var/log/pra-tests/vm-result-$(date +%Y-%m-%d).json
cat /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json

# Consulter logs erreurs (si échec)
cat /var/log/pra-tests/vm-error-$(date +%Y-%m-%d).log
cat /var/log/pra-tests/ldap-error-$(date +%Y-%m-%d).log

# Vérifier email envoyé
sudo tail -20 /var/log/mail.log
```

### 4.3 Lister PV archivés

```bash
# Tous les PV
ls -lh /var/pra/pv/

# PV 2026
ls -lh /var/pra/pv/PV-Test-PRA-2026-*.md

# Dernier PV
ls -t /var/pra/pv/ | head -1
```

---

## 5. STRUCTURE FICHIERS

```
/etc/ansible/
├── pra-tests.yml                    # Playbook principal (200 lignes)
└── templates/
    └── pv-test-pra.md.j2            # Template PV (50 lignes)

/var/log/pra-tests/
├── vm-result-2026-04-01.json        # Résultat VM JSON
├── ldap-result-2026-04-01.json      # Résultat LDAP JSON
├── vm-error-2026-04-01.log          # Erreurs VM (si échec)
├── ldap-error-2026-04-01.log        # Erreurs LDAP (si échec)
└── cron.log                         # Logs cron

/var/pra/pv/
└── PV-Test-PRA-2026-04-01.md        # PV généré (conforme ISO 22301)

/backup/
├── vm-debian-test.xml               # Définition VM KVM
├── vm-debian-test.qcow2             # Disque VM
└── openldap-backup.ldif             # Dump LDAP

/etc/cron.d/
└── pra-tests                        # Planification mensuelle
```

---

## 6. GESTION ERREURS

### 6.1 Blocs rescue Ansible

Le playbook utilise des **blocs rescue** pour capturer les erreurs :

```yaml
- name: "[VM] Bloc restauration VM KVM"
  block:
    - name: Restaurer VM
      command: virsh restore {{ vm_backup_path }}
  
  rescue:
    - name: Enregistrer échec
      set_fact:
        vm_test_status: "FAILED"
        vm_test_message: "{{ ansible_failed_result.msg }}"
  
  always:
    - name: Logger résultat
      copy:
        content: "{{ vm_test_status }}"
        dest: /var/log/pra-tests/vm-result.json
```

### 6.2 Types d'erreurs gérées

| Erreur | Détection | Action |
|--------|-----------|--------|
| Backup manquant | `stat` module | Échec immédiat + email |
| VM restore échec | `virsh restore` rc!=0 | Rescue + log erreur |
| LDAP restore échec | `slapadd` échec | Rescue + redémarrage slapd |
| SMTP indisponible | Module `mail` timeout | Log warning (pas bloquant) |
| Disque plein | Task `copy` échec | Échec + email critique |

### 6.3 Notifications email

**Email succès** :
- Subject : `[PRA] Tests réussis - 2026-04-01`
- Body : Résumé tests, durées, RTO, lien PV

**Email échec/partiel** :
- Subject : `[PRA] ÉCHEC tests - 2026-04-01`
- Body : Détails erreurs, logs, **ACTION REQUISE**

---

## 7. MAINTENANCE

### 7.1 Archivage logs (automatique)

Le playbook archive automatiquement les logs >90 jours :

```yaml
- name: Archiver logs anciens (>90 jours)
  shell: |
    find /var/log/pra-tests -name "*.log" -mtime +90 -exec gzip {} \;
    find /var/log/pra-tests -name "*.json" -mtime +90 -exec gzip {} \;
```

Résultat :
```
/var/log/pra-tests/
├── vm-result-2026-01-01.json.gz     # Archivé (>90j)
├── ldap-result-2026-01-01.json.gz
└── vm-result-2026-04-01.json        # Récent (<90j)
```

### 7.2 Rotation PV (manuel)

Les PV doivent être conservés **5 ans** (ISO 22301:2019 clause 8.6) :

```bash
# Lister PV >5 ans
find /var/pra/pv -name "PV-*.md" -mtime +1825

# Archiver PV 2021 (exemple)
tar -czf /backup/pv-2021.tar.gz /var/pra/pv/PV-Test-PRA-2021-*.md
rm /var/pra/pv/PV-Test-PRA-2021-*.md
```

### 7.3 Vérification santé playbook

```bash
# 1. Vérifier syntaxe YAML
ansible-playbook /etc/ansible/pra-tests.yml --syntax-check

# 2. Dry-run (--check)
ansible-playbook /etc/ansible/pra-tests.yml --check

# 3. Lister tasks
ansible-playbook /etc/ansible/pra-tests.yml --list-tasks

# 4. Lister tags
ansible-playbook /etc/ansible/pra-tests.yml --list-tags
```

---

## 8. SÉCURITÉ

### 8.1 Permissions fichiers

```bash
# Playbook (lecture seule root)
sudo chown root:root /etc/ansible/pra-tests.yml
sudo chmod 600 /etc/ansible/pra-tests.yml

# Logs (lecture root + groupe adm)
sudo chown root:adm /var/log/pra-tests
sudo chmod 750 /var/log/pra-tests

# PV (lecture publique, archivage)
sudo chmod 644 /var/pra/pv/*.md
```

### 8.2 Secrets

**❌ NE PAS** :
- Hardcoder mots de passe dans playbook
- Commiter vault.yml dans Git
- Envoyer mots de passe par email

**✅ FAIRE** :
- Utiliser Ansible Vault pour secrets
- Variables d'environnement pour mdp LDAP
- Restreindre accès playbook (chmod 600)

### 8.3 Audit trail

Tous les tests génèrent des logs horodatés :

```json
{
  "timestamp": "2026-04-01T02:00:15+02:00",
  "test": "vm_kvm_restore",
  "status": "SUCCESS",
  "duration_seconds": 16,
  "rto_objectif_seconds": 14400,
  "rto_respecte": true,
  "message": "VM restaurée et démarrée en 16s"
}
```

Conservation : **5 ans** (ISO 22301).

---

## 9. DÉPANNAGE

### 9.1 Problèmes courants

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `virsh restore` échec | Backup XML invalide | Vérifier `virsh dumpxml vm-name` |
| `slapadd` MDB_KEYEXIST | Entrée racine en double | **NORMAL** avec `-c`, continuer |
| Email non reçu | Postfix non configuré | `sudo systemctl status postfix` |
| Cron non exécuté | Syntaxe cron invalide | Vérifier `/var/log/syslog` |
| Disque plein | Logs non archivés | `df -h`, nettoyer `/var/log/pra-tests` |

### 9.2 Commandes debug

```bash
# Vérifier état libvirt
sudo virsh list --all

# Vérifier état slapd
sudo systemctl status slapd
sudo ldapsearch -x -b "dc=iris-nice,dc=local" -LLL

# Tester SMTP
echo "Test" | mail -s "Test" yan@iris-nice.fr
sudo tail -f /var/log/mail.log

# Logs Ansible verbeux
sudo ansible-playbook /etc/ansible/pra-tests.yml -vvv

# Vérifier cron
sudo grep pra-tests /var/log/syslog
```

### 9.3 Réinitialisation complète

```bash
# ⚠️ ATTENTION : Efface tous les résultats tests

# 1. Arrêter cron
sudo rm /etc/cron.d/pra-tests

# 2. Nettoyer logs
sudo rm -rf /var/log/pra-tests/*

# 3. Nettoyer PV (SAUF archivage 5 ans)
sudo rm /var/pra/pv/PV-Test-PRA-$(date +%Y)-*.md

# 4. Réinstaller
# (voir section 2. INSTALLATION)
```

---

## 10. CONFORMITÉ ISO 22301

### 10.1 Clause 8.6 : Tests périodiques PRA

| Exigence ISO 22301 | Implémentation Ansible |
|--------------------|------------------------|
| Tests périodiques | ✅ Cron mensuel (1er du mois) |
| Documentation tests | ✅ PV automatique Jinja2 |
| Résultats mesurables | ✅ Durées RTO, taux succès |
| Conservation 5 ans | ✅ PV archivés `/var/pra/pv/` |
| Revue résultats | ✅ Email automatique responsable |
| Amélioration continue | ✅ Logs JSON analysables |

### 10.2 Traçabilité

Chaque test génère :
1. **PV Markdown** : Document formel, signable
2. **Logs JSON** : Données structurées, analysables
3. **Email notification** : Alerte temps réel
4. **Logs système** : Syslog, mail.log, cron

### 10.3 Archivage légal

```bash
# Structure archivage 5 ans
/backup/pra-archives/
├── 2026/
│   ├── PV-Test-PRA-2026-01-01.md
│   ├── PV-Test-PRA-2026-02-01.md
│   └── ...
├── 2025/
└── 2024/

# Script archivage annuel (exemple)
#!/bin/bash
YEAR=$(date +%Y --date="last year")
mkdir -p /backup/pra-archives/$YEAR
mv /var/pra/pv/PV-Test-PRA-$YEAR-*.md /backup/pra-archives/$YEAR/
```

---

## 11. ÉVOLUTIONS FUTURES

### 11.1 Améliorations possibles

| Amélioration | Complexité | Bénéfice |
|--------------|-----------|----------|
| Tests fonctionnels VM (SSH, ping) | Faible | Validation complète |
| Dashboard Grafana résultats | Moyenne | Visualisation historique |
| Intégration Slack/Teams | Faible | Notifications modernes |
| Tests restauration incrémentale | Élevée | Réduction RTO |
| Parallélisation tests (async) | Moyenne | Gain temps total |

### 11.2 Métriques à collecter

```bash
# Script collecte métriques (exemple)
#!/bin/bash
# Analyse logs JSON pour métriques annuelles

jq -s '[.[] | {
  date: .timestamp,
  vm_duration: .duration_seconds,
  ldap_duration: .duration_seconds
}]' /var/log/pra-tests/vm-result-2026-*.json

# Sortie : CSV pour analyse Excel/Grafana
```

---

## 12. SUPPORT

### 12.1 Contacts

| Rôle | Nom | Email | Téléphone |
|------|-----|-------|-----------|
| Responsable Technique | Yan | yan@iris-nice.fr | - |
| Auteur playbook | Rémi BEARS | remi.bears@iris-nice.fr | - |

### 12.2 Ressources

- **Ansible Documentation** : https://docs.ansible.com/
- **ISO 22301:2019** : Standard international BCMS
- **Libvirt Documentation** : https://libvirt.org/docs.html
- **OpenLDAP Admin Guide** : https://www.openldap.org/doc/admin24/

---

**Document rédigé par** : Rémi BEARS  
**École** : IRIS Nice (Mediaschool)  
**Formation** : BTS SIO option SISR  
**Date** : 08/04/2026  
**Version** : 1.0
