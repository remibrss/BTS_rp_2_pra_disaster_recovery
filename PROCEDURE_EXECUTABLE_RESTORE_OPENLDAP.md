# PROCÉDURE EXÉCUTABLE : Restauration OpenLDAP
## Plan de Reprise d'Activité — École IRIS Nice

**Version :** 2.0 (Linux)  
**Service :** OpenLDAP (slapd) — Annuaire Central  
**RPO :** 4 heures | **RTO :** 2 heures  
**Criticité :** CRITIQUE (bloque FreeRADIUS + Samba)

---

## CONTEXTE D'UTILISATION

### Quand Utiliser Cette Procédure ?

| Symptôme | Diagnostic | Action |
|----------|------------|--------|
| Authentifications LDAP échouent (`ldapsearch` vide) | Base LDAP corrompue | **OUI — Cette procédure** |
| Service `slapd` refuse de démarrer | Config LDAP invalide ou base corrompue | **OUI — Cette procédure** |
| Erreur `ldapmodify: Invalid syntax` persistante | Corruption index LDAP | **OUI — Cette procédure** |
| Pertes entrées LDAP (utilisateurs disparus) | Suppression accidentelle ou corruption | **OUI — Cette procédure** |
| Serveur physique remplacé (nouveau disque) | Sinistre matériel | **OUI — Cette procédure** |

### Prérequis OBLIGATOIRES

- [ ] Serveur Linux opérationnel (Debian 13 "Trixie" ou Ubuntu 22.04 LTS)
- [ ] Paquet `slapd` installé (`sudo apt install slapd ldap-utils`)
- [ ] **Backup LDIF valide** dans `/mnt/backup/ldap/backup_YYYYMMDD_HHMMSS.ldif`
- [ ] Accès root ou sudo
- [ ] Mot de passe admin LDAP connu (`cn=admin,dc=iris-nice,dc=local`)

### Durée Estimée

**30-45 minutes** (hors investigation initiale)

---

## PHASE 1 : INVESTIGATION ET DIAGNOSTIC (10 min)

### Étape 1.1 : Vérifier État Service

```bash
# === Vérifier statut slapd ===
sudo systemctl status slapd

# Sorties possibles :
# ✅ "active (running)" → Service OK, problème ailleurs (pas cette procédure)
# ❌ "failed" → Continuer cette procédure
# ⚠️ "active (exited)" → Service démarré mais inopérant → Continuer
```

**Si service actif mais auth échouent :**

```bash
# === Test connexion LDAP basique ===
ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local" "(uid=*)" uid

# Réponse attendue : Liste utilisateurs (dn: uid=etudiant1,ou=users,dc=iris-nice,dc=local)
# Si vide ou erreur "Can't contact LDAP server" → Corruption base
```

### Étape 1.2 : Examiner Logs

```bash
# === Chercher erreurs LDAP dans syslog ===
sudo tail -100 /var/log/syslog | grep -i slapd

# Erreurs critiques indiquant corruption :
# - "mdb_db_open: database corrupt"
# - "unable to open database"
# - "bdb_db_open: database may not be consistent"
# - "hdb_db_open: database corrupted"
```

**Si erreurs détectées → Continuer restauration**

### Étape 1.3 : Localiser Backup Valide

```bash
# === Lister backups disponibles ===
ls -lh /mnt/backup/ldap/ | tail -10

# Exemple sortie :
# -rw-r--r-- 1 root root 156K Apr  7 02:00 backup_20260407_020000.ldif
# -rw-r--r-- 1 root root 158K Apr  7 06:00 backup_20260407_060000.ldif
# -rw-r--r-- 1 root root 160K Apr  7 10:00 backup_20260407_100000.ldif

# === Identifier backup le plus récent AVANT corruption ===
# Si corruption détectée à 10h30 → Prendre backup 06h00 (dernier valide)
BACKUP_FILE=/mnt/backup/ldap/backup_20260407_060000.ldif
```

**⚠️ POINT DE DÉCISION :**

- RPO 4h → Perte max 4h de données acceptable ?
- Si backup J-1 (perte 24h) = CRITIQUE → Escalader direction avant continuer

### Étape 1.4 : Vérifier Intégrité Backup

```bash
# === Vérifier fichier LDIF lisible et valide ===
head -20 $BACKUP_FILE

# Doit afficher :
# dn: dc=iris-nice,dc=local
# objectClass: top
# objectClass: dcObject
# ...

# === Compter entrées dans backup ===
grep -c "^dn:" $BACKUP_FILE

# Réponse attendue : 100-500 (selon nb utilisateurs)
# Si 0 ou erreur lecture → Backup corrompu → Prendre backup J-1
```

**Si backup valide → Passer Phase 2**

---

