# DOCUMENTATION DE TEST - AUTOMATISATION PRA ANSIBLE

**Projet** : RP-02 Plan de Reprise d'Activité  
**Auteur** : Rémi BEARS (BTS SIO SISR)  
**Date** : 08/04/2026  
**Version** : 1.0  
**Objectif** : Valider le playbook Ansible avant mise en production

---

## 1. PRÉREQUIS TESTS

### 1.1 Environnement de test

| Élément | Valeur requise | Validation |
|---------|---------------|------------|
| OS | Debian 13 "Trixie" (testing) | `lsb_release -a` |
| Ansible | ≥ 2.14 | `ansible --version` |
| libvirt | ≥ 9.0 | `virsh --version` |
| OpenLDAP | ≥ 2.6 | `slapd -VV` |
| Postfix/SMTP | Installé | `systemctl status postfix` |
| Espace disque | >10 GB libre `/var` | `df -h /var` |

### 1.2 Données de test

```bash
# Créer VM de test
sudo virsh define /backup/vm-debian-test.xml

# Créer backup LDAP test (5 entrées minimum)
sudo slapcat -l /backup/openldap-backup.ldif
# Vérifier: doit contenir au moins dc=iris-nice,dc=local

# Vérifier taille fichiers
ls -lh /backup/vm-debian-test.*
ls -lh /backup/openldap-backup.ldif
```

---

## 2. PLAN DE TEST

### 2.1 Tests unitaires (par composant)

| ID | Composant | Test | Résultat attendu | Durée |
|----|-----------|------|------------------|-------|
| T01 | Préparation | Créer répertoires | Répertoires existents | 5s |
| T02 | Préparation | Vérifier backups | Aucune erreur | 5s |
| T03 | VM KVM | Restaurer VM | VM en état `running` | <60s |
| T04 | VM KVM | RTO VM | Durée <14400s (4h) | - |
| T05 | OpenLDAP | Arrêter slapd | Service stopped | 5s |
| T06 | OpenLDAP | Vider base LDAP | `/var/lib/ldap/` vide | 2s |
| T07 | OpenLDAP | slapadd -c | Restauration avec warnings MDB_KEYEXIST (NORMAL) | 10s |
| T08 | OpenLDAP | Démarrer slapd | Service running | 5s |
| T09 | OpenLDAP | Tester ldapsearch | ≥5 entrées retournées | 5s |
| T10 | OpenLDAP | RTO LDAP | Durée <7200s (2h) | - |
| T11 | PV | Générer PV | Fichier `.md` créé | 2s |
| T12 | Email | Notification succès | Email reçu `yan@iris-nice.fr` | 10s |
| T13 | Email | Notification échec | Email reçu avec "ÉCHEC" | 10s |
| T14 | Logs | JSON VM | Fichier valide JSON | 1s |
| T15 | Logs | JSON LDAP | Fichier valide JSON | 1s |

### 2.2 Tests d'intégration

| ID | Scénario | Résultat attendu |
|----|----------|------------------|
| I01 | Exécution complète playbook | Global status = SUCCESS |
| I02 | Exécution avec échec VM | Email "PARTIAL" envoyé |
| I03 | Exécution avec échec LDAP | Email "PARTIAL" envoyé |
| I04 | Exécution avec échecs VM+LDAP | Email "FAILED" envoyé |
| I05 | Ré-exécution playbook (idempotence) | Aucune erreur, même résultats |

### 2.3 Tests non-fonctionnels

| ID | Type | Test | Critère succès |
|----|------|------|----------------|
| NF01 | Performance | Durée totale playbook | <15 minutes |
| NF02 | Robustesse | Playbook sans backup VM | Échec gracieux + email |
| NF03 | Robustesse | Playbook sans backup LDAP | Échec gracieux + email |
| NF04 | Sécurité | Permissions fichiers logs | 750 (root:adm) |
| NF05 | Sécurité | Permissions PV | 644 (lisible tous) |
| NF06 | Archivage | Logs >90 jours | Compressés `.gz` |

---

## 3. PROCÉDURE DE TEST

