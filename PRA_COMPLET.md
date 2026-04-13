# Plan de Reprise d'Activité (PRA) Complet — École IRIS Nice
## Infrastructure Linux — Procédures Détaillées

**Version :** 2.0 (Linux)  
**Date :** 7 avril 2026  
**Auteur :** Rémi BEARS — BTS SIO SISR  
**État :** VERSION DÉFINITIVE  

---

## RÉSUMÉ EXÉCUTIF

### Contexte

L'École IRIS Nice héberge sur un **serveur physique unique Linux (Debian 13 "Trixie")** :

- 15 machines virtuelles KVM (étudiants SISR) représentant plusieurs mois de TP
- Un annuaire centralisé OpenLDAP (comptes utilisateurs)
- Un serveur FreeRADIUS (authentification Wi-Fi 802.1X)
- Services réseau (DNS Bind9, DHCP ISC, partages Samba, supervision Zabbix)

**Aucune redondance matérielle. Aucune sauvegarde documentée.**

En cas de défaillance (disque, carte mère, surtension), l'intégralité des données est menacée sans possibilité de reprise.

### Objectif du PRA

Ce PRA définit :

1. **Les procédures de restauration complètes** pour chaque service critique
2. **Les scénarios de sinistre** couverts (corruption, panne matérielle, ransomware, sinistre total)
3. **Les objectifs RPO/RTO** (voir `DEFINITION_RPO_RTO.md`)
4. **La chaîne de responsabilités** et escalade
5. **Les commandes exécutables pas-à-pas** pour restauration en urgence

**Public cible :** Yan (responsable technique) — Utilisable seul en situation d'urgence, sans intervention extérieure.

---

## TABLE DES MATIÈRES