## PHASE 2 : ARRÊT ET SAUVEGARDE BASE ACTUELLE (5 min)

### Étape 2.1 : Arrêt Service LDAP

```bash
# === Arrêt propre slapd ===
sudo systemctl stop slapd

# === Vérification arrêt ===
sudo systemctl status slapd | grep "Active:"
# Doit afficher "inactive (dead)"

# === Vérifier aucun processus slapd résiduel ===
ps aux | grep slapd | grep -v grep
# Si processus restant → Forcer kill :
# sudo pkill -9 slapd
```

### Étape 2.2 : Sauvegarde Base Corrompue (Précaution)

```bash
# === Créer backup base corrompue (forensique) ===
DATE=$(date +%Y%m%d_%H%M%S)
sudo mkdir -p /root/ldap-corrupt-backup-${DATE}

sudo cp -a /var/lib/ldap/ /root/ldap-corrupt-backup-${DATE}/lib-ldap/
sudo cp -a /etc/ldap/slapd.d/ /root/ldap-corrupt-backup-${DATE}/slapd.d/

# === Optionnel : Tenter export LDIF base actuelle ===
sudo slapcat -n 1 -l /root/ldap-corrupt-backup-${DATE}/current-dump.ldif
# ⚠️ Peut échouer si corruption sévère (erreur ignorable)
```

**Pourquoi ?** Si restauration échoue, forensique disponible.

---

## PHASE 3 : SUPPRESSION BASE CORROMPUE (5 min)

### Étape 3.1 : Suppression Données LDAP

```bash
# === Supprimer base de données LDAP ===
sudo rm -rf /var/lib/ldap/*

# ⚠️ DANGER : Suppression IRRÉVERSIBLE
# S'assurer backup valide AVANT (Étape 1.4)

# === Supprimer configuration dynamique ===
sudo rm -rf /etc/ldap/slapd.d/*
```

**⚠️ POINT DE NON-RETOUR :** Après cette étape, seul backup LDIF peut restaurer données.

### Étape 3.2 : Vérification Suppression

```bash
# === Confirmer répertoires vides ===
ls -la /var/lib/ldap/
ls -la /etc/ldap/slapd.d/

# Doivent être vides (seulement . et ..)
```

---

## PHASE 4 : RÉINITIALISATION CONFIGURATION LDAP (10 min)

### Étape 4.1 : Reconfiguration Paquet slapd

```bash
# === Lancer assistant configuration ===
sudo dpkg-reconfigure slapd
```

**Réponses assistant (CRUCIAL — Noter exactement) :**

| Question | Réponse | Explication |
|----------|---------|-------------|
| **Omit OpenLDAP server configuration?** | **No** | Configurer serveur LDAP |
| **DNS domain name** | **iris-nice.local** | Domaine école (détermine DN base) |
| **Organization name** | **École IRIS Nice** | Nom organisation (attribut o=) |
| **Administrator password** | **[MOT DE PASSE ADMIN]** | Password `cn=admin,dc=iris-nice,dc=local` |
| **Database backend** | **MDB** | Moteur BDD moderne (recommandé) |
| **Remove database when slapd is purged?** | **No** | Éviter perte accidentelle future |

**⚠️ ATTENTION Mot de Passe :**

- Utiliser **MÊME password qu'avant** (documenté dans coffre-fort mots de passe)
- Si password perdu : FreeRADIUS/Samba devront être reconfigurés

### Étape 4.2 : Vérification Config Générée

```bash
# === Vérifier création config ===
ls -la /etc/ldap/slapd.d/cn=config/

# Doit contenir :
# - olcDatabase={0}config.ldif
# - olcDatabase={1}mdb.ldif
# - cn=schema/

# === Vérifier base vide créée ===
sudo slapcat -n 1
# Doit afficher seulement entrée racine :
# dn: dc=iris-nice,dc=local
# objectClass: top
```

---

## PHASE 5 : IMPORT BACKUP LDIF (10 min)

### Étape 5.1 : Import Données

```bash
# === Variable backup (définie Étape 1.3) ===
BACKUP_FILE=/mnt/backup/ldap/backup_20260407_060000.ldif

# === Import LDIF via slapadd ===
sudo slapadd -F /etc/ldap/slapd.d -n 1 -l $BACKUP_FILE

# Sortie attendue :
# _#################### 100.00% eta   none elapsed            none fast!
# Closing DB...
# (Durée : 2-5 min pour 1000-5000 entrées)
```

**Erreurs Possibles :**

| Erreur | Cause | Solution |
|--------|-------|----------|
| `database already contains entries` | Base non vidée Étape 3 | `sudo rm -rf /var/lib/ldap/* && sudo slapadd...` |
| `unable to open ldif file` | Chemin LDIF incorrect | Vérifier `echo $BACKUP_FILE` et refaire Étape 1.3 |
| `ldif_read_file: checksum error` | Backup corrompu | Prendre backup J-1 |
| `bdb_db_open: database may be damaged` | Config invalide | Refaire Étape 4.1 (dpkg-reconfigure) |