### 3.1 TEST 01 : Préparation environnement

**Objectif** : Vérifier création répertoires et vérification backups

```bash
# Exécution
sudo ansible-playbook /etc/ansible/pra-tests.yml --tags preparation

# Validation
[ -d /var/log/pra-tests ] && echo "✅ Logs dir OK" || echo "❌ FAILED"
[ -d /var/pra/pv ] && echo "✅ PV dir OK" || echo "❌ FAILED"
[ -d /var/pra/temp ] && echo "✅ Temp dir OK" || echo "❌ FAILED"

# Résultat attendu
✅ Logs dir OK
✅ PV dir OK
✅ Temp dir OK
```

**Durée** : 5 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.2 TEST 02 : Restauration VM KVM

**Objectif** : Valider restauration VM complète

```bash
# Préparation : Détruire VM si existe
sudo virsh destroy vm-debian-test 2>/dev/null
sudo virsh undefine vm-debian-test 2>/dev/null

# Exécution
time sudo ansible-playbook /etc/ansible/pra-tests.yml --tags vm

# Validation
sudo virsh domstate vm-debian-test
# Attendu: running

# Vérifier durée
cat /var/log/pra-tests/vm-result-$(date +%Y-%m-%d).json | jq '.duration_seconds'
# Attendu: <60 secondes (VM test petite)

# Vérifier RTO
cat /var/log/pra-tests/vm-result-$(date +%Y-%m-%d).json | jq '.rto_respecte'
# Attendu: true
```

**Résultats attendus** :
- ✅ VM en état `running`
- ✅ Durée <60s (VM test)
- ✅ RTO respecté (true)
- ✅ Fichier JSON créé

**Durée** : <60 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.3 TEST 03 : Restauration OpenLDAP

**Objectif** : Valider restauration LDAP complète

```bash
# Préparation : Sauvegarder état actuel
sudo slapcat -l /tmp/ldap-backup-test.ldif

# Exécution
time sudo ansible-playbook /etc/ansible/pra-tests.yml --tags ldap

# Validation service
sudo systemctl status slapd | grep "active (running)"
# Attendu: active (running)

# Validation port
sudo netstat -tuln | grep :389
# Attendu: tcp 0.0.0.0:389 LISTEN

# Validation données
sudo ldapsearch -x -b "dc=iris-nice,dc=local" -LLL "(objectClass=*)" dn | grep -c "^dn:"
# Attendu: ≥5 entrées

# Vérifier durée
cat /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json | jq '.duration_seconds'
# Attendu: <300 secondes (5 min)

# Vérifier RTO
cat /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json | jq '.rto_respecte'
# Attendu: true
```

**Résultats attendus** :
- ✅ Service slapd `running`
- ✅ Port 389 accessible
- ✅ ≥5 entrées LDAP restaurées
- ✅ Durée <300s
- ✅ RTO respecté (true)

**Durée** : <5 minutes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.4 TEST 04 : Génération PV

**Objectif** : Valider génération PV depuis template Jinja2

```bash
# Exécution
sudo ansible-playbook /etc/ansible/pra-tests.yml --tags pv

# Validation fichier créé
PV_FILE="/var/pra/pv/PV-Test-PRA-$(date +%Y-%m-%d).md"
[ -f "$PV_FILE" ] && echo "✅ PV créé" || echo "❌ PV manquant"

# Vérifier contenu
grep "PROCÈS-VERBAL TEST PRA" "$PV_FILE" && echo "✅ Header OK"
grep "SUCCESS\|FAILED\|PARTIAL" "$PV_FILE" && echo "✅ Statut OK"
grep "RTO" "$PV_FILE" && echo "✅ RTO présent"
grep "ISO 22301" "$PV_FILE" && echo "✅ Conformité ISO"

# Vérifier taille (doit être >1 KB)
SIZE=$(stat -c%s "$PV_FILE")
[ $SIZE -gt 1024 ] && echo "✅ Taille OK ($SIZE bytes)" || echo "❌ Taille insuffisante"
```

