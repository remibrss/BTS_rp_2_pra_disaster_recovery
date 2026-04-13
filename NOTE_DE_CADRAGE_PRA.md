# Note de Cadrage — Plan de Reprise d'Activité (PRA)
## École IRIS Nice — Infrastructure IT Linux

**Version :** 2.0 (Linux)  
**Date :** 7 avril 2026  
**Auteur :** Rémi BEARS — BTS SIO SISR  
**Statut :** Draft  

---

## ⚠️ Note Préliminaire : Clarification Infrastructure

**Voir :** `NOTE_CHALLENGE_INCOHERENCE_AO.md` pour explication détaillée

**Résumé :** L'appel d'offre #2 mentionne "Active Directory", mais l'infrastructure réseau déployée (RP-01) utilise **FreeRADIUS standalone sans AD**. Ce PRA est donc basé sur l'infrastructure **RÉELLE Linux** cohérente avec RP-01.

---

## 1. Contexte et Enjeux

### 1.1 Description de l'Infrastructure

L'École IRIS Nice dispose d'une infrastructure IT centralisée hébergée sur un **serveur physique unique Linux** :

**Serveur Principal :**
- **OS :** Ubuntu Server 22.04 LTS ou Debian 12
- **Hyperviseur :** KVM/QEMU (libvirt) pour virtualisation VMs étudiants
- **Rôle :** Serveur multi-services + hôte virtualisation

**Services Critiques :**
- **OpenLDAP** : Annuaire centralisé LDAP (comptes utilisateurs, groupes)
- **FreeRADIUS** : Authentification 802.1X Wi-Fi (WPA3-Enterprise)
- **ISC DHCP Server** : Attribution IPs dynamiques par VLAN
- **Bind9 DNS** : Résolution noms domaine interne (`iris-nice.local`)
- **15 VMs Étudiants SISR** : Environnements TP réseau (KVM)
- **Zabbix/Nagios** : Supervision infrastructure réseau
- **Samba 4** : Partages fichiers pédagogiques (SMB)
- **Configurations Réseau** : Backups configs Cisco (switches, routeur, bornes)

### 1.2 Enjeux Métier

**Risques Identifiés :**
- **Panne matérielle** (disque, carte mère, alimentation) → Arrêt total activité pédagogique
- **Corruption logicielle** (base LDAP, VMs KVM) → Perte données étudiants
- **Sinistre majeur** (incendie, inondation, surtension) → Destruction infrastructure complète
- **Attaque ransomware** → Chiffrement données/VMs

**Impact Métier :**
- **Pédagogique** : Interruption TP réseau, impossibilité auth étudiants Wi-Fi
- **Administratif** : Perte accès documents, plannings
- **Réputationnel** : Image dégradée si indisponibilité prolongée

**Impératif :** Disposer d'un PRA documenté, testé et reproductible par le responsable technique en autonomie.

---

## 2. Objectifs du PRA

### 2.1 Objectifs Métier

1. **Minimiser interruption service** : Restaurer services critiques dans délais RTO
2. **Préserver données** : Limiter perte données au seuil RPO tolérable
3. **Garantir autonomie** : Procédures exécutables sans support externe
4. **Prouver fiabilité** : Tests réguliers avec PV validation

### 2.2 Objectifs Techniques

- Définir RPO/RTO par service selon criticité métier
- Documenter procédures restauration bash reproductibles
- Identifier dépendances entre services (ordre restauration)
- Valider procédures par tests réels (PV obligatoire)

---

## 3. Méthodologie et Sources

### 3.1 Référentiels Appliqués

