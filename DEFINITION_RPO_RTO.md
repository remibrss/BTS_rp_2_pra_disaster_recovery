# Définition RPO/RTO par Service — École IRIS Nice
## Plan de Reprise d'Activité (PRA) — Infrastructure Linux

**Version :** 2.0 (Linux)  
**Date :** 7 avril 2026  
**Auteur :** Rémi BEARS — BTS SIO SISR  

---

## 1. Concepts RPO/RTO

### 1.1 Définitions

| Concept | Signification | Exemple Concret | Impact |
|---------|---------------|-----------------|--------|
| **RPO** (Recovery Point Objective) | **Perte de données maximale acceptable** — Intervalle entre deux sauvegardes | RPO 4h = backup toutes les 4h → si panne 14h, restauration backup 10h = **4h travail perdues** | Détermine fréquence backups |
| **RTO** (Recovery Time Objective) | **Temps maximal remise en service** — Durée acceptable avant restauration complète | RTO 2h = service doit être restauré dans 2h suivant panne détectée | Détermine urgence procédures + ressources |

**Relation RPO/RTO :**
- RPO court (1h) → Backups fréquents → Charge I/O disque élevée
- RTO court (30min) → Procédures optimisées, redondance, expertise pointue
- **Compromis** selon criticité métier vs coût/complexité

**Sources :**
- ANSSI Guide PRA/PCA 2018 : "RPO et RTO constituent les deux piliers du PRA"
- ISO 22301:2019 : Business Continuity Objectives (BCO)

---

## 2. Objectifs RPO/RTO par Service

### 2.1 Services Critiques (RTO ≤ 4h)

#### OpenLDAP (Annuaire Central)

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **4 heures** | Perte acceptable : créations comptes/modifs groupes demi-journée. Au-delà = perte journée entière inacceptable (nouveaux étudiants inscrits, mdp changés perdus). |
| **RTO** | **2 heures** | Sans LDAP = auth impossible FreeRADIUS/Samba → **arrêt total activité**. 2h = délai max avant impact pédagogique sévère (étudiants renvoyés, cours annulé). |
| **Fréquence backup cible** | **Toutes les 4h** (cron : 0 */4 * * *) | Backup quotidien (nuit) INSUFFISANT → RPO 24h inacceptable. |
| **Procédure restauration** | `slapadd -F /etc/ldap/slapd.d/ -l /mnt/backup/ldap/backup.ldif` | Durée estimée : 30min (import LDIF + restart service) |
| **Ressources nécessaires** | Backup LDIF valide, serveur Linux fonctionnel, compétences OpenLDAP | Yan formé commandes slapcat/slapadd |

**Commandes backup automatisé :**
```bash
#!/bin/bash
# /usr/local/bin/backup-ldap.sh
DATE=$(date +%Y%m%d_%H%M%S)
slapcat -n 1 -l /mnt/backup/ldap/backup_${DATE}.ldif
# Garder seulement 14 derniers backups (7 jours × 2/jour si 4h fréquence = 42 backups, ici simplifié 14)
find /mnt/backup/ldap/ -name "backup_*.ldif" -mtime +7 -delete
```

**Cron (toutes les 4h) :**
```cron
0 */4 * * * /usr/local/bin/backup-ldap.sh
```

**Source justification RTO :** ITIL v4 — "Services à haute dépendance = RTO court impératif"

---

#### VMs Étudiants SISR (15 machines KVM)

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **24 heures** | VMs utilisées pour TP progressifs (1 mois). Perte d'une journée = acceptable si étudiants refont TP jour perdu. Au-delà (perte semaine) = inacceptable. |
| **RTO** | **4 heures** | VMs nécessaires pour TP réseau quotidiens. Délai 4h = demi-journée → TP reporté ou salle secours. |
| **Fréquence backup cible** | **Quotidien (23h00)** + snapshots LVM avant modif critique | Snapshots LVM = restauration rapide. Backups qcow2 = protection long terme. |
| **Procédure restauration** | `virsh restore /mnt/backup/vms/VM-ETUD-XX.save` OU `qemu-img convert` | Durée estimée : 1h/VM → 15 VMs parallèle (5×5) = 3h max |
| **Ressources nécessaires** | Backups qcow2 ou snapshots LVM, hyperviseur KVM opérationnel, stockage 600GB | Restauration 15×40GB = 600GB espace requis |

