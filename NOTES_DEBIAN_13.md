# Notes Spécifiques Debian 13 — Documentation PRA

**Version :** 1.0  
**Date :** 7 avril 2026  
**Auteur :** Rémi BEARS — BTS SIO SISR

---

## CONTEXTE

Tous les documents PRA (RP-02) ont été rédigés pour **infrastructure Linux générique** compatible :
- ✅ **Debian 13 "Trixie"** (version testing, la plus récente)
- ✅ **Ubuntu Server 22.04 LTS** (version stable LTS)

**Les procédures sont 100% compatibles Debian 13.**

Ce document liste les **spécificités Debian** par rapport à Ubuntu.

---

## DIFFÉRENCES DEBIAN 13 vs UBUNTU 22.04

### 1. Installation OS

| Aspect | Debian 13 | Ubuntu 22.04 LTS |
|--------|-----------|------------------|
| **ISO** | Netinst (~700 MB) télécharge paquets pendant install | Live Server (~3.5 GB) tout inclus |
| **Durée install** | 20-30 min (dépend débit internet) | 15-20 min (local) |
| **Interface install** | Texte/Graphique classique (ncurses) | Interface moderne TUI |
| **User sudo** | ❌ Pas dans groupe `sudo` par défaut | ✅ Dans groupe `sudo` automatiquement |
| **Paquet SSH** | `openssh-server` (choix install) | `openssh-server` (choix install) |

**Action post-install Debian :**
```bash
# Connecter en root
su -

# Installer sudo + ajouter user
apt install sudo
usermod -aG sudo remi

# Tester
su - remi
sudo apt update
```

---

### 2. Gestion Paquets

| Commande | Debian 13 | Ubuntu 22.04 | Notes |
|----------|-----------|--------------|-------|
| **Mettre à jour liste** | `apt update` | `apt update` | Identique |
| **Installer paquet** | `apt install` | `apt install` | Identique |
| **Dépôts** | `/etc/apt/sources.list` (`deb.debian.org`) | `/etc/apt/sources.list` (`archive.ubuntu.com`) | Miroirs différents |

**Pas de différence pratique** — Commandes `apt` identiques.

---

### 3. Services (systemd)

| Service | Debian 13 | Ubuntu 22.04 | Notes |
|---------|-----------|--------------|-------|
| **OpenLDAP** | `slapd` | `slapd` | ✅ Identique |
| **SSH** | `ssh` | `ssh` | ✅ Identique |
| **KVM** | `libvirtd` | `libvirtd` | ✅ Identique |

**Commandes systemd identiques :**
```bash
sudo systemctl status slapd
sudo systemctl restart ssh
sudo systemctl enable libvirtd
```

---

### 4. Paquets OpenLDAP

| Paquet | Debian 13 | Ubuntu 22.04 | Notes |
|--------|-----------|--------------|-------|
| **Serveur LDAP** | `slapd` | `slapd` | ✅ Identique |
| **Outils client** | `ldap-utils` | `ldap-utils` | ✅ Identique |
| **Version OpenLDAP** | 2.6.x (plus récent) | 2.5.x | Debian souvent plus à jour (testing) |

**Installation identique :**
```bash
sudo apt install -y slapd ldap-utils
sudo dpkg-reconfigure slapd
```

**Chemins fichiers identiques :**
- Base : `/var/lib/ldap/`
- Config : `/etc/ldap/slapd.d/`
- Logs : `/var/log/syslog`

---

### 5. Paquets KVM/libvirt

| Paquet | Debian 13 | Ubuntu 22.04 | Notes |
|--------|-----------|--------------|-------|
| **QEMU** | `qemu-system-x86` | `qemu-kvm` | ⚠️ Nom différent mais équivalent |
| **libvirt** | `libvirt-daemon-system` | `libvirt-daemon-system` | ✅ Identique |
| **Clients** | `libvirt-clients` | `libvirt-clients` | ✅ Identique |
| **Utilitaires** | `virtinst` | `virtinst` | ✅ Identique |

**Commande install Debian 13 :**
```bash
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients virtinst
```

**Commande install Ubuntu 22.04 :**
```bash
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients virtinst
```

**⚠️ Seule différence :** Nom paquet QEMU (`qemu-system-x86` vs `qemu-kvm`).  
**Résultat identique** : KVM fonctionnel, commandes `virsh` identiques.

---

### 6. Firewall

| Outil | Debian 13 | Ubuntu 22.04 | Notes |
|-------|-----------|--------------|-------|
| **Par défaut** | `iptables` (pas UFW) | `ufw` (Uncomplicated Firewall) | Debian préfère iptables classique |
| **Installation UFW** | `sudo apt install ufw` | Déjà installé | Optionnel Debian |