| Référentiel | Utilisation | Source |
|-------------|-------------|--------|
| **ANSSI — Guide PRA/PCA 2018** | Définition RPO/RTO, scénarios sinistres | [ssi.gouv.fr](https://www.ssi.gouv.fr/) |
| **ISO 22301:2019** | Management continuité activité | Standard ISO |
| **ITIL v4 — Service Continuity** | Best practices restauration services IT | AXELOS |
| **ANSSI — Sécurité Serveurs Linux 2022** | Hardening, backups, disaster recovery | ANSSI |
| **OpenLDAP Admin Guide** | Backup/restore LDAP (slapcat/slapadd) | openldap.org |
| **KVM Disaster Recovery Guide** | Snapshots LVM, backups qcow2, virsh | libvirt.org |

### 3.2 Démarche Appliquée

```
1. Inventaire actifs → Criticité (Critique/Haute/Moyenne)
2. Analyse dépendances → Ordre restauration
3. Définition RPO/RTO → Selon impact métier
4. Identification scénarios → Probabilité × Impact
5. Rédaction procédures bash → Reproductibles
6. Tests et validation → PV de recette
7. Amélioration continue → Mise à jour post-tests
```

---

## 4. Livrables Produits

| # | Livrable | Description | Fichier |
|---|----------|-------------|---------|
| 0 | **Note challenge AO** | Explication incohérence AD (AO #2) vs Linux (RP-01) | `NOTE_CHALLENGE_INCOHERENCE_AO.md` |
| 1 | **Inventaire actifs critiques** | Services Linux, VMs KVM, criticité, dépendances | `INVENTAIRE_ACTIFS_CRITIQUES.md` |
| 2 | **Définition RPO/RTO** | Objectifs par service avec justifications | `DEFINITION_RPO_RTO.md` |
| 3 | **PRA complet Linux** | Scénarios + procédures bash restauration | `PRA_COMPLET.md` |
| 4 | **PV tests restauration** | Preuves tests réalisés (2 services minimum) | `PV_TESTS_RESTAURATION.md` |
| 5 | **Procédure restore OpenLDAP** | Check-list exécutable bash | `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md` |
| 6 | **Procédure restore VM KVM** | Check-list exécutable virsh | `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md` |

---

## 5. Périmètre et Exclusions

### 5.1 Inclus dans le PRA

- ✅ OpenLDAP (annuaire comptes utilisateurs)
- ✅ FreeRADIUS (authentification Wi-Fi 802.1X)
- ✅ ISC DHCP / Bind9 DNS
- ✅ 15 VMs étudiants SISR (KVM)
- ✅ Supervision (Zabbix/Nagios)
- ✅ Partages fichiers Samba
- ✅ Configurations réseau Cisco

### 5.2 Exclus du PRA (hors périmètre)

- ❌ Infrastructure réseau physique (switchs, routeur) — Traitée RP-01
- ❌ Postes travail utilisateurs
- ❌ Connexion Internet (dépendance FAI externe)
- ❌ Services cloud externes (hors contrôle)

---

## 6. Architecture Technique Linux

### 6.1 Stack Technologique

```
┌─────────────────────────────────────────────────┐
│  Serveur Physique Dell/HP                       │
│  OS : Ubuntu Server 22.04 LTS                   │
│  IP Management : 192.168.99.10 (VLAN 99)        │
├─────────────────────────────────────────────────┤
│  Services Natifs (systemd)                      │
│  ┌──────────────┐  ┌──────────────┐            │
│  │  OpenLDAP    │  │ FreeRADIUS   │            │
│  │ slapd        │  │ radiusd      │            │
│  │ Port 389/636 │  │ Port 1812/13 │            │
│  └──────────────┘  └──────────────┘            │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ ISC DHCP     │  │  Bind9 DNS   │            │
│  │ dhcpd        │  │  named       │            │
│  └──────────────┘  └──────────────┘            │
│  ┌──────────────┐  ┌──────────────┐            │
│  │ Samba 4      │  │ Zabbix Agent │            │
│  │ smbd/nmbd    │  │ + Server     │            │
│  └──────────────┘  └──────────────┘            │
├─────────────────────────────────────────────────┤
│  Hyperviseur KVM (libvirt/QEMU)                 │
│  Storage : LVM (snapshots) + qcow2 images       │
│  ┌──────┐ ┌──────┐       ┌──────┐              │
│  │VM-01 │ │VM-02 │  ...  │VM-15 │              │
│  │ETUD-1│ │ETUD-2│       │ETUD15│              │
│  └──────┘ └──────┘       └──────┘              │
│  Network : Bridge br0 + VLANs tagged            │
└─────────────────────────────────────────────────┘
```

### 6.2 Emplacements Critiques

| Élément | Chemin | Backup Target |
|---------|--------|---------------|
| **Config OpenLDAP** | `/etc/ldap/slapd.d/` | `/mnt/backup/ldap/` |
| **Base LDAP** | Export `slapcat` | `/mnt/backup/ldap/backup.ldif` |
| **Config FreeRADIUS** | `/etc/freeradius/3.0/` | `/mnt/backup/radius/` |
| **Config DHCP** | `/etc/dhcp/dhcpd.conf` | Git repo + `/mnt/backup/dhcp/` |
| **Zones DNS** | `/etc/bind/` | `/mnt/backup/dns/` |
| **VMs KVM (images)** | `/var/lib/libvirt/images/` | `/mnt/backup/vms/` |
| **Partages Samba** | `/srv/samba/partages/` | `/mnt/backup/samba/` |
| **Logs système** | `/var/log/` | Centralisé Zabbix |

---

## 7. Planning et Maintenance

### 7.1 Tests Restauration

| Fréquence | Service testé | Responsable | Durée |
|-----------|---------------|-------------|-------|
| **Mensuel** | 1 VM KVM (rotation) | Yan | 1h |
| **Trimestriel** | OpenLDAP (env test) | Yan | 2h |
| **Annuel** | Sinistre grandeur nature | Yan + Direction | 1 jour |

### 7.2 Mise à Jour PRA

- **Déclencheurs** : Changement infra, ajout service, échec test
- **Fréquence minimale** : Révision annuelle
- **Validation** : Direction + responsable technique

---

## 8. Contacts et Responsabilités

| Rôle | Nom | Contact | Responsabilités |
|------|-----|---------|-----------------|
| **Responsable technique** | Yan | yan@iris-nice.fr | Décision, exécution restauration |
| **Direction** | - | direction@iris-nice.fr | Validation, communication |
| **Support OS Linux** | Canonical/Debian | - | Escalade bugs critiques |
| **Fournisseur serveur** | Dell/HP | Hotline | Panne matérielle |

---

## 9. Indicateurs Performance

| KPI | Objectif | Mesure |
|-----|----------|--------|
| **Taux succès tests** | 100% | Nb tests OK / Total tests |
| **Respect RTO** | 100% | Services restaurés ≤ RTO |
| **Respect RPO** | ≥ 95% | Perte données ≤ RPO |
| **Disponibilité annuelle** | ≥ 99% | Uptime monitoring Zabbix |

---

## Sources et Références

- **ANSSI** : Guide PRA/PCA (2018), Sécurité Serveurs Linux (2022)
- **ISO 22301:2019** : Continuité d'activité
- **ITIL v4** : Service Continuity Management
- **OpenLDAP** : Administrator's Guide v2.6
- **KVM/libvirt** : Virtualization Deployment and Admin Guide
- **FreeRADIUS** : Documentation officielle v3.0
- **Ubuntu Server** : Backup and Recovery Guide

---

**Validation :**
- [ ] Responsable technique (Yan)
- [ ] Direction École IRIS
- [ ] Étudiant (Rémi) — Producteur

**Historique versions :**
- v2.0 (07/04/2026) : Refonte complète infrastructure Linux (Rémi)
- v1.0 (07/04/2026) : Version initiale Windows AD (obsolète)