**Résultats attendus** :
- ✅ Fichier PV créé
- ✅ Contenu valide (header, statuts, RTO, ISO)
- ✅ Taille >1 KB

**Durée** : 2 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.5 TEST 05 : Notification email succès

**Objectif** : Valider envoi email si tests SUCCESS

```bash
# Préparation : Vider mailbox
sudo rm /var/mail/yan 2>/dev/null

# Exécution playbook complet (doit réussir)
sudo ansible-playbook /etc/ansible/pra-tests.yml

# Validation email reçu
sudo tail -20 /var/log/mail.log | grep "Tests réussis"
# Attendu: ligne avec "Tests réussis"

# Vérifier contenu email
sudo grep "Tests PRA automatisés - SUCCÈS" /var/mail/yan
sudo grep "VM KVM: SUCCESS" /var/mail/yan
sudo grep "OpenLDAP: SUCCESS" /var/mail/yan
```

**Résultats attendus** :
- ✅ Email envoyé (log Postfix)
- ✅ Subject contient "réussis"
- ✅ Body contient statuts SUCCESS

**Durée** : 10 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.6 TEST 06 : Notification email échec

**Objectif** : Valider envoi email si tests FAILED

```bash
# Préparation : Simuler échec (renommer backup)
sudo mv /backup/vm-debian-test.xml /backup/vm-debian-test.xml.bak

# Exécution playbook (doit échouer sur VM)
sudo ansible-playbook /etc/ansible/pra-tests.yml

# Validation email reçu
sudo tail -20 /var/log/mail.log | grep "ÉCHEC"
# Attendu: ligne avec "ÉCHEC"

# Vérifier contenu email
sudo grep "Tests PRA automatisés - PARTIAL\|FAILED" /var/mail/yan
sudo grep "ACTION REQUISE" /var/mail/yan

# Restaurer backup
sudo mv /backup/vm-debian-test.xml.bak /backup/vm-debian-test.xml
```

**Résultats attendus** :
- ✅ Email envoyé (log Postfix)
- ✅ Subject contient "ÉCHEC"
- ✅ Body contient "ACTION REQUISE"

**Durée** : 10 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.7 TEST 07 : Idempotence Ansible

**Objectif** : Vérifier que rejouer playbook ne casse rien

```bash
# Exécution 1
sudo ansible-playbook /etc/ansible/pra-tests.yml > /tmp/run1.log 2>&1
RESULT1=$(grep "global_test_status" /tmp/run1.log)

# Exécution 2 (immédiate)
sudo ansible-playbook /etc/ansible/pra-tests.yml > /tmp/run2.log 2>&1
RESULT2=$(grep "global_test_status" /tmp/run2.log)

# Validation : même résultat
[ "$RESULT1" == "$RESULT2" ] && echo "✅ Idempotent" || echo "❌ Différence détectée"

# Pas d'erreurs fatales
grep -i "fatal\|error" /tmp/run2.log && echo "❌ Erreurs" || echo "✅ Aucune erreur"
```

**Résultats attendus** :
- ✅ Même statut global
- ✅ Aucune erreur fatale
- ✅ Logs similaires

**Durée** : 10 minutes (2 exécutions)  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.8 TEST 08 : Logs JSON valides

**Objectif** : Vérifier structure logs JSON

```bash
# Validation JSON VM
jq empty /var/log/pra-tests/vm-result-$(date +%Y-%m-%d).json && echo "✅ VM JSON valide" || echo "❌ VM JSON invalide"

# Validation JSON LDAP
jq empty /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json && echo "✅ LDAP JSON valide" || echo "❌ LDAP JSON invalide"

# Vérifier champs requis VM
jq -e '.timestamp, .test, .status, .duration_seconds, .rto_respecte' /var/log/pra-tests/vm-result-$(date +%Y-%m-%d).json && echo "✅ Champs VM OK"

# Vérifier champs requis LDAP
jq -e '.timestamp, .test, .status, .duration_seconds, .entries_restored' /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json && echo "✅ Champs LDAP OK"
```

**Résultats attendus** :
- ✅ JSON VM valide
- ✅ JSON LDAP valide
- ✅ Tous les champs requis présents

