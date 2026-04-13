# PROCÉDURE EXÉCUTABLE : Restauration VM KVM
## Plan de Reprise d'Activité — École IRIS Nice

**Version :** 2.0 (Linux)  
**Service :** Machines Virtuelles KVM/libvirt (15 VMs Étudiants SISR)  
**RPO :** 24 heures | **RTO :** 4 heures  
**Criticité :** CRITIQUE (infrastructure pédagogique)

---

## CONTEXTE D'UTILISATION

### Quand Utiliser Cette Procédure ?

| Symptôme | Diagnostic | Action |
|----------|------------|--------|
| VM refuse de démarrer (`virsh start` échoue) | Disque virtuel corrompu | **OUI — Méthode 1 (snapshot) ou 2 (backup)** |
| Étudiant signale "VM cassée après fausse manip" | Config réseau/système écrasée | **OUI — Méthode 1 (rollback J-1)** |
| Suppression accidentelle VM (`virsh undefine`) | Erreur humaine | **OUI — Méthode 2 (restore qcow2)** |
| Disque physique serveur remplacé | Sinistre matériel | **OUI — Méthode 2 (tous qcow2)** |
| Ransomware chiffre VMs | Attaque malware | **OUI — Méthode 2 (backup externe)** |

### Prérequis OBLIGATOIRES

- [ ] Hyperviseur KVM/libvirt installé (`virsh` disponible)
- [ ] **Backups disponibles :**
  - Snapshots LVM dans `/dev/vg0/*_snap_YYYYMMDD` (Méthode 1)
  - OU fichiers qcow2 dans `/mnt/backup/vms/*.qcow2` (Méthode 2)
- [ ] Espace disque : 40-50 GB/VM (restauration complète)
- [ ] Accès root ou sudo

### Durée Estimée

- **Méthode 1 (Snapshot LVM) :** 10-15 min/VM → Rapide ✅
- **Méthode 2 (Backup qcow2) :** 1h/VM → Lent mais sécurisé
- **Restauration massive (15 VMs) :** 3-4h (parallélisation)

---

## CHOIX MÉTHODE RESTAURATION

### Arbre de Décision

```
┌─────────────────────────────────────┐
│ VM corrompue / supprimée ?          │
└─────────────┬───────────────────────┘
              │
              ├──→ [Panne < 24h + Snapshot LVM existe ?]
              │              │
              │              ├─ OUI → **MÉTHODE 1 : Rollback Snapshot LVM** (Rapide)
              │              └─ NON ↓
              │
              └──→ [Backup qcow2 disponible ?]
                             │
                             ├─ OUI → **MÉTHODE 2 : Restore qcow2 Complet** (Sécurisé)
                             └─ NON → ❌ PAS DE RESTAURATION POSSIBLE
```

### Comparaison Méthodes

| Critère | Méthode 1 (Snapshot LVM) | Méthode 2 (Backup qcow2) |
|---------|-------------------------|--------------------------|
| **Vitesse** | ⚡ Rapide (10 min) | 🐌 Lent (1h) |
| **RPO** | Dernière snapshot (24h max) | Dernier backup (quotidien/hebdo) |
| **Espace requis** | Faible (delta) | Élevé (40GB entier) |
| **Protection sinistre** | ❌ NON (même disque) | ✅ OUI (backup externe) |
| **Cas d'usage** | Erreur récente, fausse manip | Sinistre matériel, ransomware |

---

## MÉTHODE 1 : ROLLBACK SNAPSHOT LVM (RAPIDE)

### Prérequis Spécifiques

- Snapshot LVM créé quotidiennement (cron `lvcreate -s`)
- VM utilise LVM (vérifier : `sudo lvs | grep vm-etud`)

### Phase 1 : Identification Snapshot (5 min)

#### Étape 1.1 : Lister Snapshots Disponibles

```bash
# === Afficher tous snapshots LVM ===
sudo lvs | grep snap

# Exemple sortie :
#   vm-etud-01_snap_20260407   vg0  swi-a-s---   5.00g
#   vm-etud-01_snap_20260406   vg0  swi-a-s---   5.00g
#   vm-etud-02_snap_20260407   vg0  swi-a-s---   5.00g
```

**Légende colonnes :**
- **Attributs** `swi-a-s` : Snapshot writeable, allocated, active
- **Taille** : Espace consommé par delta (changements depuis snapshot)

#### Étape 1.2 : Choisir Snapshot à Restaurer

```bash
# === Identifier VM concernée ===
VM_NAME="vm-etud-03"

# === Choisir snapshot (dernier = J-1) ===
SNAPSHOT=$(sudo lvs --noheadings -o lv_name | grep ${VM_NAME}_snap | sort | tail -1 | xargs)
echo "Snapshot sélectionné : $SNAPSHOT"

# Exemple : vm-etud-03_snap_20260407
```