**Si besoin UFW sur Debian :**
```bash
sudo apt install ufw
sudo ufw allow 22/tcp  # SSH
sudo ufw allow 389/tcp # LDAP
sudo ufw enable
```

**Pour tests PRA locaux VM VirtualBox : firewall désactivé OK** (réseau NAT isolé).

---

### 7. LVM (Logical Volume Manager)

| Fonctionnalité | Debian 13 | Ubuntu 22.04 | Notes |
|----------------|-----------|--------------|-------|
| **Snapshots LVM** | ✅ Supporté | ✅ Supporté | ✅ Identique |
| **Commandes** | `lvcreate`, `lvs`, `lvconvert` | Idem | ✅ Identique |
| **Installation** | Automatique si choisi durant install | Automatique si choisi durant install | ✅ Identique |

**Pas de différence** — Procédures snapshots LVM identiques.

---

### 8. Versions Logiciels (Avril 2026)

| Logiciel | Debian 13 "Trixie" (testing) | Ubuntu 22.04 LTS (stable) | Implications PRA |
|----------|------------------------------|---------------------------|------------------|
| **OpenLDAP** | 2.6.8 | 2.5.17 | ✅ Compatible, syntaxe LDIF identique |
| **KVM/QEMU** | 9.0.x | 6.2.x | ✅ Compatible, commandes virsh identiques |
| **FreeRADIUS** | 3.2.x | 3.0.x | ✅ Compatible, configs identiques |
| **Bind9** | 9.20.x | 9.18.x | ✅ Compatible |
| **Samba** | 4.20.x | 4.15.x | ✅ Compatible |

**Conclusion :** Debian 13 = versions plus récentes, mais **compatibilité ascendante totale**.  
**Procédures PRA fonctionnent identiquement.**

---

## ADAPTATIONS GUIDE TEST VM

Le fichier `GUIDE_TEST_PRA_VM_VIRTUALBOX.md` a été adapté pour Debian 13 :

### Changements Appliqués

1. **ISO téléchargée :**
   - ❌ ~~Ubuntu Server 22.04 (3.5 GB)~~
   - ✅ **Debian 13 netinst** (~700 MB)
   - URL : https://cdimage.debian.org/cdimage/daily-builds/daily/arch-latest/amd64/iso-cd/

2. **Nom VM VirtualBox :**
   - ❌ ~~PRA-Test-Ubuntu-Server~~
   - ✅ **PRA-Test-Debian-13**

3. **User créé :**
   - ❌ ~~ubuntu~~
   - ✅ **remi** (ou ton prénom)

4. **Configuration sudo :**
   - Ajout étape post-install : `apt install sudo && usermod -aG sudo remi`

5. **Connexion SSH :**
   - ❌ ~~`ssh -p 2222 ubuntu@localhost`~~
   - ✅ `ssh -p 2222 remi@localhost`

6. **Paquet KVM :**
   - ❌ ~~`apt install qemu-kvm`~~
   - ✅ `apt install qemu-system-x86`

---

## PROCÉDURES PRA — COMPATIBILITÉ DEBIAN 13

### Documents Déjà Compatibles (Aucun Changement Requis)

| Document | Compatible Debian 13 ? | Notes |
|----------|------------------------|-------|
| `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md` | ✅ OUI | Commandes `slapcat/slapadd` identiques |
| `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md` | ✅ OUI | Commandes `virsh` identiques |
| `PRA_COMPLET.md` | ✅ OUI | Bash scripts génériques Linux |
| `DEFINITION_RPO_RTO.md` | ✅ OUI | Théorie indépendante OS |
| `INVENTAIRE_ACTIFS_CRITIQUES.md` | ✅ OUI | Services identiques Debian/Ubuntu |
| `NOTE_DE_CADRAGE_PRA.md` | ✅ OUI | Cadre projet générique |
| `PV_TESTS_RESTAURATION.md` | ✅ OUI | Templates génériques |

**→ AUCUNE MODIFICATION NÉCESSAIRE.** Procédures 100% compatibles Debian 13.

---

## COMMANDES DEBIAN 13 SPÉCIFIQUES

### Configuration Initiale Post-Install

```bash
# === Connexion ROOT (console VM) ===
# Login: root
# Password: [mdp défini install]

# === Installer sudo ===
apt update
apt install -y sudo vim curl wget git

# === Ajouter user au groupe sudo ===
usermod -aG sudo remi

# === Vérifier ===
groups remi
# Résultat : remi : remi sudo

# === Se déconnecter root ===
exit

# === Reconnecter en user normal ===
# Login: remi
# Password: [mdp user]

# === Tester sudo ===
sudo apt update
# Succès = sudo configuré ✅
```