1. [Chaîne de Responsabilités](#1-chaîne-de-responsabilités)
2. [Scénarios de Sinistre](#2-scénarios-de-sinistre)
3. [Procédures de Reprise par Service](#3-procédures-de-reprise-par-service)
   - 3.1 [Restauration OpenLDAP](#31-restauration-openldap)
   - 3.2 [Restauration VMs KVM](#32-restauration-vms-kvm)
   - 3.3 [Restauration FreeRADIUS](#33-restauration-freeradius)
   - 3.4 [Restauration DNS Bind9](#34-restauration-dns-bind9)
   - 3.5 [Restauration DHCP ISC](#35-restauration-dhcp-isc)
   - 3.6 [Restauration Partages Samba](#36-restauration-partages-samba)
   - 3.7 [Restauration Supervision Zabbix](#37-restauration-supervision-zabbix)
4. [Scénario 1 : Corruption Base LDAP](#4-scénario-1--corruption-base-ldap)
5. [Scénario 2 : Panne Disque Dur](#5-scénario-2--panne-disque-dur)
6. [Scénario 3 : Suppression Accidentelle VM Étudiant](#6-scénario-3--suppression-accidentelle-vm-étudiant)
7. [Scénario 4 : Ransomware](#7-scénario-4--ransomware)
8. [Scénario 5 : Sinistre Total (Serveur Détruit)](#8-scénario-5--sinistre-total-serveur-détruit)
9. [Annexes](#9-annexes)

---

## 1. Chaîne de Responsabilités

### 1.1 Organisation Décisionnelle

| Niveau | Rôle | Responsable | Délai Intervention | Décisions |
|--------|------|-------------|-------------------|-----------|
| **N1** | Détection + Diagnostic | Yan (responsable technique) | Immédiat | Qualifier gravité, activer PRA |
| **N2** | Validation Restauration | Direction IRIS Nice | 30min | Approuver interruption services, budget urgence |
| **N3** | Escalade Technique | ESN externe (si N1 bloqué) | 2h | Intervention spécialisée (matériel, expertise Linux) |

### 1.2 Contacts d'Urgence

```
Yan — Responsable Technique
 📧 yan@iris-nice.fr
 📞 +33 X XX XX XX XX (portable urgence)

Direction IRIS Nice
 📧 direction@iris-nice.fr
 📞 +33 X XX XX XX XX

ESN Support Linux (Escalade N3)
 📧 support@esn-partenaire.fr
 📞 +33 X XX XX XX XX (hotline 24/7)
 🔑 N° contrat : [À REMPLIR]
```

### 1.3 Matrice de Décision — Activation PRA

| Impact | Gravité | Décision | Délai Max |
|--------|---------|----------|----------|
| **OpenLDAP down** | CRITIQUE | Activation PRA immédiate (Yan) | 0h |
| **1-3 VMs perdues** | HAUTE | Restauration standard planifiée | 24h |
| **> 5 VMs perdues** | CRITIQUE | Activation PRA immédiate | 4h |
| **Serveur physique HS** | CRITIQUE | Activation PRA + Escalade N2/N3 | 0h |
| **Ransomware détecté** | CRITIQUE | Isolation réseau + PRA + Police | 0h |

---

## 2. Scénarios de Sinistre

### 2.1 Classification des Sinistres

| Type | Probabilité | Impact | Exemple | RTO |
|------|-------------|--------|---------|-----|
| **Corruption logicielle** | ÉLEVÉE (1/an) | HAUTE | Base LDAP corrompue, fichier VM défectueux | 2h |
| **Panne matérielle** | MOYENNE (1/3 ans) | CRITIQUE | Disque HS, carte mère défaillante, alim morte | 8h |
| **Erreur humaine** | ÉLEVÉE (2/an) | MOYENNE | Suppression accidentelle VM, commande rm -rf | 4h |
| **Ransomware** | FAIBLE (1/5 ans) | CRITIQUE | Chiffrement fichiers, exigence rançon | 24h |
| **Sinistre naturel** | TRÈS FAIBLE | CRITIQUE | Incendie, inondation, foudre | 72h |

**Sources statistiques :**
- Gartner 2024 : 60% pannes serveurs dues disques durs
- ANSSI 2023 : 1 ETI/5 victime ransomware dans 5 ans

---

## 3. Procédures de Reprise par Service

### 3.1 Restauration OpenLDAP

**RPO :** 4h | **RTO :** 2h  
**Criticité :** CRITIQUE (bloque FreeRADIUS + Samba)

#### Prérequis

- Serveur Linux fonctionnel (OS Debian/Ubuntu installé)
- Backup LDIF valide dans `/mnt/backup/ldap/`
- Paquets : `slapd`, `ldap-utils`

#### Procédure Restauration Complète

```bash
# === ÉTAPE 1 : Arrêt service LDAP ===
sudo systemctl stop slapd
# Durée : 5 secondes

# === ÉTAPE 2 : Vérification backup disponible ===
ls -lh /mnt/backup/ldap/backup_*.ldif | tail -5
# Identifier le backup le plus récent valide
# Exemple : backup_20260407_140000.ldif

# === ÉTAPE 3 : Suppression base corrompue ===
sudo rm -rf /var/lib/ldap/*
sudo rm -rf /etc/ldap/slapd.d/*
# ⚠️ DANGER : Suppression irréversible — S'assurer backup valide AVANT

# === ÉTAPE 4 : Réinitialisation configuration LDAP ===
sudo dpkg-reconfigure slapd
# Répondre :
#  - Domain: iris-nice.local
#  - Organization: École IRIS Nice
#  - Admin password: [MOT DE PASSE CONNU]
#  - Database backend: MDB
#  - Remove database when purging: No

# === ÉTAPE 5 : Import backup LDIF ===
BACKUP_FILE=/mnt/backup/ldap/backup_20260407_140000.ldif
sudo slapadd -F /etc/ldap/slapd.d -n 1 -l $BACKUP_FILE
# Durée estimée : 2-5 min pour 1000-5000 entrées
# ⚠️ Erreurs possibles :
#    - "database already contains entries" → Étape 3 non faite
#    - "unable to open ldif" → Fichier corrompu, prendre backup J-1

# === ÉTAPE 6 : Permissions ===
sudo chown -R openldap:openldap /var/lib/ldap
sudo chown -R openldap:openldap /etc/ldap/slapd.d

# === ÉTAPE 7 : Redémarrage service ===
sudo systemctl start slapd
sudo systemctl status slapd
# Vérifier : "active (running)" en vert

# === ÉTAPE 8 : Test fonctionnel ===
ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local" "(uid=*)" uid | head -20
# Doit afficher liste utilisateurs (étudiants, profs)
# Si vide → Échec import, vérifier logs /var/log/syslog
```

#### Validation Restauration

```bash
# Test 1 : Connexion admin LDAP
ldapwhoami -x -D "cn=admin,dc=iris-nice,dc=local" -W
# Entrer password admin → Doit afficher "dn:cn=admin,dc=iris-nice,dc=local"

# Test 2 : Comptage entrées
ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local" "(objectClass=*)" | grep "dn:" | wc -l
# Doit afficher ~100-500 (selon nb utilisateurs)

# Test 3 : Authentification FreeRADIUS (si déjà restauré)
radtest etudiant1 password123 localhost 0 testing123
# Doit afficher "Access-Accept"
```

#### Durée Totale : 30-45 minutes

#### Troubleshooting

| Erreur | Cause | Solution |
|--------|-------|----------|
| `slapadd: database already contains entries` | Base non vidée | `rm -rf /var/lib/ldap/*` et recommencer |
| `unable to open ldif: No such file` | Chemin backup incorrect | Vérifier `ls /mnt/backup/ldap/` |
| `ldapsearch` vide après import | Import échoué silencieusement | Vérifier `/var/log/syslog` pour erreurs slapadd |
| Service slapd ne démarre pas | Permissions incorrectes | `chown -R openldap:openldap /var/lib/ldap` |

**Checklist complète :** Voir `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`

---

### 3.2 Restauration VMs KVM

**RPO :** 24h | **RTO :** 4h  
**Criticité :** CRITIQUE

#### Prérequis

- Hyperviseur KVM/libvirt fonctionnel
- Backups dans `/mnt/backup/vms/` (fichiers .qcow2 + .xml)
- Espace disque suffisant (40GB/VM)

#### Stratégie Restauration

**Deux méthodes selon type backup :**

1. **Snapshots LVM (rapide, rollback)** → Préféré si panne <24h
2. **Backups qcow2 complets (lent, sécurisé)** → Si corruption ancienne ou sinistre total

#### Méthode 1 : Rollback Snapshot LVM (RAPIDE — 5 min/VM)

```bash
# === Vérifier snapshots disponibles ===
sudo lvs | grep snap
# Exemple sortie :
#  vm-etud-01_snap_20260407   vg0  -wi-a----- 5.00g
#  vm-etud-02_snap_20260407   vg0  -wi-a----- 5.00g

# === Arrêter VM corrompue ===
sudo virsh shutdown vm-etud-01
# Attendre 30 sec
sudo virsh destroy vm-etud-01  # Force si shutdown échoue

# === Restauration snapshot LVM ===
sudo lvconvert --merge /dev/vg0/vm-etud-01_snap_20260407
# ⚠️ Le snapshot sera supprimé après merge
# Durée : 2-5 min selon taille modifs

# === Redémarrage VM ===
sudo virsh start vm-etud-01
sudo virsh console vm-etud-01  # Vérifier boot OK
```

**Avantage :** Restauration quasi-instantanée, VM redémarre avec état J-1.  
**Limite :** Snapshots sur même disque physique → inutile si disque HS.

#### Méthode 2 : Restauration Backup qcow2 Complet (LENT — 1h/VM)

```bash
# === Localiser backup VM ===
ls -lh /mnt/backup/vms/vm-etud-01*
# Fichiers :
#  - vm-etud-01.qcow2 (35GB) — Disque VM
#  - vm-etud-01.xml (2KB) — Définition libvirt

# === Arrêter et désinscrire VM corrompue ===
sudo virsh destroy vm-etud-01
sudo virsh undefine vm-etud-01 --remove-all-storage
# ⚠️ --remove-all-storage SUPPRIME le qcow2 corrompu

# === Copier backup vers stockage VMs ===
sudo cp /mnt/backup/vms/vm-etud-01.qcow2 /var/lib/libvirt/images/
# Durée : 10-30 min selon I/O disque (35GB)

# === Réimporter définition VM ===
sudo virsh define /mnt/backup/vms/vm-etud-01.xml

# === Démarrer VM restaurée ===
sudo virsh start vm-etud-01
sudo virsh list --all | grep vm-etud-01
# Doit afficher "running"
```

#### Restauration Massive (15 VMs en Parallèle)

```bash
#!/bin/bash
# Script restauration toutes VMs — /usr/local/bin/restore-all-vms.sh

for i in $(seq 1 15); do
  VM="vm-etud-$(printf "%02d" $i)"
  
  # Parallélisation (5 VMs max en simultané)
  (
    echo "[$(date +%H:%M:%S)] Restauration $VM..."
    virsh destroy $VM 2>/dev/null
    virsh undefine $VM --remove-all-storage 2>/dev/null
    cp /mnt/backup/vms/${VM}.qcow2 /var/lib/libvirt/images/
    virsh define /mnt/backup/vms/${VM}.xml
    virsh start $VM
    echo "[$(date +%H:%M:%S)] $VM OK"
  ) &
  
  # Limiter à 5 processus parallèles
  if (( $i % 5 == 0 )); then
    wait
  fi
done

wait
echo "Toutes les VMs restaurées."
```

**Durée totale :** 3-4h (selon I/O disque et CPU)

#### Validation Restauration

```bash
# Test connectivité SSH VM
for i in $(seq 1 15); do
  VM="vm-etud-$(printf "%02d" $i)"
  virsh domifaddr $VM  # Afficher IP VM
  # Tester SSH : ssh etudiant@192.168.10.XX
done

# Vérifier état libvirt
sudo virsh list --all
# Toutes VMs doivent être "running"
```

**Checklist complète :** Voir `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md`

---

### 3.3 Restauration FreeRADIUS

**RPO :** 24h | **RTO :** 2h  
**Criticité :** CRITIQUE (Wi-Fi 802.1X)

```bash
# === ÉTAPE 1 : Arrêt service ===
sudo systemctl stop freeradius

# === ÉTAPE 2 : Restauration configs ===
sudo rsync -av --delete /mnt/backup/radius/ /etc/freeradius/3.0/

# === ÉTAPE 3 : Vérification config ===
sudo freeradius -X  # Mode debug
# Chercher "Ready to process requests" → Config OK
# Ctrl+C pour arrêter debug

# === ÉTAPE 4 : Redémarrage service ===
sudo systemctl start freeradius
sudo systemctl status freeradius

# === ÉTAPE 5 : Test auth RADIUS ===
radtest etudiant1 password123 localhost 0 testing123
# Réponse attendue : "Access-Accept"
```

**Durée :** 15 minutes

---

### 3.4 Restauration DNS Bind9

**RPO :** 7j | **RTO :** 1h

```bash
# === Restauration configs DNS ===
sudo systemctl stop named
sudo rsync -av --delete /mnt/backup/dns/ /etc/bind/
sudo chown -R bind:bind /etc/bind
sudo systemctl start named

# === Test résolution DNS ===
dig @localhost iris-nice.local
# Doit retourner IP serveur DNS
nslookup serveur.iris-nice.local localhost
```

**Durée :** 10 minutes

---

### 3.5 Restauration DHCP ISC

**RPO :** 7j | **RTO :** 1h

```bash
# === Restauration config DHCP ===
sudo systemctl stop isc-dhcp-server
sudo rsync -av /mnt/backup/dhcp/ /etc/dhcp/
sudo systemctl start isc-dhcp-server

# === Test allocation DHCP ===
sudo tail -f /var/log/syslog | grep DHCPACK
# Connecter nouveau poste → Doit afficher attribution IP
```

**Durée :** 10 minutes

---

### 3.6 Restauration Partages Samba

**RPO :** 24h | **RTO :** 8h

```bash
# === Restauration données Samba ===
sudo systemctl stop smbd nmbd
sudo rsync -av --delete /mnt/backup/samba/ /srv/samba/partages/
sudo chown -R root:users /srv/samba/partages/
sudo chmod -R 770 /srv/samba/partages/

# === Restauration config Samba ===
sudo rsync -av /mnt/backup/samba-config/ /etc/samba/
sudo systemctl start smbd nmbd

# === Test accès partages ===
smbclient -L localhost -U etudiant1
# Doit lister partages "Cours", "TP", "Projets"
```

**Durée :** 2 heures (selon volume données)

---

### 3.7 Restauration Supervision Zabbix

**RPO :** 7j | **RTO :** 24h

```bash
# === Restauration DB Zabbix ===
sudo systemctl stop zabbix-server
mysql -u root -p -e "DROP DATABASE zabbix; CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;"
mysql -u root -p zabbix < /mnt/backup/zabbix/zabbix_db.sql

# === Restauration configs ===
sudo rsync -av /mnt/backup/zabbix-config/ /etc/zabbix/
sudo systemctl start zabbix-server zabbix-agent

# === Test interface web ===
curl http://localhost/zabbix
```

**Durée :** 4 heures

---

## 4. Scénario 1 : Corruption Base LDAP

### Contexte

**Date :** Mercredi 10h15  
**Incident :** Commande `ldapmodify` avec fichier LDIF corrompu → Base OpenLDAP illisible  
**Impact :** Authentification Wi-Fi impossible (FreeRADIUS bloqué), Samba inaccessible

### Chronologie

| Heure | Action | Responsable |
|-------|--------|-------------|
| 10h15 | Erreur LDAP détectée (logs syslog) | Yan |
| 10h20 | Tentative restart slapd → Échec | Yan |
| 10h25 | **Activation PRA** — Restauration LDAP | Yan |
| 10h30 | Arrêt slapd, suppression base corrompue | Yan |
| 10h35 | Import backup LDIF 06h00 (RPO 4h15) | Yan |
| 10h50 | Redémarrage slapd + tests ldapsearch | Yan |
| 10h55 | Test auth FreeRADIUS → OK | Yan |
| 11h00 | **Service rétabli** — Communication équipe | Yan |

### Perte de Données

- **Comptes créés entre 06h00 et 10h15** → Perdus (4h15 < RPO 4h)
- 2 nouveaux étudiants inscrits 09h00 → **Re-création manuelle**

### Décision Post-Incident

RPO 4h justifié → Incident traité en 45 min (RTO 2h respecté).  
**Recommandation :** Ajouter backup incrémental midi (RPO 6h → 3h) si inscriptions fréquentes.

---

## 5. Scénario 2 : Panne Disque Dur

### Contexte

**Date :** Vendredi 17h30  
**Incident :** Disque RAID 1 — Disque 1 défaillant (SMART errors), Disque 2 miroir OK  
**Impact :** Serveur opérationnel temporairement (RAID dégradé)

### Procédure

```bash
# === Vérification état RAID ===
cat /proc/mdstat
# md0 : active raid1 sdb1[1] (degraded)  ← 1 disque seulement

# === Commande disque neuf (délai 24-48h) ===
# Modèle identique : WD Red 4TB (ZA4000NM0000)

# === Remplacement disque physique ===
# 1. Arrêt serveur propre
sudo shutdown -h now
# 2. Remplacement physique disque défaillant
# 3. Redémarrage serveur

# === Reconstruction RAID ===
sudo mdadm --manage /dev/md0 --add /dev/sda1
# Durée reconstruction : 4-8h pour 4TB
cat /proc/mdstat  # Suivre progression [=====>...] 45%
```

**RTO :** 8h (délai livraison disque + reconstruction)  
**Pas de perte données** (RAID miroir)

---

## 6. Scénario 3 : Suppression Accidentelle VM Étudiant

### Contexte

**Date :** Mardi 14h00  
**Incident :** Yan supprime `vm-etud-03` par erreur (commande `virsh undefine --remove-all-storage`)  
**Impact :** 1 étudiant bloqué pour TP réseau

### Procédure

```bash
# === Restauration snapshot LVM (si <24h) ===
sudo lvconvert --merge /dev/vg0/vm-etud-03_snap_20260407
sudo virsh define /mnt/backup/vms/vm-etud-03.xml
sudo virsh start vm-etud-03

# === Test connectivité ===
virsh domifaddr vm-etud-03
ssh etudiant3@192.168.10.13
```

**Durée restauration :** 10 minutes  
**Perte données :** Travail après snapshot J-1 (acceptable pour TP)

---

## 7. Scénario 4 : Ransomware

### Contexte

**Date :** Jeudi 03h00 (nuit)  
**Incident :** Ransomware chiffre `/srv/samba/partages/` + `/var/lib/libvirt/images/`  
**Vecteur :** Email phishing prof → Exécution malware sur poste Windows connecté Samba

### Procédure

#### Phase 1 : Isolation (15 min)

```bash
# === Déconnexion réseau serveur ===
sudo ip link set eth0 down
# OU débrancher câble réseau physique

# === Arrêt services exposés ===
sudo systemctl stop smbd nmbd freeradius apache2 zabbix-server

# === Analyse forensique ===
sudo find / -name "*.encrypted" -o -name "README_RANSOM.txt" | tee /root/ransom-files.txt
ls -lah /srv/samba/partages/  # Vérifier chiffrement
```

#### Phase 2 : Restauration (24h)

```bash
# === Restauration partages Samba ===
sudo rsync -av --delete /mnt/backup/samba/ /srv/samba/partages/
# Si backup externe cloud → Télécharger depuis Backblaze/AWS S3

# === Restauration VMs (si chiffrées) ===
# Suivre procédure 3.2 — Restauration 15 VMs qcow2

# === Réinstallation OS si serveur compromis ===
# Démarrer sur clé USB Ubuntu Server → Réinstall propre
# Restaurer tous services (OpenLDAP, RADIUS, VMs...)
```

#### Phase 3 : Sécurisation

```bash
# === Mise à jour système ===
sudo apt update && sudo apt full-upgrade -y

# === Scan antivirus ===
sudo apt install clamav
sudo freshclam  # Mise à jour signatures
sudo clamscan -r /srv/samba/partages/ --infected --remove

# === Audit logs ===
sudo grep -i "failed password" /var/log/auth.log
# Identifier point entrée ransomware
```

**Durée totale :** 24h (RTO respecté)  
**Perte données :** Dernières 24h si backup quotidien

### Prévention

- **Snapshots immutables** : Backup externe cloud read-only (Backblaze B2)
- **Segmentation réseau** : VLANs (voir RP-01) limitent propagation
- **Formation utilisateurs** : Sensibilisation phishing
- **ClamAV sur Samba** : Scan temps réel partages

---

## 8. Scénario 5 : Sinistre Total (Serveur Détruit)

### Contexte

**Date :** Dimanche 22h00  
**Incident :** Incendie local serveur → Serveur physique détruit  
**Impact :** Perte totale infrastructure sur site

### Hypothèse Clé

**Backup externalisé obligatoire** → Cloud Backblaze B2 ou AWS S3 Glacier  
Sinon : Pas de restauration possible.

### Procédure

#### Phase 1 : Provisionnement Serveur Temporaire (4h)

**Option A : VM Cloud (Recommandé urgence)**

```bash
# === Créer VM AWS EC2 ===
# Instance : t3.large (2vCPU, 8GB RAM, 500GB SSD)
# OS : Debian 13 ou Ubuntu Server 22.04 LTS
# Coût : ~80€/semaine

# === Installation services ===
sudo apt update && sudo apt install -y slapd ldap-utils freeradius \
  isc-dhcp-server bind9 samba qemu-system-x86 libvirt-daemon-system libvirt-clients
```

**Option B : Serveur Physique Occasion (Délai 48h)**

- HP ProLiant DL380 G9 reconditionné : 800€
- Installation Ubuntu Server 22.04 LTS

#### Phase 2 : Restauration Services (48h)

```bash
# === Téléchargement backups cloud ===
aws s3 sync s3://iris-nice-backups/latest/ /mnt/restore/
# OU
b2 sync b2://iris-nice-backups/latest/ /mnt/restore/

# === Restauration ordre de dépendance ===
# 1. DNS Bind9 (1h)
sudo rsync -av /mnt/restore/dns/ /etc/bind/
sudo systemctl restart named

# 2. DHCP (1h)
sudo rsync -av /mnt/restore/dhcp/ /etc/dhcp/
sudo systemctl restart isc-dhcp-server

# 3. OpenLDAP (2h)
sudo slapadd -F /etc/ldap/slapd.d -n 1 -l /mnt/restore/ldap/backup.ldif
sudo systemctl restart slapd

# 4. FreeRADIUS (30min)
sudo rsync -av /mnt/restore/radius/ /etc/freeradius/3.0/
sudo systemctl restart freeradius

# 5. VMs KVM (24h)
for vm in /mnt/restore/vms/*.qcow2; do
  cp $vm /var/lib/libvirt/images/
done
# Restaurer définitions XML + démarrer VMs

# 6. Samba (4h)
sudo rsync -av /mnt/restore/samba/ /srv/samba/partages/
sudo systemctl restart smbd nmbd
```

#### Phase 3 : Validation et Bascule (4h)

```bash
# === Tests connectivité ===
ldapsearch -x -LLL -b "dc=iris-nice,dc=local"
radtest etudiant1 password localhost 0 testing123
dig @localhost iris-nice.local
virsh list --all

# === Bascule DNS public ===
# Modifier IP publique dns.iris-nice.fr → IP VM cloud/nouveau serveur
```

**Durée totale :** 72h (RTO limite)  
**Coût urgence :** 500€ (VM cloud 1 mois + transfert données)

---

## 9. Annexes

### Annexe A : Commandes Backup Automatisées

**Script backup global :** `/usr/local/bin/backup-all.sh`

```bash
#!/bin/bash
# Backup quotidien toutes infrastructures

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_ROOT=/mnt/backup

# 1. OpenLDAP (4h)
slapcat -n 1 -l $BACKUP_ROOT/ldap/backup_${DATE}.ldif

# 2. VMs (snapshots LVM quotidiens)
for vm in $(virsh list --name --all); do
  lvcreate -L5G -s -n ${vm}_snap_$(date +%Y%m%d) /dev/vg0/${vm}
done

# 3. Configs services
rsync -av /etc/freeradius/3.0/ $BACKUP_ROOT/radius/
rsync -av /etc/bind/ $BACKUP_ROOT/dns/
rsync -av /etc/dhcp/ $BACKUP_ROOT/dhcp/
rsync -av /etc/samba/ $BACKUP_ROOT/samba-config/

# 4. Partages Samba
rsync -av /srv/samba/partages/ $BACKUP_ROOT/samba/

# 5. Envoi cloud (optionnel)
# b2 sync /mnt/backup/ b2://iris-nice-backups/

# 6. Notification Zabbix (RP-03)
if [ $? -eq 0 ]; then
  echo "Backup OK $(date)" | logger -t backup
else
  echo "Backup FAILED $(date)" | logger -p user.err -t backup
fi
```

**Cron quotidien 23h00 :**

```cron
0 23 * * * /usr/local/bin/backup-all.sh >> /var/log/backup.log 2>&1
```

### Annexe B : Checklist Pré-Restauration

Avant toute restauration, vérifier :

- [ ] Backup valide disponible (vérifier intégrité fichier, date récente)
- [ ] Espace disque suffisant (restauration VMs = 600GB minimum)
- [ ] Services dépendants arrêtés (ex : arrêter FreeRADIUS avant restaurer LDAP)
- [ ] Communication équipe/direction (interruption service annoncée)
- [ ] Documentation procédure imprimée (si serveur down = pas accès wiki)

### Annexe C : Tests Restauration Planifiés

| Fréquence | Test | Durée | Responsable |
|-----------|------|-------|-------------|
| **Mensuel** | Restauration 1 VM test (vm-test-restore) | 1h | Yan |
| **Trimestriel** | Restauration OpenLDAP sur serveur test | 2h | Yan |
| **Annuel** | Test sinistre total (VM cloud) | 1 journée | Yan + ESN |

**PV tests :** Voir `PV_TESTS_RESTAURATION.md`

### Annexe D : Indicateurs Performance PRA

| KPI | Objectif | Mesure |
|-----|----------|--------|
| **Taux respect RTO** | ≥ 95% | Chronomètre restaurations réelles |
| **Succès backups quotidiens** | 100% | Monitoring Zabbix (RP-03) |
| **Durée restauration LDAP** | ≤ 2h | Moyenne tests trimestriels |
| **Disponibilité services critiques** | ≥ 99,5% | Uptime annual |

---

## VALIDATION ET APPROBATION

| Rôle | Nom | Date | Signature |
|------|-----|------|-----------|
| Auteur PRA | Rémi BEARS | 07/04/2026 | _____________ |
| Responsable Technique | Yan | ___/___/2026 | _____________ |
| Direction IRIS Nice | _____________ | ___/___/2026 | _____________ |

---

**Document confidentiel — Diffusion restreinte**  
**Version 2.0 — Ne pas diffuser hors cadre IRIS Nice**

---

## Sources et Références

- **ANSSI** : Guide PRA/PCA 2018
- **ISO 22301:2019** : Business Continuity Management
- **OpenLDAP** : Administrator's Guide — Backup & Restore
- **KVM/libvirt** : Virtualization Deployment Guide (Red Hat)
- **ITIL v4** : Service Continuity Management
- **Gartner** : Disaster Recovery Best Practices (2024)