**Point de Décision :**
- Si snapshot J-1 (24h) → Perte travail 1 journée acceptable ?
- Si OUI → Continuer
- Si NON → Tenter récupération données avant rollback (hors périmètre)

### Phase 2 : Arrêt VM (2 min)

```bash
# === Arrêt propre VM ===
sudo virsh shutdown $VM_NAME

# === Attendre arrêt (30 sec max) ===
sleep 30

# === Vérifier état VM ===
sudo virsh list --all | grep $VM_NAME

# Doit afficher : "shut off"
```

**Si VM refuse s'arrêter :**

```bash
# === Forcer arrêt immédiat ===
sudo virsh destroy $VM_NAME

# ⚠️ Équivalent "débrancher prise" → Peut corrompre données VM (acceptable car restauration)
```

### Phase 3 : Restauration Snapshot (5 min)

```bash
# === Merger snapshot vers LV origine ===
sudo lvconvert --merge /dev/vg0/$SNAPSHOT

# Sortie attendue :
#   Merging of volume vg0/vm-etud-03_snap_20260407 started.
#   vg0/vm-etud-03: Merged 95.00%
#   Merge completed successfully.

# Durée : 2-5 min selon taille delta (changements depuis snapshot)
```

**⚠️ COMPORTEMENT IMPORTANT :**
- Le snapshot **est automatiquement supprimé** après merge
- Le LV `/dev/vg0/vm-etud-03` revient à l'état du snapshot
- **Irréversible** → Travail post-snapshot perdu

#### Vérification Merge

```bash
# === Confirmer snapshot disparu ===
sudo lvs | grep $SNAPSHOT
# Doit être vide (snapshot supprimé)

# === Vérifier LV actif ===
sudo lvs | grep $VM_NAME | grep -v snap
# Doit afficher LV original actif
```

### Phase 4 : Redémarrage VM (2 min)

```bash
# === Démarrer VM restaurée ===
sudo virsh start $VM_NAME

# === Vérifier démarrage ===
sudo virsh list --all | grep $VM_NAME
# Doit afficher : "running"

# === Attendre boot complet (30 sec) ===
sleep 30
```

### Phase 5 : Validation (5 min)

#### Test 1 : Connexion Console

```bash
# === Accéder console VM ===
sudo virsh console $VM_NAME

# Tester login → Si login prompt affiché = VM boot OK
# Ctrl+] pour quitter console
```

#### Test 2 : Réseau VM

```bash
# === Récupérer IP VM ===
sudo virsh domifaddr $VM_NAME

# Exemple sortie :
#  vnet0      52:54:00:xx:xx:xx    ipv4         192.168.10.13/24

# === Test ping ===
ping -c 3 192.168.10.13
```

#### Test 3 : Connectivité SSH

```bash
# === SSH vers VM (si configuré) ===
ssh etudiant@192.168.10.13

# Vérifier :
# - Hostname correct
# - Services actifs (ex : apache2, nginx selon config VM)
# - Données pré-snapshot présentes
```

**✅ Si tous tests OK → Restauration réussie**

### Phase 6 : Recréer Snapshot Quotidien

```bash
# === Créer nouveau snapshot post-restauration ===
DATE=$(date +%Y%m%d)
sudo lvcreate -L 5G -s -n ${VM_NAME}_snap_${DATE} /dev/vg0/$VM_NAME

# Vérification :
sudo lvs | grep ${VM_NAME}_snap_${DATE}
```

**Pourquoi ?** Snapshot consommé par merge → Recréer pour protection future.

---

## MÉTHODE 2 : RESTORE BACKUP QCOW2 COMPLET (SÉCURISÉ)

### Prérequis Spécifiques

- Backups qcow2 + XML dans `/mnt/backup/vms/`
- Espace disque `/var/lib/libvirt/images/` suffisant (40-50 GB/VM)

### Phase 1 : Vérification Backup (10 min)

#### Étape 1.1 : Localiser Backups

```bash
# === Lister backups VM ===
VM_NAME="vm-etud-05"
ls -lh /mnt/backup/vms/${VM_NAME}*

# Exemple sortie :
# -rw-r--r-- 1 root root  38G Apr  6 23:00 vm-etud-05.qcow2
# -rw-r--r-- 1 root root 2.1K Apr  6 23:00 vm-etud-05.xml
```

**Fichiers requis :**
1. **`.qcow2`** : Disque virtuel complet (35-40 GB)
2. **`.xml`** : Définition libvirt (CPU, RAM, réseau, disques)

#### Étape 1.2 : Vérifier Intégrité Backup

```bash
# === Checksum qcow2 ===
md5sum /mnt/backup/vms/${VM_NAME}.qcow2
# Noter hash (comparer si backup cloud téléchargé)

# === Vérifier format qcow2 valide ===
sudo qemu-img info /mnt/backup/vms/${VM_NAME}.qcow2

# Sortie attendue :
# image: vm-etud-05.qcow2
# file format: qcow2
# virtual size: 40 GiB (42949672960 bytes)
# disk size: 38 GiB
```