### Vérification Debian Version

```bash
# Afficher version Debian
cat /etc/debian_version
# Résultat attendu : trixie/sid (Debian 13 testing)

# Infos OS détaillées
lsb_release -a
# Résultat :
# Distributor ID: Debian
# Description:    Debian GNU/Linux trixie/sid
# Release:        testing
# Codename:       trixie
```

### Dépôts APT Debian 13

```bash
# Vérifier sources.list
cat /etc/apt/sources.list

# Contenu typique Debian 13 :
deb http://deb.debian.org/debian/ trixie main contrib non-free-firmware
deb http://deb.debian.org/debian/ trixie-updates main contrib non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free-firmware
```

---

## FAQ DEBIAN 13 POUR PRA

### Q1 : Debian 13 "Trixie" est stable pour production ?

**R :** Debian 13 est actuellement **testing** (pas encore stable officiel).  
**Pour tests PRA :** ✅ Parfait (derniers paquets, environnement réaliste).  
**Pour production École IRIS Nice :** Recommandé **Debian 12 "Bookworm" (stable)** ou **Ubuntu 22.04 LTS**.

**Conversion procédures Debian 12 :** Aucun changement, procédures identiques.

---

### Q2 : Pourquoi Debian 13 au lieu d'Ubuntu pour tests ?

**Avantages Debian :**
- ✅ Plus léger (netinst 700 MB vs Ubuntu 3.5 GB)
- ✅ Téléchargement rapide (5 min vs 15 min)
- ✅ Versions logiciels plus récentes (testing)
- ✅ Philosophie FOSS pure (pas de Snap Ubuntu)

**Procédures PRA identiques** — Choix sans impact.

---

### Q3 : Scripts backup fonctionnent sur Debian 13 ?

**R :** ✅ **OUI, identiques.**

```bash
# Script backup LDAP (compatible Debian/Ubuntu)
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
slapcat -n 1 -l /mnt/backup/ldap/backup_${DATE}.ldif
find /mnt/backup/ldap/ -name "backup_*.ldif" -mtime +7 -delete
```

**Aucune modification requise.**

---

### Q4 : Commandes restauration LDAP changent ?

**R :** ❌ **NON, strictement identiques.**

```bash
# Debian 13
sudo slapadd -F /etc/ldap/slapd.d -n 1 -l backup.ldif

# Ubuntu 22.04
sudo slapadd -F /etc/ldap/slapd.d -n 1 -l backup.ldif
```

**Même commande, même résultat.**

---

### Q5 : VMs KVM imbriquées fonctionnent sur Debian 13 ?

**R :** ✅ **OUI**, identique Ubuntu.

```bash
# Vérifier virtualisation imbriquée active
egrep -c '(vmx|svm)' /proc/cpuinfo
# Si ≥1 = OK

# Commandes virsh identiques
virsh list --all
virsh start vm-test-01
virsh snapshot-list vm-test-01
```

**Pas de différence.**

---

## CHECKLIST MIGRATION UBUNTU → DEBIAN

Si documentation mentionnait Ubuntu, vérifier adaptations :

- [x] **ISO téléchargée :** Debian 13 netinst au lieu Ubuntu Server
- [x] **Nom VM :** `PRA-Test-Debian-13` au lieu `PRA-Test-Ubuntu-Server`
- [x] **User créé :** `remi` (ou autre) au lieu `ubuntu`
- [x] **Config sudo :** Ajout manuel `usermod -aG sudo remi`
- [x] **Paquet KVM :** `qemu-system-x86` au lieu `qemu-kvm`
- [x] **Connexion SSH :** `remi@localhost` au lieu `ubuntu@localhost`
- [x] **Chemins fichiers :** Identiques (pas de changement)
- [x] **Commandes systemd :** Identiques (pas de changement)
- [x] **Scripts backup :** Identiques (pas de changement)
- [x] **Procédures restauration :** Identiques (pas de changement)

**→ Adaptations appliquées dans `GUIDE_TEST_PRA_VM_VIRTUALBOX.md`**

---

## CONCLUSION

**Tous les documents PRA (RP-02) sont compatibles Debian 13** sans modification.

**Seul document adapté :** `GUIDE_TEST_PRA_VM_VIRTUALBOX.md` (installation VM test).

**Procédures opérationnelles identiques :**
- `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md` ✅
- `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md` ✅
- `PRA_COMPLET.md` ✅

**Tu peux utiliser cette documentation pour Debian 13 sans problème.** 🚀

---

**Prochaine étape :** Suivre `GUIDE_TEST_PRA_VM_VIRTUALBOX.md` (version Debian 13) pour tester procédures.