**Commandes backup VMs :**
```bash
#!/bin/bash
# Snapshot LVM quotidien (rapide, sur même disque)
for vm in $(virsh list --name --all); do
    lvcreate -L5G -s -n ${vm}_snap_$(date +%Y%m%d) /dev/vg0/${vm}
done

# Backup complet qcow2 (lent, vers NAS externe - hebdomadaire)
for vm in $(virsh list --name --all); do
    virsh dumpxml $vm > /mnt/backup/vms/${vm}.xml
    cp /var/lib/libvirt/images/${vm}.qcow2 /mnt/backup/vms/
done
```

**Challenge :** RPO 24h signifie qu'un étudiant peut perdre sa journée de TP. Est-ce vraiment acceptable ?  
**Alternative possible :** RPO 8h (snapshot matin + soir) si étudiants manipulent configs critiques quotidiennement.

---

#### FreeRADIUS (Authentification Wi-Fi 802.1X)

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **24 heures** | Config RADIUS change rarement (ajout utilisateur LDAP backend, pas config FreeRADIUS directe). Perte config récente = re-configuration manuelle acceptable. |
| **RTO** | **2 heures** | Sans RADIUS = Wi-Fi 802.1X impossible → étudiants/profs bloqués accès réseau. Critique immédiat. |
| **Fréquence backup cible** | **Quotidien (23h00)** + git versioning manuel après modif | `/etc/freeradius/3.0/` backupé avec rsync quotidien. |
| **Procédure restauration** | `rsync -av /mnt/backup/radius/ /etc/freeradius/3.0/ && systemctl restart freeradius` | Durée estimée : 15min (copie configs + restart) |

**Commandes backup :**
```bash
#!/bin/bash
# Backup configs FreeRADIUS
rsync -av --delete /etc/freeradius/3.0/ /mnt/backup/radius/
# OU git versioning
cd /etc/freeradius/3.0/ && git add . && git commit -m "Backup auto $(date)" && git push
```

---

### 2.2 Services Haute Criticité (RTO ≤ 24h)

#### Partages Fichiers Samba

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **24 heures** | Documents pédagogiques modifiés quotidiennement (cours mis à jour, TP ajoutés). Perte d'une journée = acceptable (profs ont copies locales souvent). |
| **RTO** | **8 heures** | Profs peuvent travailler temporairement sans accès partages (docs locaux, cloud personnel). Au-delà demi-journée = gêne importante. |
| **Fréquence backup cible** | **Quotidien (23h00)** + backup incrémental (12h00) optionnel | Backup incrémental midi = RPO 12h si jugé nécessaire. |
| **Procédure restauration** | `rsync -av /mnt/backup/samba/ /srv/samba/partages/` | Durée estimée : 2h (restore 200GB + vérif permissions) |

---

#### Bind9 DNS

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **7 jours** | Zones DNS changent rarement (ajout enregistrement mensuel). Perte config récente = re-configuration manuelle acceptable (10 min). |
| **RTO** | **1 heure** | DNS down = résolution noms impossible → accès ressources par IP uniquement. Gênant mais non bloquant total court terme. |
| **Fréquence backup cible** | **Hebdomadaire (dimanche 23h00)** | Config statique → backup fréquent inutile. |
| **Procédure restauration** | `rsync -av /mnt/backup/dns/ /etc/bind/ && systemctl restart named` | Durée estimée : 10min |

---

#### Supervision Zabbix

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **7 jours** | Config supervision change rarement (ajout hôte mensuel). Historique métriques non critique (perte acceptable). |
| **RTO** | **24 heures** | Supervision non bloquante court terme (pannes détectées manuellement temporairement). Au-delà = risque incident non détecté. |
| **Fréquence backup cible** | **Hebdomadaire** | `mysqldump zabbix > /mnt/backup/zabbix/zabbix_db.sql` + `/etc/zabbix/` rsync |
| **Procédure restauration** | Réinstall Zabbix + import DB + restore `/etc/zabbix/` | Durée estimée : 4h |

