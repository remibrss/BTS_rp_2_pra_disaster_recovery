# Inventaire des Actifs Critiques — École IRIS Nice
## Plan de Reprise d'Activité (PRA) — Infrastructure Linux

**Version :** 2.0 (Linux)  
**Date :** 7 avril 2026  
**Auteur :** Rémi BEARS — BTS SIO SISR  

---

## 1. Méthodologie de Classification

### 1.1 Échelle de Criticité

| Niveau | Critère | Impact arrêt | Délai tolérance |
|--------|---------|--------------|-----------------|
| **CRITIQUE** | Service bloquant activité pédagogique | Arrêt immédiat formation | < 4h |
| **HAUTE** | Service dégradant fortement activité | Activité limitée possible | < 24h |
| **MOYENNE** | Service impactant confort/efficacité | Contournement temporaire faisable | < 72h |

**Source méthodologie :** ANSSI Guide PRA/PCA 2018, section "Analyse d'impact métier (BIA)"

---

## 2. Inventaire Complet des Actifs

### 2.1 Services Applicatifs Linux

| Actif | Description | Criticité | Dépendances | Justification Criticité |
|-------|-------------|-----------|-------------|-------------------------|
| **OpenLDAP (slapd)** | Annuaire LDAP centralisé : comptes utilisateurs (étudiants, profs, admins), groupes, authentification services | **CRITIQUE** | Aucune (service fondamental) | Sans LDAP = impossible auth utilisateurs FreeRADIUS, Samba, VMs → arrêt total. Source : OpenLDAP Admin Guide "LDAP is the central authentication store" |
| **FreeRADIUS (radiusd)** | Serveur RADIUS pour authentification 802.1X Wi-Fi (WPA3-Enterprise nominative) | **CRITIQUE** | OpenLDAP (backend auth) | Sans RADIUS = Wi-Fi inaccessible (auth impossible) → étudiants/profs bloqués. Pas de fallback PSK selon RP-01. |
| **ISC DHCP Server (dhcpd)** | Attribution automatique IPs par VLAN (10, 20, 30, 40, 99) | **HAUTE** | Aucune (standalone) | Config statique temporaire possible mais fastidieuse (15 étudiants + profs). Gênant mais non bloquant court terme. |
| **Bind9 DNS (named)** | Résolution noms domaine interne `iris-nice.local` + forwarder Internet | **CRITIQUE** | Aucune (standalone) | Sans DNS = résolution noms impossible → accès ressources par IP uniquement (partages \\192.168.x.x inopérationnels). Critique ergonomie. |
| **Samba 4 (smbd/nmbd)** | Partages fichiers pédagogiques SMB/CIFS (cours, TP, documents admins) | **HAUTE** | OpenLDAP (auth + perms) | Activité possible sans accès immédiat (docs locaux/cloud temporaire) mais dégradation forte productivité profs. |
| **Zabbix Server/Agent** | Supervision infrastructure : alertes pannes réseau, serveurs, services | **HAUTE** | MySQL (base Zabbix), réseau | Pas bloquant immédiatement mais crucial pour détecter pannes. Sans supervision = incident non détecté → aggravation. |
| **15 VMs Étudiants SISR (KVM)** | Machines virtuelles TP réseau (GNS3, Packet Tracer, labs Linux/Windows) | **CRITIQUE** | Hyperviseur KVM, réseau (VLANs) | Cœur activité pédagogique SISR. Perte = 1 mois TP non récupérable. RPO doit être court (24h max). |

### 2.2 Infrastructure Système et Virtualisation

| Actif | Description | Criticité | Dépendances | Justification |
|-------|-------------|-----------|-------------|---------------|
| **Serveur Physique (Dell/HP)** | Hôte unique : OS Ubuntu Server + hyperviseur KVM + tous services | **CRITIQUE** | Alimentation électrique, UPS | Single point of failure matériel. Panne = perte totale services. |
| **Hyperviseur KVM/libvirt** | Virtualisation VMs étudiants via QEMU/KVM + gestion libvirt/virsh | **CRITIQUE** | Serveur physique, stockage LVM | Sans hyperviseur = impossible démarrer VMs → arrêt TP réseau. |
| **Stockage LVM** | Logical Volume Manager : volumes logiques VMs + snapshots | **CRITIQUE** | Disques physiques RAID | Snapshots LVM = mécanisme RPO court pour VMs. Panne LVM = perte accès VMs. |
| **Système de fichiers (ext4/xfs)** | Stockage données services : `/var/lib/libvirt/`, `/srv/`, `/etc/` | **CRITIQUE** | Disques RAID, LVM | Corruption filesystem = perte configs/données. |
| **Réseau (bridge br0 + VLANs)** | Bridge Linux + VLAN tagging pour VMs (connexion aux VLANs réseau) | **HAUTE** | Interfaces physiques (eth0) | Panne réseau = isolation VMs. Peut être reconfiguré rapidement (non bloquant si serveur accessible console). |

