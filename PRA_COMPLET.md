# Plan de Reprise d'Activité (PRA) — École IRIS Nice
## Version opérationnelle détaillée et alignée avec le dépôt

**Version :** 3.1  
**Date :** 05/05/2026  
**Auteur :** Rémi BEARS — BTS SIO SISR  
**Statut :** Référence opérationnelle

---

## Table des matières

1. [Objet du PRA](#1-objet-du-pra)  
2. [Périmètre et hypothèses](#2-périmètre-et-hypothèses)  
3. [Architecture et services critiques](#3-architecture-et-services-critiques)  
4. [Objectifs RPO/RTO et priorités](#4-objectifs-rporto-et-priorités)  
5. [Rôles, responsabilités et escalade](#5-rôles-responsabilités-et-escalade)  
6. [Scripts validés et conformité dépôt](#6-scripts-validés-et-conformité-dépôt)  
7. [Déclenchement du PRA](#7-déclenchement-du-pra)  
8. [Procédures de reprise par service](#8-procédures-de-reprise-par-service)  
9. [Scénarios d’incident retenus](#9-scénarios-dincident-retenus)  
10. [Plan de tests PRA](#10-plan-de-tests-pra)  
11. [Preuves, PV et traçabilité](#11-preuves-pv-et-traçabilité)  
12. [Critères d’acceptation](#12-critères-dacceptation)  
13. [Limites actuelles et améliorations prévues](#13-limites-actuelles-et-améliorations-prévues)  
14. [Documents liés](#14-documents-liés)  
15. [Sources](#15-sources)

---

## 1. Objet du PRA

Ce document décrit la stratégie de reprise d’activité de l’infrastructure Linux IRIS Nice sur le périmètre présenté en soutenance BTS.

Le PRA a trois objectifs :

1. Rétablir rapidement les services critiques en cas d’incident majeur.
2. Limiter la perte de données conformément aux objectifs RPO.
3. Garantir une exécution reproductible par une personne tierce via scripts et procédures documentées.

---

## 2. Périmètre et hypothèses

### 2.1 Services couverts

- OpenLDAP
- VM KVM
- FreeRADIUS
- DNS Bind9
- DHCP ISC

### 2.2 Architecture de continuité

- SRV-PRA1 (primaire) : `192.168.99.100`
- SRV-PRA2 (secondaire) : `192.168.99.200`

### 2.3 Hypothèses de fonctionnement

- Les deux nœuds sont joignables sur le réseau management.
- Les sauvegardes sont disponibles et lisibles.
- Les scripts du dépôt sont utilisés en priorité.
- L’activation PRA est pilotée par N1 (Responsable technique).

---

## 3. Architecture et services critiques

### 3.1 Principe de fonctionnement

En mode nominal, SRV-PRA1 héberge les services actifs.  
SRV-PRA2 est maintenu prêt pour reprise (bascule).

En mode incident, la priorité est :

1. Restaurer l’authentification (OpenLDAP, FreeRADIUS).
2. Restaurer les VM critiques pédagogiques.
3. Restaurer les services réseau de support (DNS, DHCP).

### 3.2 Dépendances principales

- FreeRADIUS dépend de l’annuaire LDAP.
- Les VM peuvent dépendre de DNS/DHCP pour fonctionnement nominal.
- Les tests de connectivité et d’accès valident la chaîne complète.

---

## 4. Objectifs RPO/RTO et priorités

| Service | Priorité | RPO cible | RTO cible | Justification |
|---------|----------|-----------|-----------|---------------|
| OpenLDAP | P1 | 4h | 2h | Authentification centrale |
| VM KVM | P1 | 24h | 4h | Continuité pédagogique |
| FreeRADIUS | P1 | 24h | 2h | Accès réseau utilisateurs |
| DNS Bind9 | P2 | 7j | 1h | Résolution noms |
| DHCP ISC | P2 | 7j | 1h | Attribution IP |

---

## 5. Rôles, responsabilités et escalade

| Niveau | Rôle | Responsable | Délai d’action |
|--------|------|-------------|----------------|
| N1 | Détection, diagnostic, exécution PRA | Yan | Immédiat |
| N2 | Validation métier, communication | Direction IRIS Nice | 30 min |
| N3 | Escalade expertise (si blocage) | Support externe | 2h |

### 5.1 Règle d’escalade

Escalade N3 déclenchée si :

- impossibilité de restaurer un service P1 dans la moitié du RTO,
- corruption des sauvegardes de référence,
- incident simultané sur les deux nœuds.

---

## 6. Scripts validés et conformité dépôt

### 6.1 Scripts présents et utilisables

- `scripts/run_pra_ansible_tests.sh`
- `scripts/restore_pra_services.sh`
- `scripts/run_pra_ha_setup.sh`
- `scripts/run_pra_ha_failover_test.sh`
- `scripts/run_pra_local_tests.sh` (wrapper)

### 6.2 Matrice de correspondance

| Besoin opérationnel | Script | Statut |
|---------------------|--------|--------|
| Test PRA local VM + LDAP + PV | `run_pra_ansible_tests.sh` | Disponible |
| Restauration ciblée `vm` / `ldap` / `all` | `restore_pra_services.sh` | Disponible |
| Mise en place HA 2 nœuds | `run_pra_ha_setup.sh` | Disponible |
| Test de bascule primaire/secondaire | `run_pra_ha_failover_test.sh` | Disponible |
| Compatibilité ancien flux local | `run_pra_local_tests.sh` | Disponible |

### 6.3 Consigne

Les procédures du PRA doivent référencer uniquement ces scripts.  
Tout script non présent dans le dépôt n’est pas retenu dans l’exécution officielle.

---

## 7. Déclenchement du PRA

### 7.1 Conditions de déclenchement

Activation PRA si au moins un critère :

1. Service P1 indisponible au-delà de 10 minutes.
2. Suppression/corruption d’une VM critique.
3. Perte du nœud primaire.
4. Échec de redémarrage standard après diagnostic initial.

### 7.2 Processus de déclenchement

1. N1 qualifie l’incident.
2. N1 ouvre une fiche d’incident (horodatage, impact, périmètre).
3. N1 décide activation PRA.
4. N2 est informé.
5. Exécution du runbook de reprise.

---

## 8. Procédures de reprise par service

## 8.1 OpenLDAP (P1)

**Référence détaillée :** `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`

### Objectif

Rétablir l’annuaire et valider l’authentification.

### Étapes minimales

1. Arrêter `slapd`.
2. Restaurer depuis LDIF valide.
3. Corriger permissions.
4. Redémarrer `slapd`.
5. Tester (`ldapsearch`, `ldapwhoami`).

### Validation

- `systemctl is-active slapd` = `active`
- Entrées LDAP attendues accessibles

## 8.2 VM KVM (P1)

**Référence détaillée :** `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md`

### Objectif

Restaurer une VM à partir des backups `.qcow2` + `.xml`.

### Étapes minimales

1. Arrêter/retirer la VM impactée.
2. Restaurer `.qcow2`.
3. Réimporter `.xml`.
4. Démarrer VM.
5. Vérifier état et accès.

### Validation

- VM visible dans `virsh list --all`
- VM `running`

## 8.3 FreeRADIUS (P1)

### Objectif

Rétablir le service d’authentification réseau.

### Étapes minimales

1. Arrêter `freeradius`.
2. Restaurer la configuration.
3. Redémarrer.
4. Tester via `radtest`.

### Validation

- Service actif
- Réponse d’authentification conforme

## 8.4 DNS Bind9 (P2)

### Étapes minimales

1. Restaurer la configuration DNS.
2. Redémarrer `named`.
3. Vérifier résolution (`dig`, `nslookup`).

## 8.5 DHCP ISC (P2)

### Étapes minimales

1. Restaurer `dhcpd.conf`.
2. Redémarrer `isc-dhcp-server`.
3. Vérifier baux et logs.

---

## 9. Scénarios d’incident retenus

### 9.1 Corruption LDAP

- Symptôme : authentification KO.
- Action : runbook LDAP.
- Fin : authentification validée.

### 9.2 Suppression accidentelle VM

- Symptôme : VM absente/libvirt KO.
- Action : restauration VM.
- Fin : VM bootée et testée.

### 9.3 Panne du primaire

- Symptôme : SRV-PRA1 indisponible.
- Action : bascule vers SRV-PRA2.
- Fin : services critiques joignables.

### 9.4 Échec de bascule

- Symptôme : VIP non reprise.
- Action : diagnostic keepalived, revalidation de configuration, escalade N3 si dépassement.

---

## 10. Plan de tests PRA

### 10.1 Campagnes prévues

| Fréquence | Test | Cible |
|-----------|------|-------|
| Mensuel | Restauration VM | VM KVM |
| Trimestriel | Restauration annuaire | OpenLDAP |
| Trimestriel | Test bascule | SRV-PRA1/SRV-PRA2 |

### 10.2 Critères minimum d’un test valide

1. Horodatage début/fin.
2. Commandes exécutées.
3. Résultat attendu vs observé.
4. Conclusion (validé / à corriger).
5. Signature de validation.

---

## 11. Preuves, PV et traçabilité

### 11.1 Références PV

- `PV_TESTS_RESTAURATION.md`
- `PV-Test-VM-20260407-RBEARS.md`

### 11.2 Règle documentaire

Chaque exécution de test PRA ou de bascule produit un PV archivé.  
Le PV doit permettre à un tiers de reproduire le test.

---

## 12. Critères d’acceptation

Le PRA est accepté si :

1. Les scripts du dépôt couvrent les besoins de reprise.
2. Les services P1 sont restaurables dans les objectifs RTO/RPO.
3. La bascule primaire/secondaire est démontrée.
4. Les preuves de test sont complètes et exploitables.

---

## 13. Limites actuelles et améliorations prévues

### 13.1 Limites

- Dépendance à la qualité des sauvegardes existantes.
- Validation encore limitée à des campagnes locales.
- Nécessité de formaliser davantage le failback standardisé.

### 13.2 Améliorations prévues

1. Renforcer la réplication LDAP inter-nœuds.
2. Étendre les scénarios de tests automatiques.
3. Ajouter un PV standard dédié aux tests de bascule HA.
4. Industrialiser la revue périodique des RPO/RTO.

---

## 14. Documents liés

1. `NOTE_DE_CADRAGE_PRA.md`
2. `INVENTAIRE_ACTIFS_CRITIQUES.md`
3. `DEFINITION_RPO_RTO.md`
4. `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`
5. `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md`
6. `PV_TESTS_RESTAURATION.md`
7. `PV-Test-VM-20260407-RBEARS.md`

---

## 15. Sources

- ANSSI — Guides PRA/PCA
- ISO 22301
- Documentation OpenLDAP
- Documentation libvirt/KVM
- ITIL v4 (continuité de service)
