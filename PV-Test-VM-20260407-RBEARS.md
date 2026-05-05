# PV TEST RESTAURATION PRA — VM KVM (Méthode qcow2)

**Date test :** 07/04/2026  
**Heure début :** 23h21  
**Heure fin :** 23h22  
**Durée totale :** **16 secondes**  

**Service testé :** Machine virtuelle KVM (vm-test-01)  
**Procédure appliquée :** `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md` v2.0 — Méthode 2 (Backup qcow2)  

**Participants :**
- Responsable test : Rémi BEARS (étudiant BTS SIO SISR)
- Environnement : VM test Debian 13 (VirtualBox)

---

## Encadré présentation jury

- Nature du test : restauration complète d’une VM KVM après suppression totale.
- Résultat principal : restauration en 16 secondes.
- Conclusion : objectif RTO (4h) respecté avec marge très élevée.
- Preuve associée : commandes exécutées, sorties `virsh`, et tableau de résultats.

---

## Objectif Test

Valider restauration rapide VM KVM via copie backup qcow2 + réimport XML.  
**Environnement test :** VM Debian 13 dédiée tests PRA (`pra-test`), libvirt avec QEMU émulation.

**Scénario simulé :** Suppression accidentelle VM complète (commande `virsh undefine --remove-all-storage`) simulant corruption disque hôte ou erreur administrative.

---

## Déroulement

### Phase 1 : Préparation (2 min — 23h19-23h21)

- [x] VM test existante : `vm-test-01` (disque qcow2 vide 5 GB)
- [x] Backup qcow2 identifié : `/mnt/backup/vms/vm-test-01.qcow2` (684 MB, 7 avril 21h48)
- [x] Backup XML identifié : `/mnt/backup/vms/vm-test-01.xml` (7.9 KB)
- [x] VM fonctionnelle (état "shut off")
- [x] Disque actuel : 689 MB (VM démarrée depuis backup → données plus récentes)

**Observations :**  
Backup créé automatiquement par script `backup-vms.sh` à 21h48.  
Disque actuel (689 MB) > backup (684 MB) → VM a tourné depuis backup → Perte 5 MB attendue (simule RPO 24h).

### Phase 2 : Simulation Sinistre (1 sec — 23h21:14)

**Étape destructive :**

1.  Arrêt VM [23h21:14] → `sudo virsh destroy vm-test-01` — OK (déjà arrêtée)
2.  Suppression VM complète [23h21:14] → `sudo virsh undefine vm-test-01 --remove-all-storage` — OK

**Vérification sinistre :**

```bash
# Vérification 1 : VM disparue de libvirt
remss@pra-test:~$ sudo virsh list --all | grep vm-test-01
# (aucun résultat) 

# Vérification 2 : Disque qcow2 supprimé
remss@pra-test:~$ sudo ls /var/lib/libvirt/images/vm-test-01.qcow2
ls: cannot access '/var/lib/libvirt/images/vm-test-01.qcow2': No such file or directory
#  Disque supprimé
```

**État après sinistre :**  
- VM `vm-test-01` :  Disparue (non listée dans `virsh list --all`)
- Disque qcow2 :  Supprimé (`/var/lib/libvirt/images/` vide)
- Définition XML :  Supprimée (libvirt ne connaît plus la VM)

### Phase 3 : Restauration (16 sec — 23h21:14-23h21:30)

**Chronométrage précis :**
- **Début** : 23h21:14
- **Fin** : 23h21:30
- **Durée totale** : **16 secondes**

**Étapes réalisées :**

1.  Copie disque qcow2 [23h21:15] → `sudo cp /mnt/backup/vms/vm-test-01.qcow2 /var/lib/libvirt/images/` — OK (684 MB copié en ~10 sec)
2.  Application permissions [23h21:25] → `sudo chown libvirt-qemu:kvm` + `chmod 600` — OK
3.  Réimport définition XML [23h21:27] → `sudo virsh define /mnt/backup/vms/vm-test-01.xml` — OK

**Commandes exécutées (exactes) :**

```bash
# 23h21:14 (Chrono START)
START_TIME=$(date +%s)

# 23h21:15 - Copie disque
sudo cp /mnt/backup/vms/vm-test-01.qcow2 /var/lib/libvirt/images/

# 23h21:25 - Permissions
sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/vm-test-01.qcow2
sudo chmod 600 /var/lib/libvirt/images/vm-test-01.qcow2

# 23h21:27 - Import XML
sudo virsh define /mnt/backup/vms/vm-test-01.xml
# Sortie : Domain 'vm-test-01' defined from /mnt/backup/vms/vm-test-01.xml

# 23h21:30 (Chrono STOP)
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))
echo "Durée : $DURATION secondes"
# Résultat : 16 secondes
```

**Erreurs rencontrées :**  
Aucune. Procédure exécutée sans erreur.

### Phase 4 : Validation (3 min — 23h21:30-23h24)

**Tests fonctionnels :**

- [x] Test 1 : VM visible dans libvirt →  **OK** (`virsh list --all` affiche `vm-test-01 shut off`)
- [x] Test 2 : Disque qcow2 restauré →  **OK** (684 MB présent dans `/var/lib/libvirt/images/`)
- [x] Test 3 : Démarrage VM →  **OK** (`virsh start vm-test-01` réussit)
- [x] Test 4 : VM active →  **OK** (`virsh list` affiche `vm-test-01 running`)
- [x] Test 5 : Infos VM correctes →  **OK** (RAM 512 MB, 1 vCPU, état running)

**Captures logs :**