---

### 2.3 Services Moyenne Criticité (RTO ≤ 72h)

#### ISC DHCP Server

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **7 jours** | Plages DHCP changent rarement. Perte réservations = acceptable (renouvellement bail auto). |
| **RTO** | **1 heure** | DHCP down = postes neufs sans IP → config statique temporaire fastidieuse. Rétablir DHCP rapidement évite manipulations. |
| **Fréquence backup cible** | **Hebdomadaire** + git versioning `/etc/dhcp/dhcpd.conf` | Config statique, backup fréquent inutile. |
| **Procédure restauration** | `rsync -av /mnt/backup/dhcp/ /etc/dhcp/ && systemctl restart isc-dhcp-server` | Durée estimée : 10min |

---

#### Configurations Réseau Cisco

| Paramètre | Valeur | Justification |
|-----------|--------|---------------|
| **RPO** | **30 jours** | Configs réseau modifiées mensuellement (ajout VLAN, ACL, user RADIUS). Perte modifs récentes = re-config manuelle acceptable. |
| **RTO** | **8 heures** | Équipement neuf nécessite config complète. 8h = journée travail pour restore config depuis backup TFTP/SCP. |
| **Fréquence backup cible** | **Mensuel** + backup manuel après modif majeure | Automatiser backup hebdo recommandé (script Python + SCP — voir RP-01). |
| **Procédure restauration** | `copy tftp://192.168.99.10/cisco-2960s-backup.cfg running-config` | Durée estimée : 30min/équipement |

---

## 3. Tableau Récapitulatif RPO/RTO

| Service | Criticité | RPO | RTO | Fréquence Backup | Durée Restauration |
|---------|-----------|-----|-----|------------------|-------------------|
| **OpenLDAP** | CRITIQUE | 4h | 2h | 4h (cron */4) | 30min |
| **VMs KVM (×15)** | CRITIQUE | 24h | 4h | Quotidien + snapshots LVM | 3h (15 VMs) |
| **FreeRADIUS** | CRITIQUE | 24h | 2h | Quotidien | 15min |
| **Bind9 DNS** | CRITIQUE | 7j | 1h | Hebdomadaire | 10min |
| **Samba Partages** | HAUTE | 24h | 8h | Quotidien | 2h |
| **Zabbix Supervision** | HAUTE | 7j | 24h | Hebdomadaire | 4h |
| **ISC DHCP** | MOYENNE | 7j | 1h | Hebdomadaire | 10min |
| **Configs Cisco** | HAUTE | 30j | 8h | Mensuel | 1h30 |

---

## 4. Analyse Faisabilité et Contraintes

### 4.1 Contraintes Techniques

| Contrainte | Impact | Mitigation |
|------------|--------|------------|
| **RPO 4h LDAP = backups 6×/jour** | Charge I/O disque × 6 | Backups LDIF légers (50-200 MB), impact minime |
| **RTO 2h LDAP/RADIUS = restauration rapide** | Procédure simple (slapadd) | Formation Yan + tests trimestriels |
| **Restauration 15 VMs en 4h** | Bande passante réseau/I/O saturés | Snapshots LVM locaux (pas NAS réseau) |
| **Absence serveur spare** | Impossible respecter RTO si panne serveur | **RISQUE MAJEUR** — VM cloud temporaire (AWS/Azure) ou serveur occasion 500€ |

### 4.2 Recommandations Amélioration

| # | Recommandation | Bénéfice | Coût/Complexité |
|---|----------------|----------|-----------------|
| 1 | **Réplication LDAP (second serveur)** | RPO LDAP → 0 (réplication temps réel), RTO → 30min (bascule DNS) | ÉLEVÉ (serveur 1500€ + config réplication) |
| 2 | **Snapshots LVM automatisés quotidiens VMs** | RPO VMs 24h → confirmé, RTO réduit (rollback instant vs restore qcow2) | FAIBLE (script cron) |
| 3 | **Backup externalisé cloud (rsync Backblaze)** | Protection sinistre site (incendie, inondation) | MOYEN (10€/mois pour 1TB) |
| 4 | **Monitoring backups Zabbix** | Alertes échec backup (RP-03 mentionné AO) | FAIBLE (script check backup + Zabbix trigger) |
| 5 | **Tester restauration LDAP trimestriellement** | Validation RTO 2h réaliste, formation équipe | FAIBLE (2h tests/trimestre) |