**Durée** : 5 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.9 TEST 09 : Permissions fichiers

**Objectif** : Valider sécurité permissions

```bash
# Vérifier permissions logs
stat -c "%a %U:%G" /var/log/pra-tests
# Attendu: 755 root:root

# Vérifier permissions PV
stat -c "%a" /var/pra/pv/PV-Test-PRA-$(date +%Y-%m-%d).md
# Attendu: 644

# Vérifier playbook sécurisé
stat -c "%a" /etc/ansible/pra-tests.yml
# Recommandé: 600 (lecture root seul)
```

**Résultats attendus** :
- ✅ `/var/log/pra-tests` : 755
- ✅ PV fichiers : 644
- ✅ Playbook : 600 (ou 644)

**Durée** : 5 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

### 3.10 TEST 10 : Archivage logs >90 jours

**Objectif** : Valider compression logs anciens

```bash
# Créer logs test anciens (simulation)
sudo touch -d "100 days ago" /var/log/pra-tests/old-test.log
sudo touch -d "100 days ago" /var/log/pra-tests/old-test.json

# Exécuter task archivage
sudo ansible-playbook /etc/ansible/pra-tests.yml --tags cleanup,archive

# Vérifier compression
ls -lh /var/log/pra-tests/old-test.log.gz && echo "✅ Log compressé"
ls -lh /var/log/pra-tests/old-test.json.gz && echo "✅ JSON compressé"

# Nettoyer
sudo rm /var/log/pra-tests/old-test.*
```

**Résultats attendus** :
- ✅ Fichiers `.log` anciens compressés en `.gz`
- ✅ Fichiers `.json` anciens compressés en `.gz`

**Durée** : 10 secondes  
**Statut** : ☐ PASS ☐ FAIL

---

## 4. TESTS CRON (PLANIFICATION)

### 4.1 TEST 11 : Syntaxe cron valide

```bash
# Vérifier fichier cron
cat /etc/cron.d/pra-tests

# Valider syntaxe (pas d'erreur syslog)
sudo grep pra-tests /var/log/syslog | grep -i error
# Attendu: aucune erreur

# Simuler exécution cron (dry-run)
sudo run-parts --test /etc/cron.d
```

**Résultat attendu** : Aucune erreur syntaxe

**Statut** : ☐ PASS ☐ FAIL

---

### 4.2 TEST 12 : Exécution cron manuelle

```bash
# Forcer exécution cron (hors planification)
sudo /usr/bin/ansible-playbook /etc/ansible/pra-tests.yml >> /var/log/pra-tests/cron.log 2>&1

# Vérifier log cron
tail -50 /var/log/pra-tests/cron.log

# Vérifier résultat dans syslog
sudo grep ansible /var/log/syslog | tail -10
```

**Résultat attendu** : Exécution sans erreur, logs créés

**Statut** : ☐ PASS ☐ FAIL

---

## 5. RÉSULTATS ATTENDUS GLOBAUX

### 5.1 Tableau récapitulatif

| Test | Composant | Résultat attendu | Durée max |
|------|-----------|------------------|-----------|
| T01 | Préparation | Répertoires créés | 5s |
| T02 | VM KVM | Restauration SUCCESS, RTO OK | 60s |
| T03 | OpenLDAP | Restauration SUCCESS, RTO OK | 300s |
| T04 | PV | Fichier `.md` généré | 2s |
| T05 | Email | Notification envoyée | 10s |
| T06 | Email | Alerte échec envoyée | 10s |
| T07 | Idempotence | Ré-exécution sans erreur | 600s |
| T08 | Logs JSON | Structure valide | 5s |
| T09 | Permissions | 755 logs, 644 PV | 5s |
| T10 | Archivage | Logs >90j compressés | 10s |

### 5.2 Critères de validation globale

**✅ VALIDATION SI** :
- Tous les tests unitaires PASS
- Tests intégration I01-I05 PASS
- Aucune erreur fatale Ansible
- PV généré conforme ISO 22301
- Email reçu (succès ou échec)