**❌ Si erreur "Invalid qcow2 header" → Backup corrompu → Prendre backup J-1/semaine-1**

### Phase 2 : Suppression VM Corrompue (5 min)

```bash
# === Arrêt VM (si active) ===
sudo virsh destroy $VM_NAME 2>/dev/null

# === Désinscrire VM libvirt ===
sudo virsh undefine $VM_NAME --remove-all-storage

# ⚠️ --remove-all-storage SUPPRIME le qcow2 actuel (corrompu)
# S'assurer backup valide AVANT
```

**Vérification :**

```bash
# === Confirmer VM disparue ===
sudo virsh list --all | grep $VM_NAME
# Doit être vide

# === Confirmer qcow2 supprimé ===
ls /var/lib/libvirt/images/${VM_NAME}.qcow2
# Doit afficher "No such file"
```

### Phase 3 : Copie Backup (30 min)

```bash
# === Copier qcow2 backup vers stockage VMs ===
sudo rsync -avh --progress /mnt/backup/vms/${VM_NAME}.qcow2 /var/lib/libvirt/images/

# OU (plus simple mais sans barre progression)
sudo cp /mnt/backup/vms/${VM_NAME}.qcow2 /var/lib/libvirt/images/

# Durée estimée : 10-30 min selon :
# - I/O disque (SSD vs HDD)
# - Taille qcow2 (35-40 GB)
# - Réseau si backup NAS distant
```

**Optimisation Copie Rapide :**

```bash
# === Utiliser ionice pour prioriser I/O ===
sudo ionice -c2 -n0 cp /mnt/backup/vms/${VM_NAME}.qcow2 /var/lib/libvirt/images/
```

### Phase 4 : Réimport VM (5 min)

```bash
# === Importer définition XML ===
sudo virsh define /mnt/backup/vms/${VM_NAME}.xml

# Sortie attendue :
# Domain 'vm-etud-05' defined from /mnt/backup/vms/vm-etud-05.xml

# === Vérifier VM enregistrée ===
sudo virsh list --all | grep $VM_NAME
# Doit afficher : "vm-etud-05  shut off"
```

**⚠️ Si erreur "Failed to define domain" :**

```bash
# === Vérifier chemin disque dans XML ===
grep "source file" /mnt/backup/vms/${VM_NAME}.xml

# Exemple :
# <source file='/var/lib/libvirt/images/vm-etud-05.qcow2'/>

# Si chemin incorrect → Éditer XML :
sudo nano /mnt/backup/vms/${VM_NAME}.xml
# Corriger <source file='...'/>
```

### Phase 5 : Permissions et Démarrage (5 min)

```bash
# === Corriger propriété qcow2 ===
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/${VM_NAME}.qcow2
sudo chmod 600 /var/lib/libvirt/images/${VM_NAME}.qcow2

# === Démarrer VM ===
sudo virsh start $VM_NAME

# === Vérifier état ===
sudo virsh list --all | grep $VM_NAME
# Doit afficher : "running"
```

### Phase 6 : Validation (10 min)

**Idem Méthode 1 Phase 5** (console, réseau, SSH)

---

## RESTAURATION MASSIVE : 15 VMs EN PARALLÈLE

### Contexte

Sinistre total (disque HS, ransomware) → Restaurer toutes VMs simultanément.

### Script Automatisé

```bash
#!/bin/bash
# /usr/local/bin/restore-all-vms.sh
# Restauration parallèle 15 VMs depuis backups qcow2

BACKUP_DIR="/mnt/backup/vms"
VM_DIR="/var/lib/libvirt/images"
MAX_PARALLEL=5  # Limiter I/O disque

echo "[$(date +%H:%M:%S)] Début restauration 15 VMs..."

for i in $(seq 1 15); do
  VM_NAME="vm-etud-$(printf "%02d" $i)"
  
  # Fonction restauration (background)
  (
    echo "[$VM_NAME] Début restauration..."
    
    # Arrêt VM si active
    virsh destroy $VM_NAME 2>/dev/null
    virsh undefine $VM_NAME --remove-all-storage 2>/dev/null
    
    # Copie qcow2
    echo "[$VM_NAME] Copie disque (40GB)..."
    cp ${BACKUP_DIR}/${VM_NAME}.qcow2 ${VM_DIR}/
    
    # Permissions
    chown libvirt-qemu:kvm ${VM_DIR}/${VM_NAME}.qcow2
    chmod 600 ${VM_DIR}/${VM_NAME}.qcow2
    
    # Import XML
    virsh define ${BACKUP_DIR}/${VM_NAME}.xml
    
    # Démarrage
    virsh start $VM_NAME
    
    echo "[$VM_NAME] ✅ Restauration OK — $(date +%H:%M:%S)"
    
  ) &  # Lancer en background
  
  # Limiter parallélisme (éviter saturer I/O)
  if (( $i % $MAX_PARALLEL == 0 )); then
    echo "[MAIN] Attente fin batch $i..."
    wait  # Attendre 5 VMs finissent avant lancer 5 suivantes
  fi
done

# Attendre dernières VMs
wait

echo "[$(date +%H:%M:%S)] ✅ Toutes VMs restaurées."

# Validation globale
virsh list --all
```