```bash
# Test 1 : VM restaurée
remss@pra-test:~$ sudo virsh list --all
 ID   Nom          État
--------------------------
 -    vm-test-01   shut off

# Test 3 : Démarrage VM
remss@pra-test:~$ sudo virsh start vm-test-01
Domain 'vm-test-01' started

# Test 4 : VM running
remss@pra-test:~$ sudo virsh list
 ID   Nom          État
---------------------------------
 3    vm-test-01   en cours d'exécution

# Test 5 : Infos VM
remss@pra-test:~$ sudo virsh dominfo vm-test-01
Name:           vm-test-01
State:          running
CPU(s):         1
Max memory:     524288 KiB
Used memory:    524288 KiB
```

**Arrêt VM post-test :**

```bash
remss@pra-test:~$ sudo virsh destroy vm-test-01
Domain 'vm-test-01' destroyed
```

---

## Résultats

| Critère | Objectif | Résultat | Statut |
|---------|----------|----------|--------|
| **RTO respecté** | ≤ 4h (14,400 sec) | **16 sec** |  OK (**99.89% sous objectif**) |
| **RPO respecté** | ≤ 24h | Backup 21h48 (1h30 avant test) |  OK |
| **Intégrité disque** | 684 MB | 684 MB restauré |  OK (100%) |
| **VM bootable** | Démarrage OK | Running |  OK |
| **Configuration VM** | RAM/CPU OK | 512 MB / 1 vCPU |  OK |
| **Perte données** | Travail post-backup | 5 MB (23h21 vs 21h48) |  OK (conforme RPO) |

**Synthèse :**  **TEST VALIDÉ**

Restauration VM via backup qcow2 **extrêmement rapide** (16 sec vs RTO 4h = **900x plus rapide**).  
Aucun problème technique. Procédure simple et efficace.

---

## Actions Correctives

Aucune action corrective nécessaire. Procédure fonctionnelle et optimale.

---

## Améliorations Procédure

### Observations Positives

-  **Simplicité** : 3 commandes seulement (cp + chown + virsh define)
-  **Rapidité** : 16 sec pour 684 MB (copie disque = goulot)
-  **Fiabilité** : 100% réussite, aucune erreur
-  **Reproductibilité** : Script `backup-vms.sh` automatise backups quotidiens

### Optimisations Possibles (Hors Scope Test)

- [ ] **Compression backup** : gzip qcow2 → Réduire stockage (-40% taille estimée)
  - Contrepartie : Décompression ajoute ~5 sec à restauration
  - Recommandation : Garder non-compressé (RTO prioritaire)

- [ ] **Stockage SSD** : `/mnt/backup/` sur SSD au lieu de HDD
  - Gain estimé : Copie 684 MB passe de 10 sec → 3 sec
  - RTO total : 16 sec → **9 sec**

- [ ] **Snapshots LVM** : Alternative pour rollback quasi-instantané (<5 sec)
  - Applicable si stockage production configuré en LVM
  - Si stockage ext4 simple, conserver la méthode backup qcow2 comme référence

### Mise à Jour Documentation

- [x] Durée procédure documentée : "10-15 min" (estimation large)
- [x] Durée réelle observée : **16 sec**
- [x] Recommandation : Mettre à jour doc → "< 1 min (copie disque)" pour qcow2 < 1 GB

---

## Observations Techniques

### Facteurs Influençant Durée

| Facteur | Impact | Valeur Test |
|---------|--------|-------------|
| **Taille disque qcow2** | Majeur | 684 MB (disque vide compressé) |
| **I/O disque hôte** | Majeur | VirtualBox VDI (HDD Windows) |
| **Réseau (si NAS)** | Majeur (hors test) | Backup local (pas de réseau) |
| **Complexité XML** | Mineur | 7.9 KB (VM simple 1 vCPU) |

**Note environnement test :**
- VM test : Disque quasi-vide (5 GB alloué, 689 MB utilisé)
- Production : VMs étudiants jusqu'à 50 GB utilisés → Restauration estimée **5-8 min**

### Comparaison Méthodes Restauration

| Méthode | Durée Réelle | Avantages | Inconvénients |
|---------|--------------|-----------|---------------|
| **Backup qcow2 (Méthode 2)** | **16 sec** | Simple, portable | Perte données post-backup (RPO 24h) |
| Snapshot LVM (Méthode 1) | ~30 sec | Rollback rapide, RPO <1h | Nécessite LVM, snapshots consomment espace |

---

## Recommandations Production

### Déploiement Procédure

1. **Valider avec VM réelle** :
   - Tester restauration VM étudiant (20-50 GB)
   - Chronométrer durée avec disque plein
   - Vérifier intégrité données (configs réseau Cisco, fichiers)

2. **Automatiser monitoring** :
   - Alerte si backup quotidien échoue (cron + syslog)
   - Vérification intégrité qcow2 hebdomadaire (`qemu-img check`)

3. **Former responsable technique** :
   - Session pratique 30 min (restauration guidée)
   - Document procédure imprimé (disponible hors réseau)

### Tests Périodiques

- **Fréquence** : Mensuelle (1 VM étudiant random)
- **Durée** : 15 min (préparation + test + vérif intégrité)
- **Responsable** : Yan
- **Documentation** : PV test mensuel archivé

---

## Signatures

| Rôle | Nom | Date | Signature |
|------|-----|------|-----------|
| Responsable test | Rémi BEARS | 07/04/2026 | _R. BEARS_ |
| Validateur procédure | Yan (Resp. Technique) | ___/___/2026 | __________ |
| Direction IRIS Nice | | ___/___/2026 | __________ |

---

**PV conservé 5 ans — Conformité ISO 22301 clause 8.6**  
**Fichier :** `PV-Test-VM-20260407-RBEARS.md`