**❌ ÉCHEC SI** :
- 1 test unitaire FAIL
- Erreur fatale non gérée
- PV non généré
- Email non envoyé

---

## 6. CHECKLIST PRÉ-PRODUCTION

Avant de passer en production (cron mensuel) :

- ☐ Tous les tests unitaires PASS
- ☐ Tests intégration I01-I05 PASS
- ☐ Email reçu sur `yan@iris-nice.fr`
- ☐ PV conforme ISO 22301 validé
- ☐ Backups présents `/backup/`
- ☐ Cron configuré `/etc/cron.d/pra-tests`
- ☐ Postfix configuré et testé
- ☐ Ansible Vault configuré (si secrets)
- ☐ Permissions fichiers sécurisées
- ☐ Documentation technique validée
- ☐ Validation Yan (responsable technique)

---

## 7. RAPPORT DE TEST

### 7.1 Template rapport

```markdown
# RAPPORT TEST PLAYBOOK ANSIBLE PRA

**Date test** : _____________
**Testeur** : Rémi BEARS
**Version playbook** : 1.0
**Environnement** : Debian 13 Trixie

## Résultats

| Test ID | Nom | Statut | Commentaire |
|---------|-----|--------|-------------|
| T01 | Préparation | ☐ PASS ☐ FAIL | |
| T02 | VM KVM | ☐ PASS ☐ FAIL | |
| T03 | OpenLDAP | ☐ PASS ☐ FAIL | |
| T04 | PV | ☐ PASS ☐ FAIL | |
| T05 | Email succès | ☐ PASS ☐ FAIL | |
| T06 | Email échec | ☐ PASS ☐ FAIL | |
| T07 | Idempotence | ☐ PASS ☐ FAIL | |
| T08 | Logs JSON | ☐ PASS ☐ FAIL | |
| T09 | Permissions | ☐ PASS ☐ FAIL | |
| T10 | Archivage | ☐ PASS ☐ FAIL | |

## Validation globale

☐ ✅ VALIDÉ - Prêt production
☐ ⚠️ PARTIEL - Corrections mineures requises
☐ ❌ ÉCHEC - Corrections majeures requises

## Anomalies détectées

1. _______________________________________________________
2. _______________________________________________________
3. _______________________________________________________

## Recommandations

1. _______________________________________________________
2. _______________________________________________________

**Signature testeur** : _______________
**Signature responsable** : _______________ (Yan)
```

---

## 8. ANNEXES

### 8.1 Commandes utiles tests

```bash
# Réinitialiser environnement test complet
sudo rm -rf /var/log/pra-tests/*
sudo rm -rf /var/pra/pv/*
sudo virsh destroy vm-debian-test
sudo virsh undefine vm-debian-test

# Vérifier tous les services
sudo systemctl status libvirtd slapd postfix

# Logs en temps réel
sudo tail -f /var/log/mail.log &
sudo tail -f /var/log/syslog &

# Exécution playbook verbose
sudo ansible-playbook /etc/ansible/pra-tests.yml -vvv

# Statistiques logs
find /var/log/pra-tests -type f | wc -l  # Nombre fichiers
du -sh /var/log/pra-tests                # Taille totale
```

### 8.2 Validation JSON schema

```json
// vm-result.json schema attendu
{
  "timestamp": "ISO8601 string",
  "test": "vm_kvm_restore",
  "status": "SUCCESS|FAILED",
  "duration_seconds": number,
  "rto_objectif_seconds": 14400,
  "rto_respecte": boolean,
  "message": "string"
}

// ldap-result.json schema attendu
{
  "timestamp": "ISO8601 string",
  "test": "openldap_restore",
  "status": "SUCCESS|FAILED",
  "duration_seconds": number,
  "rto_objectif_seconds": 7200,
  "rto_respecte": boolean,
  "entries_restored": number,
  "message": "string"
}
```

---

**Document rédigé par** : Rémi BEARS  
**École** : IRIS Nice (Mediaschool)  
**Formation** : BTS SIO option SISR  
**Date** : 08/04/2026  
**Version** : 1.0