### 2.3 Configurations et Données Critiques

| Actif | Emplacement | Criticité | Dépendances | Sauvegarde Actuelle |
|-------|-------------|-----------|-------------|---------------------|
| **Base LDAP (données)** | Export `slapcat` → `/tmp/backup.ldif` | **CRITIQUE** | Service slapd running | Backup manuel ou cron quotidien ? (à vérifier) |
| **Config OpenLDAP** | `/etc/ldap/slapd.d/` (cn=config) | **CRITIQUE** | Aucune (fichiers statiques) | rsync ou git ? (à vérifier) |
| **Config FreeRADIUS** | `/etc/freeradius/3.0/` (clients, users, eap, ldap) | **HAUTE** | Aucune | rsync ou git ? |
| **Config DHCP** | `/etc/dhcp/dhcpd.conf` + `/etc/dhcp/dhcpd.conf.d/` | **MOYENNE** | Aucune | Git versioning recommandé (RP-01) |
| **Zones DNS Bind9** | `/etc/bind/zones/` (iris-nice.local) | **HAUTE** | Aucune | rsync ou git ? |
| **Images VMs KVM** | `/var/lib/libvirt/images/*.qcow2` | **CRITIQUE** | LVM volumes (si stockage LVM) | Backups qcow2 ou snapshots LVM ? (à vérifier) |
| **Configs réseau Cisco** | Backups running-config (TFTP/SCP) | **HAUTE** | Serveur TFTP/SCP | Script automatisé (à vérifier) — voir RP-01 |
| **Partages fichiers** | `/srv/samba/partages/` (200 GB estimés) | **HAUTE** | Filesystem, Samba | rsync quotidien ? (à vérifier) |

---

## 3. Matrice de Dépendances (Ordre de Restauration)

**Graphe de dépendances :**

```
1. INFRASTRUCTURE PHYSIQUE (serveur, alimentation, réseau)
   ↓
2. OS LINUX + SYSTÈME FICHIERS (Ubuntu Server, ext4/xfs, LVM)
   ↓
3. SERVICES RÉSEAU DE BASE
   ├→ Bind9 DNS (résolution noms)
   └→ ISC DHCP (attribution IPs)
   ↓
4. OPENLDAP (annuaire central) ← SERVICE CLÉ
   ↓
5. SERVICES AUTH/PARTAGES (dépendent LDAP)
   ├→ FreeRADIUS (auth Wi-Fi 802.1X)
   └→ Samba 4 (partages fichiers)
   ↓
6. HYPERVISEUR KVM + VMs ÉTUDIANTS
   ↓
7. SUPERVISION (Zabbix) — non bloquant
```

**Ordre de restauration impératif :**
1. Serveur physique + OS Linux → **PRIO 1**
2. Bind9 DNS + DHCP → **PRIO 2** (services réseau essentiels)
3. **OpenLDAP** → **PRIO 3** (BLOQUE FreeRADIUS et Samba)
4. FreeRADIUS + Samba → **PRIO 4**
5. Hyperviseur KVM + VMs étudiants → **PRIO 5**
6. Supervision Zabbix → **PRIO 6** (non bloquant)

**Justification :** OpenLDAP est le point de convergence — FreeRADIUS et Samba en dépendent pour authentification. Restaurer LDAP en priorité débloque le reste. Source : FreeRADIUS Docs "LDAP module dependencies"

---

## 4. Analyse de Risques par Actif

| Actif | Risque Principal | Probabilité | Impact | Mesure Protection Actuelle |
|-------|------------------|-------------|--------|----------------------------|
| **Serveur physique** | Panne disque, carte mère, alim | MOYENNE | CRITIQUE | RAID ? UPS ? (à vérifier) |
| **Base LDAP** | Corruption slapd.d, suppression accidentelle | FAIBLE | CRITIQUE | Backup quotidien ? (à vérifier) |
| **VMs KVM** | Suppression accidentelle, corruption qcow2 | MOYENNE | CRITIQUE | Snapshots LVM quotidiens ? (à vérifier) |
| **Partages Samba** | Ransomware, suppression fichiers | MOYENNE | HAUTE | Antivirus ClamAV ? Backups ? |
| **Configs services** | Écrasement config, erreur humaine | MOYENNE | HAUTE | Git versioning ? Backup rsync ? |