### Étape 5.2 : Correction Permissions

```bash
# === Attribuer propriété openldap ===
sudo chown -R openldap:openldap /var/lib/ldap
sudo chown -R openldap:openldap /etc/ldap/slapd.d

# === Vérification permissions ===
ls -ld /var/lib/ldap
# Doit afficher : drwxr-x--- 2 openldap openldap ...
```

**Pourquoi ?** `slapadd` lancé en root crée fichiers root → slapd (user openldap) ne peut pas lire.

---

## PHASE 6 : REDÉMARRAGE ET VALIDATION (10 min)

### Étape 6.1 : Démarrage Service

```bash
# === Démarrer slapd ===
sudo systemctl start slapd

# === Vérifier statut ===
sudo systemctl status slapd

# Doit afficher :
# ● slapd.service - LSB: OpenLDAP standalone server (Lightweight Directory Access Protocol)
#    Loaded: loaded (...)
#    Active: active (running) since Mon 2026-04-07 10:45:22 CEST; 5s ago
```

**Si échec démarrage :**

```bash
# === Déboguer en mode verbose ===
sudo slapd -d 256 -F /etc/ldap/slapd.d -h ldap://localhost

# Chercher erreur dans sortie console
# Ctrl+C pour arrêter
```

### Étape 6.2 : Tests Fonctionnels Critiques

#### Test 1 : Connexion Anonyme

```bash
# === Recherche basique ===
ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local" "(uid=*)" uid | head -20

# Réponse attendue :
# dn: uid=etudiant1,ou=users,dc=iris-nice,dc=local
# uid: etudiant1
#
# dn: uid=prof1,ou=users,dc=iris-nice,dc=local
# uid: prof1
```

**✅ Si liste utilisateurs → Import OK**  
**❌ Si vide → Import échoué → Vérifier logs `/var/log/syslog`**

#### Test 2 : Authentification Admin

```bash
# === Test bind admin LDAP ===
ldapwhoami -x -D "cn=admin,dc=iris-nice,dc=local" -W

# Entrer password admin (défini Étape 4.1)
# Réponse attendue : dn:cn=admin,dc=iris-nice,dc=local
```

**❌ Si `ldap_bind: Invalid credentials (49)` → Password incorrect → Réinitialiser :**

```bash
sudo dpkg-reconfigure slapd  # Redéfinir password
```

#### Test 3 : Comptage Entrées

```bash
# === Compter utilisateurs restaurés ===
ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(objectClass=posixAccount)" uid | grep "dn:" | wc -l

# Comparer avec nb entrées backup (Étape 1.4)
# Exemple : Backup = 152 entrées, restauré = 152 → ✅ OK
```

### Étape 6.3 : Test Intégration FreeRADIUS

```bash
# === Redémarrer FreeRADIUS (utilise LDAP backend) ===
sudo systemctl restart freeradius

# === Test authentification RADIUS via LDAP ===
radtest etudiant1 password123 localhost 0 testing123

# Réponse attendue :
# Sent Access-Request Id 123 from 0.0.0.0:12345 to 127.0.0.1:1812 length 77
#         User-Name = "etudiant1"
#         User-Password = "password123"
# Received Access-Accept Id 123 from 127.0.0.1:1812 to 0.0.0.0:0 length 20
```

**✅ Access-Accept → LDAP + FreeRADIUS opérationnels**  
**❌ Access-Reject → Vérifier logs `/var/log/freeradius/radius.log`**

### Étape 6.4 : Test Accès Samba

```bash
# === Redémarrer Samba (utilise LDAP pour auth) ===
sudo systemctl restart smbd nmbd

# === Test liste partages ===
smbclient -L localhost -U etudiant1%password123

# Doit afficher :
#         Sharename       Type      Comment
#         ---------       ----      -------
#         Cours           Disk      Documents pédagogiques
#         TP              Disk      Travaux pratiques
```

**✅ Partages listés → Samba opérationnel**

---

## PHASE 7 : VALIDATION FINALE ET COMMUNICATION (5 min)

### Étape 7.1 : Checklist Validation

- [ ] Service slapd actif (`systemctl status slapd`)
- [ ] `ldapsearch` retourne utilisateurs
- [ ] Authentification admin LDAP OK (`ldapwhoami`)
- [ ] FreeRADIUS authentifie via LDAP (`radtest`)
- [ ] Samba accès partages OK (`smbclient -L`)
- [ ] Monitoring Zabbix LDAP UP (vérifier interface web)

### Étape 7.2 : Documentation Incident

