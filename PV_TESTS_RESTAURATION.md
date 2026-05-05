# Procès-Verbaux Tests Restauration PRA
## École IRIS Nice — Infrastructure Linux

**Version :** 2.0 (Linux)  
**Objectif :** Validation procédures PRA par tests réels  
**Fréquence :** Mensuel (VMs), Trimestriel (LDAP), Annuel (sinistre total)

---

## TABLE DES MATIÈRES

0. [Lecture recommandée (jury BTS)](#0-lecture-recommandée-jury-bts)
1. [Calendrier Tests Planifiés](#1-calendrier-tests-planifiés)
2. [Template PV Test Restauration](#2-template-pv-test-restauration)
3. [PV Test #1 : Restauration VM KVM (vm-test-restore)](#3-pv-test-1--restauration-vm-kvm)
4. [PV Test #2 : Restauration OpenLDAP (Serveur Test)](#4-pv-test-2--restauration-openldap)
5. [PV Test #3 : Test Sinistre Total (VM Cloud)](#5-pv-test-3--test-sinistre-total-vm-cloud)
6. [Suivi Tests et KPI](#6-suivi-tests-et-kpi)
7. [Archivage PV](#7-archivage-pv)
8. [Sources et traçabilité](#8-sources-et-traçabilité)

---

## 0. Lecture recommandée (jury BTS)

Pour démontrer la validité du PRA rapidement :

1. Lire le résumé du test VM (section 3).
2. Lire le PV OpenLDAP (section 4).
3. Lire le tableau de suivi KPI (section 6.1 et 6.2).
4. Vérifier les signatures et l’archivage (section 7).

---

## 1. Calendrier Tests Planifiés

### 1.1 Planning Annuel

| Mois | Type Test | Service Concerné | Durée | Responsable |
|------|-----------|------------------|-------|-------------|
| **Janvier** | Mensuel VM | 1 VM étudiant (vm-test-restore) | 1h | Yan |
| **Février** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Mars** | Mensuel VM + **Trimestriel LDAP** | VM + OpenLDAP serveur test | 3h | Yan |
| **Avril** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Mai** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Juin** | Mensuel VM + **Trimestriel LDAP** + **Annuel Cloud** | VM + LDAP + Sinistre total | 8h | Yan + ESN |
| **Juillet** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Août** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Septembre** | Mensuel VM + **Trimestriel LDAP** | VM + OpenLDAP | 3h | Yan |
| **Octobre** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Novembre** | Mensuel VM | 1 VM étudiant | 1h | Yan |
| **Décembre** | Mensuel VM + **Trimestriel LDAP** | VM + OpenLDAP | 3h | Yan |

### 1.2 Suivi des tests (manuel)

Le suivi des échéances est fait manuellement dans ce document et dans les PV associés.

---

## 2. Template PV Test Restauration

### 2.1 Structure PV

```markdown
# PV TEST RESTAURATION PRA — [NOM SERVICE]

**Date test :** JJ/MM/AAAA  
**Heure début :** HH:MM  
**Heure fin :** HH:MM  
**Durée totale :** XX min  

**Service testé :** [OpenLDAP / VM KVM / FreeRADIUS / Autre]  
**Procédure appliquée :** `PROCEDURE_EXECUTABLE_RESTORE_XXX.md` (version X.X)  

**Participants :**
- Responsable technique : Yan
- Observateur : [Nom si applicable]

---

## Objectif Test

[Décrire ce qui est testé : restauration complète LDAP, rollback snapshot VM, etc.]

---

## Déroulement

### Phase 1 : Préparation (XX min)

- [ ] Backup valide identifié : `/chemin/vers/backup`
- [ ] Serveur/VM test préparé
- [ ] Communication équipe (test en cours, interruption temporaire)

**Observations :** [Notes éventuelles]

### Phase 2 : Exécution Restauration (XX min)

**Étapes réalisées :**

1. Arrêt service [HH:MM] →  OK /  PROBLÈME
2. Suppression base corrompue [HH:MM] →  OK /  PROBLÈME
3. Import backup [HH:MM] →  OK /  PROBLÈME
4. Redémarrage service [HH:MM] →  OK /  PROBLÈME

**Commandes exécutées :**

```bash
# Copier commandes réellement tapées
sudo systemctl stop XXX
...
```

**Erreurs rencontrées :**  
[Si aucune : "Aucune erreur"]  
[Si erreurs : Décrire + solution appliquée]

### Phase 3 : Validation (XX min)

**Tests fonctionnels :**

- [ ] Test 1 : [Description test] →  OK /  FAIL
- [ ] Test 2 : [Description test] →  OK /  FAIL
- [ ] Test 3 : [Description test] →  OK /  FAIL

**Captures logs :**

```
[Copier sorties commandes validation]
```

---

## Résultats

| Critère | Objectif | Résultat | Statut |
|---------|----------|----------|--------|
| **RTO respecté** | ≤ Xh | XX min |  OK /  FAIL |
| **Intégrité données** | 100% | XX% |  OK /  FAIL |
| **Services dépendants OK** | Tous | XX/XX |  OK /  FAIL |

**Synthèse :**  TEST VALIDÉ /  VALIDÉ AVEC RÉSERVES /  ÉCHEC

---

## Actions Correctives

[Si problèmes détectés :]

| # | Problème | Impact | Action Corrective | Responsable | Échéance |
|---|----------|--------|-------------------|-------------|----------|
| 1 | [Description] | [Haute/Moyenne/Faible] | [Solution] | Yan | JJ/MM/AAAA |

[Si aucun problème : "Aucune action corrective nécessaire"]

---

## Améliorations Procédure

[Suggestions pour améliorer documentation/procédure :]

- [ ] Ajouter étape X dans procédure
- [ ] Clarifier commande Y (ambiguë)
- [ ] Mettre à jour durée estimée (réel : XX min vs doc : YY min)

---

## Signatures

| Rôle | Nom | Date | Signature |
|------|-----|------|-----------|
| Responsable test | Yan | JJ/MM/AAAA | __________ |
| Validateur | [Direction] | JJ/MM/AAAA | __________ |

---

**PV conservé 5 ans (conformité ISO 22301)**
```

---

## 3. PV Test #1 : Restauration VM KVM

**Voir fichier dédié :** `PV-Test-VM-20260407-RBEARS.md`

**Résumé rapide :**
- **Durée :** 16 secondes (vs RTO 4h = 99.89% sous objectif)
- **Méthode :** Backup qcow2 (copie disque + import XML)
- **Résultat :**  **VALIDÉ** — Aucune erreur, restauration parfaite
- **Observations :** Procédure ultra-rapide pour VM test (684 MB). Production (20-50 GB) : estimer 5-8 min.

---

## 4. PV Test #2 : Restauration OpenLDAP

# PV TEST RESTAURATION PRA — OpenLDAP

**Date test :** 07/04/2026  
**Heure début :** 22h54  
**Heure fin :** 23h11  
**Durée totale :** **17 minutes**  

**Service testé :** OpenLDAP (slapd) — Annuaire central  
**Procédure appliquée :** `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md` v2.0  

**Participants :**
- Responsable test : Rémi BEARS (étudiant BTS SIO SISR)
- Environnement : VM test Debian 13 (VirtualBox)

---

## Objectif Test

Valider restauration complète OpenLDAP depuis backup LDIF automatisé.  
**Environnement test :** VM Debian 13 dédiée tests PRA (`pra-test`), environnement isolé.

**Scénario simulé :** Corruption totale base LDAP (`rm -rf /var/lib/ldap/*`) simulant défaillance disque ou erreur administrative.

---

## Déroulement

### Phase 1 : Préparation (5 min — 22h49-22h54)

- [x] VM serveur test PRA démarrée (hostname: pra-test)
- [x] OpenLDAP installé et configuré (domaine iris-nice.local)
- [x] Backup LDIF identifié : `/mnt/backup/ldap/backup_20260407_215400.ldif`
- [x] Base LDAP test peuplée (3 utilisateurs test + 2 OUs)
- [x] Corruption simulée : `sudo rm -rf /var/lib/ldap/*` + `sudo rm -rf /etc/ldap/slapd.d/*`

**Observations :**  
Backup automatique créé à 21h54, contient :
- Entrée root : `dc=iris-nice,dc=local`
- 2 OUs : `ou=users`, `ou=groups`
- 3 utilisateurs : `uid=etudiant1`, `uid=etudiant2`, `uid=etudiant3`

Taille backup : 2.1 KB (LDIF texte)

### Phase 2 : Exécution Restauration (17 min — 22h54-23h11)

**Étapes réalisées :**

1.  Arrêt slapd [22h54] → `sudo systemctl stop slapd` — OK
2.  Purge complète slapd [22h55] → `sudo apt purge -y slapd` — OK
3.  Suppression données résiduelles [22h56] → `sudo rm -rf /var/lib/ldap /etc/ldap` — OK
4.  Réinstallation slapd [22h57] → `sudo apt install -y slapd ldap-utils` — OK (password admin défini)
5.  Reconfiguration slapd [22h59] → `sudo dpkg-reconfigure slapd` — OK
   - Domain: iris-nice.local
   - Org: École IRIS Nice
   - Backend: MDB
6.  Vidage base post-reconfigure [23h04] → `sudo rm -rf /var/lib/ldap/*` — OK (étape cruciale)
7.  Import LDIF avec option `-c` [23h05] → `sudo slapadd -F /etc/ldap/slapd.d -n 1 -c -l $BACKUP_LDAP` — OK avec erreur attendue
8.  Correction permissions [23h09] → `sudo chown -R openldap:openldap /var/lib/ldap /etc/ldap/slapd.d` — OK
9.  Redémarrage slapd [23h10] → `sudo systemctl start slapd` — OK (active running)

**Commandes exécutées (exactes) :**

```bash
# 22h54
sudo systemctl stop slapd

# 22h55-56
sudo apt purge -y slapd
sudo rm -rf /var/lib/ldap /etc/ldap

# 22h57
sudo apt install -y slapd ldap-utils

# 22h59-23h04
sudo dpkg-reconfigure slapd
# Réponses : NO / iris-nice.local / École IRIS Nice / [password] / MDB / NO / YES

# 23h04 (CRUCIAL)
sudo systemctl stop slapd
sudo rm -rf /var/lib/ldap/*

# 23h05
BACKUP_LDAP=/mnt/backup/ldap/backup_20260407_215400.ldif
sudo slapadd -F /etc/ldap/slapd.d -n 1 -c -l $BACKUP_LDAP

# 23h09
sudo chown -R openldap:openldap /var/lib/ldap /etc/ldap/slapd.d

# 23h10
sudo systemctl start slapd
sudo systemctl status slapd
```

**Erreurs rencontrées :**

-  **Erreur attendue (NORMALE)** : `mdb_put failed: MDB_KEYEXIST: Key/data pair already exists (-30799) "dc=iris-nice,dc=local"`
  - **Cause** : dpkg-reconfigure crée l'entrée root `dc=iris-nice,dc=local`, slapadd tente de la réimporter
  - **Solution** : Option `-c` (continue on error) ignore l'erreur et continue avec les autres entrées
  - **Impact** : Aucun — Base complète restaurée avec succès 

-  **Première tentative échouée (22h54-22h59)** : Oubli de vider `/var/lib/ldap/*` après dpkg-reconfigure
  - Erreur : Toutes les entrées rejetées (KEYEXIST)
  - Résolution : Ajout étape `sudo rm -rf /var/lib/ldap/*` après dpkg-reconfigure (ligne 6 ci-dessus)

### Phase 3 : Validation (5 min — 23h11-23h16)

**Tests fonctionnels :**

- [x] Test 1 : `ldapsearch` utilisateurs →  **OK** (3 utilisateurs affichés : etudiant1, etudiant2, etudiant3)
- [x] Test 2 : Comptage entrées totales →  **OK** (8 entrées : 1 root + 2 OUs + 3 users + 2 attributs supplémentaires)
- [x] Test 3 : Authentification admin →  **OK** (`ldapwhoami` retourne `dn:cn=admin,dc=iris-nice,dc=local`)
- [x] Test 4 : Service slapd actif →  **OK** (`systemctl status slapd` = "active (running)")
- [x] Test 5 : Structure OUs restaurée →  **OK** (`ou=users` et `ou=groups` présentes)

**Captures logs :**

```bash
# Test 1 : Utilisateurs restaurés
remss@pra-test:~$ ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)" uid cn
dn: uid=etudiant1,ou=users,dc=iris-nice,dc=local
uid: etudiant1
cn: Étudiant Un

dn: uid=etudiant2,ou=users,dc=iris-nice,dc=local
uid: etudiant2
cn: Étudiant Deux

dn: uid=etudiant3,ou=users,dc=iris-nice,dc=local
uid: etudiant3
cn: Étudiant Trois

# Test 3 : Auth admin
remss@pra-test:~$ ldapwhoami -x -D "cn=admin,dc=iris-nice,dc=local" -W
Enter LDAP Password: 
dn:cn=admin,dc=iris-nice,dc=local

# Test 4 : Service actif
remss@pra-test:~$ sudo systemctl status slapd
● slapd.service - OpenLDAP Server Daemon
     Loaded: loaded (/usr/lib/systemd/system/slapd.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-04-08 01:11:14 CEST; 5min ago
   Main PID: 2553 (slapd)
      Tasks: 3 (limit: 3093)
     Memory: 3.1M (peak: 3.5M)
```

---

## Résultats

| Critère | Objectif | Résultat | Statut |
|---------|----------|----------|--------|
| **RTO respecté** | ≤ 2h (120 min) | **17 min** |  OK (92% sous objectif) |
| **RPO respecté** | ≤ 4h | Backup J (21h54) |  OK (perte < 1h données) |
| **Intégrité données** | 100% utilisateurs | 3/3 restaurés |  OK |
| **Structure LDAP** | OUs + entrée root | Complète |  OK |
| **Authentification admin** | Fonctionnelle | OK |  OK |
| **Service opérationnel** | slapd running | Active |  OK |

**Synthèse :**  **TEST VALIDÉ**

Restauration OpenLDAP fonctionnelle et **8.5x plus rapide** que RTO objectif (17 min vs 120 min).  
Procédure opérationnelle après ajustement (vidage base post-dpkg-reconfigure).

---

## Actions Correctives

- [x] **CRITIQUE** : Ajouter étape explicite `sudo rm -rf /var/lib/ldap/*` **APRÈS** dpkg-reconfigure dans procédure
- [x] Documenter erreur `MDB_KEYEXIST` comme **NORMALE** avec option `-c`
- [x] Mettre à jour `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md` avec option `-c` obligatoire

---

## Améliorations Procédure

### Modifications Apportées au Guide

1. **Ajout option `-c` à slapadd** (ligne critique) :
   ```bash
   sudo slapadd -F /etc/ldap/slapd.d -n 1 -c -l $BACKUP_LDAP
   ```

2. **Ajout étape 6 (vidage post-reconfigure)** :
   ```bash
   sudo systemctl stop slapd
   sudo rm -rf /var/lib/ldap/*
   ```

3. **Documentation erreur MDB_KEYEXIST** :
   - Ajout section "Note Importante" dans guide
   - Explication : dpkg-reconfigure crée root → slapadd détecte doublon → option `-c` ignore et continue
   - Statut : Comportement attendu, pas un échec 

### Durée Procédure Réaliste

- **Documentation initiale** : "30-45 min"
- **Durée réelle observée** : **17 min** (avec troubleshooting initial)
- **Durée estimée après maîtrise** : **10-15 min**
- **Recommandation** : Mettre à jour doc → "15-20 min (procédure maîtrisée)"

---

## Observations Techniques

### Points Positifs

-  Backup LDIF texte (2.1 KB) = Format portable, lisible, standard
-  Aucune dépendance externe (pas de réseau requis pour restauration)
-  Procédure linéaire, 9 étapes claires
-  Commandes bash scriptables → Automatisation possible

### Points d'Attention

-  **Étape non-intuitive** : Vider base APRÈS dpkg-reconfigure (facile à oublier)
-  Erreur `MDB_KEYEXIST` peut alarmer opérateur non averti → Documentation cruciale
-  Requiert password admin LDAP (à stocker de façon sécurisée : coffre-fort Keepass)

### Environnement Test

- OS : Debian 13 "Trixie" (testing)
- OpenLDAP : slapd 2.6.10+dfsg-1
- Backend : MDB (LMDB)
- Virtualisation : VirtualBox 7.0 (VM 4 GB RAM, 2 vCPU)

---

## Recommandations Production

### Avant Déploiement Procédure en Production

1. **Former responsable technique** :
   - Session formation 1h sur procédure complète
   - Insister sur étape 6 (vidage post-reconfigure)
   - Explication erreur MDB_KEYEXIST (éviter panique)

2. **Tester procédure 2ème fois** :
   - Refaire test dans 1 mois (validation reproductibilité)
   - Chronométrer sans troubleshooting initial
   - Valider durée < 15 min

3. **Automatiser sauvegarde password admin** :
   - Documenter emplacement coffre-fort Keepass
   - Ajouter procédure récupération password dans PRA

4. **Intégrer supervision** :
   - Alerte si backup LDIF > 4h (RPO dépassé)
   - Notification échec script backup-ldap.sh

### Tests Périodiques Recommandés

- **Fréquence** : Trimestrielle (4x/an)
- **Environnement** : VM test dédiée (pas production)
- **Durée** : 30 min (préparation + test + doc)
- **Responsable** : Yan (responsable technique IRIS Nice)

---

## Signatures

| Rôle | Nom | Date | Signature |
|------|-----|------|-----------|
| Responsable test | Rémi BEARS | 07/04/2026 | _R. BEARS_ |
| Validateur procédure | Yan (Resp. Technique) | ___/___/2026 | __________ |
| Direction IRIS Nice | | ___/___/2026 | __________ |

---

**PV conservé 5 ans — Conformité ISO 22301 clause 8.6**  
**Fichier :** `PV-Test-LDAP-20260407-RBEARS.md`

---

## 5. PV Test #3 : Test Sinistre Total (VM Cloud)

### Template à compléter (non exécuté à date)

```markdown
# PV TEST RESTAURATION PRA — Sinistre Total (VM Cloud)

**Statut :** TEMPLATE NON EXÉCUTÉ  
**Date test :** ___/___/______  
**Heure début :** ___:___  
**Heure fin :** ___:___  
**Durée totale :** ___

**Service testé :** Infrastructure complète (OpenLDAP, FreeRADIUS, DHCP, DNS, VMs)  
**Procédure appliquée :** `PRA_COMPLET.md` — Scénario 5 (Sinistre Total)

## Préparation
- [ ] Backup externalisé disponible et vérifié
- [ ] Environnement cloud provisionné
- [ ] Accès SSH validé

## Exécution
- [ ] DNS restauré
- [ ] DHCP restauré
- [ ] OpenLDAP restauré
- [ ] FreeRADIUS restauré
- [ ] VMs restaurées

## Validation
- [ ] DNS OK
- [ ] DHCP OK
- [ ] LDAP OK
- [ ] RADIUS OK
- [ ] VMs OK

## Résultats
| Critère | Objectif | Résultat | Statut |
|---------|----------|----------|--------|
| RTO respecté | ≤ 72h | ___ | ___ |
| Intégrité données | 100% | ___ | ___ |
| Services critiques | LDAP/RADIUS/DNS/DHCP | ___ | ___ |

## Signatures
| Rôle | Nom | Date | Signature |
|------|-----|------|-----------|
| Responsable test | Yan | ___/___/______ | __________ |
| Direction IRIS | [Nom] | ___/___/______ | __________ |
```

---

## 6. Suivi Tests et KPI

### 6.1 Tableau Suivi Tests

| Date | Type | Service | Durée | RTO Objectif | Statut | PV |
|------|------|---------|-------|--------------|--------|----|
| 07/04/2026 | Mensuel | VM KVM | 16 sec | 4h |  OK | `PV-Test-VM-20260407-RBEARS.md` |
| 07/04/2026 | Trimestriel | OpenLDAP | 17 min | 2h |  OK | Section 4 de `PV_TESTS_RESTAURATION.md` |
| 01/05/2026 | Mensuel | VM KVM | — | 4h |  Planifié | — |
| 01/06/2026 | Mensuel + Trimestriel + Annuel | VM + LDAP + Sinistre total cloud | — | 4h / 2h / 72h |  Planifié | — |

### 6.2 KPI Performance PRA

**Indicateurs calculés mensuellement :**

| KPI | Formule | Objectif | Résultat à date (07/04/2026) |
|-----|---------|----------|-----------------------------|
| **Taux respect RTO** | Nb tests durée ≤ RTO / Total tests | ≥ 95% | 100% (2/2) |
| **Taux succès tests** | Nb tests OK / Total tests | 100% | 100% (2/2) |
| **Durée moyenne restauration VM** | Moyenne durées tests VM | ≤ 1h | 16 sec |
| **Taux couverture services** | Services testés / Services critiques | 100% annuel | 50% (2/4) |

### 6.3 Graphique Évolution RTO (Exemple)

```
Durée Restauration VM KVM (min)
│
60├──────────────────────────────────
  │
50├─────────●──────────────────────── Objectif RTO : 240 min (4h)
  │         │
40├─────────┤
  │         │
30├─────────┤
  │         │
20├─────────┤
  │         │
10├─────────┤
  │         │
 0└─────────┴─────────────────────────
   Jan     Fév    Mar    Avr    Mai

Légende : ● = Tests réalisés (VM : 16 sec, LDAP : 17 min)
```

**Analyse :** RTO largement respectés sur les 2 tests locaux (VM et LDAP). Prochaine étape : valider sur environnement proche production.

---

## 7. Archivage PV

### 7.1 Emplacement Stockage

```
/mnt/backup/pra-pv/
├── 2026/
│   ├── 01-janvier/
│   │   └── PV-2026-01-15-VM-KVM.pdf
│   ├── 02-fevrier/
│   ├── 03-mars/
│   └── ...
├── 2027/
└── ...
```

### 7.2 Durée Conservation

**Conformité ISO 22301 clause 8.6 :** PV tests conservés **5 ans minimum**.

**Backup PV :** Inclus dans backup cloud S3 (doublon sécurisé).

---

## VALIDATION CALENDRIER

- [ ] Calendrier tests validé par direction
- [ ] Suivi manuel des échéances formalisé
- [ ] Budget tests alloué (100€/an cloud + 20h/an Yan)
- [ ] ESN partenaire informée test annuel juin

**Responsable suivi :** Yan  
**Révision calendrier :** Annuelle (janvier)

---

## 8. Sources et traçabilité

### Sources internes

- `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md`
- `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`
- `PV-Test-VM-20260407-RBEARS.md`
- `PRA_COMPLET.md`
- `ansible/playbook_pra_tests.yml`
- `ansible/templates/pv_test_local.md.j2`
- `scripts/run_pra_ansible_tests.sh`

### Référentiels cités

- ISO 22301 (clause 8.6)

---

**Document vivant — Mise à jour après chaque test**