---

## 5. Scénarios Dépassement RPO/RTO

### 5.1 Scénario 1 : Panne Serveur Physique Vendredi 18h

**Impact :**
- Panne détectée vendredi soir → Intervention samedi matin
- Si pas serveur spare → **VM cloud temporaire** (AWS EC2 t3.medium 2vCPU/4GB)
- Restauration services critiques sur VM cloud : 4h

**Conséquences :**
- Weekend sans accès infrastructure (acceptable)
- Lundi matin : Services critiques opérationnels sur VM cloud temporaire
- Serveur physique remplacé/réparé dans semaine

**Mitigation :**
- Procédure "Restauration sur VM cloud" documentée (AWS/Azure/OVH)
- Budget pré-approuvé 100€ urgence cloud (1 semaine VM)

### 5.2 Scénario 2 : Corruption Base LDAP Mercredi 10h

**Impact :**
- Dernier backup LDAP valide : mercredi 6h00 → **RPO 4h respecté**
- Restauration slapadd : 30min → **RTO 2h respecté** (service rétabli 10h30)

**Conséquences :**
- Interruption service 10h-10h30 = 30min
- Perte données : comptes créés entre 6h-10h (4h) → Re-création manuelle

**Validation :** Scénario nominal → RPO/RTO bien dimensionnés

---

## 6. Validation et Approbation

### 6.1 Checklist Validation RPO/RTO

- [x] RPO/RTO définis pour TOUS services critiques
- [x] Justifications métier documentées
- [x] Fréquence backups cohérente avec RPO
- [x] Durées restauration estimées (à valider par tests réels)
- [ ] **Tests restauration effectués** (PV obligatoire) → `PV_TESTS_RESTAURATION.md`
- [ ] **Validation responsable technique** (Yan)
- [ ] **Validation direction** (budget backups, serveur spare/cloud)

### 6.2 Points Vigilance pour Validation

**Questions à poser à Yan :**

1. **RPO 4h pour LDAP** → Backups 6×/jour faisables techniquement ? Impact performance serveur ?
2. **RTO 2h pour LDAP** → Formation slapcat/slapadd reçue ? Procédure testée ?
3. **Absence serveur spare** → Budget pour VM cloud urgence (100€/semaine) pré-approuvé ?
4. **RPO 24h VMs** → Acceptable perdre journée TP ou préférer snapshots matin+soir (RPO 8h) ?

---

## 7. Indicateurs Suivi

| KPI | Formule | Objectif | Mesure |
|-----|---------|----------|--------|
| **Taux respect RPO** | Nb incidents perte ≤ RPO / Total incidents | 100% | Audit post-incident |
| **Taux respect RTO** | Nb incidents restaurés ≤ RTO / Total | ≥ 95% | Chronomètre restauration |
| **Disponibilité LDAP** | (8760h - downtime) / 8760h | ≥ 99,5% | Monitoring Zabbix |
| **Succès tests restore** | Nb tests OK / Total tests | 100% | PV tests trimestriels |

---

## Sources et Références

- **ANSSI** : Guide PRA/PCA 2018 — Définition RPO/RTO
- **ISO 22301:2019** : Business Continuity Objectives (clause 8.2.3)
- **ITIL v4** : Service Level Management — SLA/OLA liés RTO
- **OpenLDAP** : Administrator's Guide — Backup and Restore Best Practices
- **KVM/libvirt** : Virtualization Guide — Snapshot Management
- **Gartner** : "Best Practices for Defining RTO and RPO" (2020)

---

**Prochaine étape :** Rédiger procédures détaillées restauration → `PRA_COMPLET.md`