### Exécution

```bash
# === Lancer script ===
sudo bash /usr/local/bin/restore-all-vms.sh | tee /var/log/restore-vms-$(date +%Y%m%d).log

# Durée estimée : 3-4h (5 VMs × 1h en 3 vagues)
```

### Validation Massive

```bash
# === Vérifier toutes VMs actives ===
sudo virsh list --all | grep "vm-etud"
# Doit afficher 15 VMs "running"

# === Test ping toutes VMs ===
for i in $(seq 1 15); do
  IP="192.168.10.$((10+i))"  # Adapter selon plan adressage RP-01
  ping -c 1 -W 2 $IP && echo "VM-$i OK" || echo "VM-$i ❌ FAIL"
done
```

---

## TROUBLESHOOTING

### Problème 1 : VM Démarre Mais Freeze au Boot

**Cause :** Disque qcow2 partiellement corrompu

```bash
# === Vérifier intégrité qcow2 ===
sudo qemu-img check -r all /var/lib/libvirt/images/$VM_NAME.qcow2

# Si erreurs détectées → Repair :
sudo qemu-img check -r all /var/lib/libvirt/images/$VM_NAME.qcow2

# Si irréparable → Prendre backup J-1/semaine-1
```

### Problème 2 : "No space left on device" Lors Copie

**Cause :** Espace disque insuffisant

```bash
# === Vérifier espace disponible ===
df -h /var/lib/libvirt/images/

# Libérer espace :
# - Supprimer snapshots LVM anciens : sudo lvremove /dev/vg0/*_snap_OLD
# - Nettoyer VMs test : sudo virsh undefine vm-test --remove-all-storage
# - Étendre LVM : sudo lvextend -L +100G /dev/vg0/lv-vms && sudo resize2fs /dev/vg0/lv-vms
```

### Problème 3 : Erreur "cannot access backing file"

**Cause :** qcow2 utilise backing file (snapshot différentiel)

```bash
# === Vérifier backing file ===
sudo qemu-img info /var/lib/libvirt/images/$VM_NAME.qcow2 | grep backing

# Si backing file manquant → Convertir en qcow2 standalone :
sudo qemu-img convert -O qcow2 \
  /mnt/backup/vms/$VM_NAME.qcow2 \
  /var/lib/libvirt/images/$VM_NAME-standalone.qcow2

# Éditer XML pour pointer nouveau fichier
```

### Problème 4 : VM Démarre Mais Pas de Réseau

**Cause :** Interface réseau déconnectée

```bash
# === Vérifier interface VM ===
sudo virsh domiflist $VM_NAME

# Si interface manquante → Attacher réseau :
sudo virsh attach-interface $VM_NAME bridge virbr0 --model virtio --config

# Redémarrer VM
sudo virsh reboot $VM_NAME
```

---

## ANNEXE : COMMANDES RAPIDES

### Restauration Express Snapshot LVM

```bash
VM=vm-etud-XX
virsh shutdown $VM && sleep 30 || virsh destroy $VM
lvconvert --merge /dev/vg0/${VM}_snap_$(date +%Y%m%d -d yesterday)
virsh start $VM
```

### Restauration Express qcow2

```bash
VM=vm-etud-XX
virsh destroy $VM; virsh undefine $VM --remove-all-storage
cp /mnt/backup/vms/${VM}.qcow2 /var/lib/libvirt/images/
chown libvirt-qemu:kvm /var/lib/libvirt/images/${VM}.qcow2
virsh define /mnt/backup/vms/${VM}.xml
virsh start $VM
```

---

## VALIDATION PROCÉDURE

| Critère | Statut |
|---------|--------|
| Procédure Méthode 1 testée | ✅ OUI / ❌ NON |
| Procédure Méthode 2 testée | ✅ OUI / ❌ NON |
| Script restauration massive validé | ✅ OUI / ❌ NON |
| Yan formé commandes virsh/lvm | ✅ OUI / ❌ NON |
| RTO 4h respecté (tests chronométrés) | ✅ OUI / ❌ NON |

**Date dernier test :** ___/___/______  
**Prochaine révision :** Mensuelle (1 VM test)

---

**Document opérationnel — Imprimer et conserver près du serveur**