```bash
# === Créer PV restauration ===
cat > /root/pv-restoration-ldap-$(date +%Y%m%d).txt <<EOF
=== PV RESTAURATION OPENLDAP ===
Date incident : $(date)
Cause : [Corruption base LDAP / Panne disque / Autre]
Backup utilisé : $BACKUP_FILE
Heure début restauration : [HH:MM]
Heure fin restauration : [HH:MM]
Durée totale : [XX min]
Perte données : [Comptes créés entre HH:MM et HH:MM]
Tests validation : OK
Responsable : Yan
EOF

# Envoyer PV à direction
mail -s "PV Restauration LDAP $(date +%Y-%m-%d)" direction@iris-nice.fr < /root/pv-restoration-ldap-$(date +%Y%m%d).txt
```

### Étape 7.3 : Communication Utilisateurs

**Email type :**

```
Objet : [RÉSOLU] Interruption Service Authentification — LDAP Restauré

Bonjour,

Le service d'authentification (Wi-Fi 802.1X, partages Samba) a été restauré à [HH:MM].

Incident : Corruption base de données LDAP
Durée interruption : [XX minutes]
Impact : Authentifications impossibles entre [HH:MM] et [HH:MM]

Perte de données : Comptes créés ce matin entre [HH:MM] et [HH:MM] — 
Si vous avez créé un compte durant cette période, merci de le recréer.

Services opérationnels :
✅ Wi-Fi 802.1X
✅ Partages Samba (Cours, TP)
✅ Accès VMs étudiants

Merci de votre compréhension.
Yan — Responsable Technique
```

---

## TROUBLESHOOTING AVANCÉ

### Problème 1 : slapd Démarre Mais `ldapsearch` Timeout

**Cause :** Firewall bloque port 389

```bash
# === Vérifier port LDAP ouvert ===
sudo netstat -tlnp | grep 389
# Doit afficher : tcp 0.0.0.0:389 ... LISTEN 1234/slapd

# === Tester connexion locale ===
telnet localhost 389
# Si échec connexion → Problème config slapd

# === Désactiver firewall temporairement ===
sudo ufw disable
ldapsearch -x -LLL -b "dc=iris-nice,dc=local"
# Si fonctionne → Firewall cause
sudo ufw allow 389/tcp
sudo ufw enable
```

### Problème 2 : Import LDIF Erreur "duplicate attribute value"

**Cause :** Backup LDIF contient doublons (rare)

```bash
# === Nettoyer backup LDIF ===
sudo ldapmodify -x -D "cn=admin,dc=iris-nice,dc=local" -W -f $BACKUP_FILE
# Mode manuel : corriger entrées en conflit
```

### Problème 3 : FreeRADIUS Après Restauration Refuse Auth

**Cause :** Password LDAP admin changé (FreeRADIUS utilise `cn=admin` pour bind)

```bash
# === Vérifier config FreeRADIUS LDAP module ===
sudo cat /etc/freeradius/3.0/mods-enabled/ldap

# Chercher ligne :
# identity = "cn=admin,dc=iris-nice,dc=local"
# password = XXXXXXXX

# === Mettre à jour password ===
sudo nano /etc/freeradius/3.0/mods-enabled/ldap
# Modifier password = "NOUVEAU_PASSWORD_ADMIN"

sudo systemctl restart freeradius
```

---

## ANNEXE : COMMANDES RAPIDES (AIDE-MÉMOIRE)

```bash
# === Restauration Express (sans explications) ===
sudo systemctl stop slapd
sudo rm -rf /var/lib/ldap/* /etc/ldap/slapd.d/*
sudo dpkg-reconfigure slapd  # Domain: iris-nice.local, Org: École IRIS Nice
sudo slapadd -F /etc/ldap/slapd.d -n 1 -l /mnt/backup/ldap/backup_LATEST.ldif
sudo chown -R openldap:openldap /var/lib/ldap /etc/ldap/slapd.d
sudo systemctl start slapd
ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)" uid
radtest etudiant1 password localhost 0 testing123
```

**Durée :** 15-20 min (expert)

---

## VALIDATION PROCÉDURE

| Critère | Statut |
|---------|--------|
| Procédure testée sur serveur test | ✅ OUI / ❌ NON |
| Durée réelle respecte RTO 2h | ✅ OUI / ❌ NON |
| Yan formé commandes slapcat/slapadd | ✅ OUI / ❌ NON |
| Backup LDIF valide disponible | ✅ OUI / ❌ NON |
| PV test restauration rédigé | ✅ OUI / ❌ NON |

**Date dernier test :** ___/___/______  
**Prochaine révision procédure :** Trimestrielle (tests obligatoires)

---

**Document opérationnel — Imprimer et conserver près du serveur**