**Recommandations prioritaires :**
1. **Vérifier existence et fréquence backups LDAP** → Si inexistant = RISQUE MAJEUR
2. **Documenter politique snapshots VMs KVM** → RPO actuel inconnu
3. **Automatiser backups configs** (`/etc/`) → Git + cron quotidien
4. **Implémenter backup externalisé** → rsync vers NAS ou cloud (protection sinistre site)

---

## 5. Capacités de Stockage et Performance

### 5.1 Estimation Volumétrie

| Service | Taille Données | Backup Complet | Incrément Quotidien |
|---------|----------------|----------------|---------------------|
| Base LDAP (export LDIF) | 50-200 MB | 200 MB | 10 MB |
| Configs `/etc/` | 500 MB | 500 MB | 50 MB |
| VMs KVM (15 × 40 GB qcow2) | 600 GB | 600 GB | 50 GB (snapshots delta) |
| Partages Samba | 200 GB | 200 GB | 5 GB |
| Logs `/var/log/` | 10 GB | 10 GB | 1 GB |
| **TOTAL** | **~810 GB** | **~810 GB** | **~116 GB/jour** |

**Contrainte stockage backup :**
- Rétention 7 jours backups complets → **810 GB × 7 = 5,7 TB**
- Rétention 30 jours incrémentaux → **116 GB × 30 = 3,5 TB**
- **Besoin total estimé : ~9-10 TB** espace dédié sauvegardes

**Solution stockage recommandée :**
- NAS externe 12 TB (Synology, QNAP)
- OU disques internes RAID 1 (2× 6 TB)
- OU backup cloud (Backblaze B2, Wasabi)

---

## 6. Points de Vigilance Identifiés

| # | Point de Vigilance | Criticité | Action Recommandée |
|---|-------------------|-----------|---------------------|
| 1 | **Absence redondance serveur** | CRITIQUE | PRA doit inclure procédure restauration sur serveur spare ou VM temporaire cloud |
| 2 | **Single point of failure LDAP** | CRITIQUE | Envisager réplication LDAP (second serveur) OU backups très fréquents (4h) |
| 3 | **Fréquence backups inconnue** | HAUTE | Auditer politique backup actuelle (voir Étape 1 guide mise en pratique) |
| 4 | **Backups on-site uniquement ?** | HAUTE | Si backups même site = risque sinistre total (incendie). Backup externalisé obligatoire. |
| 5 | **Tests restauration jamais réalisés** | CRITIQUE | PRA non validé = non fiable. Tests trimestriels minimum. |
| 6 | **Pas de monitoring backups** | HAUTE | Intégrer alertes échec backup dans Zabbix (RP-03 mentionné AO) |

---

## 7. Checklist Validation Inventaire

- [x] Tous services critiques identifiés
- [x] Criticité justifiée par impact métier
- [x] Dépendances cartographiées (graphe restauration)
- [x] Ordre restauration logique défini
- [ ] **Politique backup actuelle auditée** (à compléter par Yan/Rémi)
- [ ] **Capacité stockage backup vérifiée**
- [ ] **Matériel spare inventorié** (serveur secours, disques)

---

## 8. Différences Infrastructure Linux vs Windows

| Aspect | Windows AD (initial, erroné) | Linux OpenLDAP (réel) |
|--------|------------------------------|----------------------|
| **Annuaire** | Active Directory (AD DS) | OpenLDAP (slapd) |
| **Auth centralisée** | Kerberos AD | LDAP bind + SSSD |
| **Backups** | wbadmin, ntdsutil | slapcat, rsync, borgbackup |
| **Hyperviseur** | Hyper-V | KVM/QEMU (libvirt) |
| **Commandes** | PowerShell | bash, virsh, ldapsearch |
| **Snapshots VMs** | Hyper-V checkpoints | LVM snapshots, virsh snapshot |
| **Partages fichiers** | SMB natif Windows | Samba 4 (SMB sur Linux) |
| **Supervision** | SCOM (System Center) | Zabbix, Nagios, Prometheus |

---

## Sources et Méthodes

- **ANSSI** : Guide PRA/PCA 2018, Sécurité Serveurs Linux 2022
- **ISO 22301:2019** : Analyse criticité et dépendances
- **ITIL v4** : Service Asset and Configuration Management
- **OpenLDAP** : Administrator's Guide v2.6 — Backup and Restore
- **libvirt/KVM** : Virtualization Deployment Guide — Snapshots and Backup
- **FreeRADIUS** : Documentation — LDAP Module Dependencies

---

**Prochaine étape :** Définir RPO/RTO précis par service → `DEFINITION_RPO_RTO.md`
