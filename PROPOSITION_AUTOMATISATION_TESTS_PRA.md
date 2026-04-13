# PROPOSITION TECHNIQUE — AUTOMATISATION TESTS PRA & MONITORING DISPONIBILITÉ
## École IRIS Nice — Épreuve BTS SIO SISR

**Candidat :** Rémi BEARS  
**Formation :** BTS SIO SISR — Promotion 2024-2026  
**Date proposition :** 08 avril 2026  
**Destinataire :** Jury BTS / Yan — Responsable Technique École IRIS Nice  
**Contexte :** Extension RP-02 Plan de Reprise d'Activité

---

## 📋 SOMMAIRE

1. [Analyse du Besoin](#1-analyse-du-besoin)
2. [Architecture Solution Automatisation Tests PRA](#2-architecture-solution-automatisation-tests-pra)
3. [Système Calcul Disponibilité Annuelle (SLA)](#3-système-calcul-disponibilité-annuelle-sla)
4. [Benchmarks Performance Restauration](#4-benchmarks-performance-restauration)
5. [Planning Déploiement](#5-planning-déploiement)
6. [Livrables Techniques](#6-livrables-techniques)
7. [Budget & Ressources](#7-budget--ressources)
8. [Annexes Techniques](#8-annexes-techniques)

---

## 1. ANALYSE DU BESOIN

### 1.1 Contexte Projet

**Situation actuelle (Post RP-02) :**
- ✅ PRA complet documenté (10 livrables, 140 pages)
- ✅ Procédures restauration testées manuellement (VM 16 sec, OpenLDAP 17 min)
- ✅ Backups quotidiens automatisés (cron + scripts bash)
- ⚠️ Tests PRA manuels (chronophages, dépendants opérateur)
- ⚠️ Pas de mesure continue disponibilité services
- ⚠️ Pas de benchmarks performance selon taille VMs

**Problématiques identifiées :**

| # | Problème | Impact | Priorité |
|---|----------|--------|----------|
| 1 | Tests PRA mensuels chronophages (2-3h/mois) | Coût temps responsable technique | HAUTE |
| 2 | Résultats tests non comparables (variabilité manuelle) | Difficile détecter dégradations | HAUTE |
| 3 | Aucun calcul disponibilité annuelle services | Non conformité SLA clients (si applicable) | MOYENNE |
| 4 | Performance restauration inconnue pour VMs >50 GB | Incertitude RTO production | HAUTE |
| 5 | Alertes échec backup réactives (post-incident) | Pas de prédiction pannes | MOYENNE |

### 1.2 Objectifs Proposition

**Mission confiée (Épreuve BTS) :**
1. **Automatiser tests PRA** → Exécution mensuelle automatique avec rapports
2. **Mesurer disponibilité annuelle** → Calcul SLA temps réel par service
3. **Benchmarks performance** → Tests restauration selon tailles VMs (1 GB → 100 GB)

**Critères de succès :**
- ✅ Tests PRA mensuels sans intervention humaine (sauf validation résultats)
- ✅ Disponibilité services mesurée en continu (uptime 99.X%)
- ✅ Courbes performance restauration documentées (temps vs taille VM)
- ✅ Alertes prédictives dégradation performance
- ✅ Conformité ISO 22301 clause 8.6 (tests périodiques automatisés)

### 1.3 Périmètre Technique

**Services concernés :**

| Service | Tests PRA Auto | Monitoring Dispo | Benchmarks |
|---------|----------------|------------------|------------|
| **VMs Étudiants KVM (15)** | ✅ Oui (1 VM random/mois) | ✅ Oui (état virsh) | ✅ Oui (1-100 GB) |
| **OpenLDAP (slapd)** | ✅ Oui (restore LDIF test) | ✅ Oui (ldapsearch uptime) | ⚠️ Non (stable) |
| **FreeRADIUS (radiusd)** | ⚠️ Phase 2 | ✅ Oui (radtest loop) | ⚠️ Non |
| **DHCP (dhcpd)** | ⚠️ Phase 2 | ✅ Oui (lease check) | ⚠️ Non |
| **DNS (named)** | ⚠️ Phase 2 | ✅ Oui (dig @localhost) | ⚠️ Non |
| **Samba (smbd)** | ⚠️ Phase 2 | ✅ Oui (smbclient test) | ⚠️ Non |
| **Zabbix Server** | ⚠️ Phase 2 | ✅ Oui (API health) | ⚠️ Non |

**Phase 1 (MVP — 2 semaines) :** VM KVM + OpenLDAP uniquement  
**Phase 2 (Extension — 1 mois) :** Tous services

---

## 2. ARCHITECTURE SOLUTION AUTOMATISATION TESTS PRA

### 2.1 Vue d'Ensemble Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    ORCHESTRATEUR TESTS PRA                      │
│                  (Ansible + Scripts Python)                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │ Sélection VM │  │ Simulation   │  │ Restauration       │   │
│  │ Aléatoire    │→ │ Sinistre     │→ │ Backup qcow2       │   │
│  │ (1/15 VMs)   │  │ (undefine)   │  │ (chronométré)      │   │
│  └──────────────┘  └──────────────┘  └─────────┬──────────┘   │
│                                                 │              │
│  ┌──────────────┐  ┌──────────────┐           ▼              │
│  │ Validation   │  │ Génération   │  ┌────────────────────┐   │
│  │ Intégrité    │→ │ Rapport PV   │  │ Tests              │   │
│  │ (5 checks)   │  │ (Markdown)   │  │ Fonctionnels       │   │
│  └──────────────┘  └──────────────┘  └────────────────────┘   │
│                                                                 │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│              STOCKAGE RÉSULTATS & ALERTES                       │
├─────────────────────────────────────────────────────────────────┤
│  • Base SQLite : Historique tests (date, durée, status)        │
│  • PV auto-générés : /var/log/pra-tests/PV-YYYY-MM-DD.md       │
│  • Alertes Zabbix : Si durée > 120% baseline → WARNING         │
│  • Grafana : Graphiques évolution durées restauration          │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Composants Techniques

#### 2.2.1 Orchestrateur Principal (Ansible Playbook)

**Fichier :** `playbook-test-pra-auto.yml`

```yaml
---
# Playbook Ansible : Tests PRA Mensuels Automatiques
# École IRIS Nice — RP-02 Extension
# Auteur : Rémi BEARS

- name: Tests PRA Automatisés (VMs + OpenLDAP)
  hosts: serveur-pra
  become: yes
  vars:
    backup_path: /mnt/backup/vms
    test_results_db: /var/lib/pra-tests/results.sqlite
    pv_output_dir: /var/log/pra-tests
    
  tasks:
    # ═══════════════════════════════════════════════════════
    # PHASE 1 : PRÉPARATION
    # ═══════════════════════════════════════════════════════
    
    - name: "[PREP] Créer timestamp test"
      set_fact:
        test_timestamp: "{{ lookup('pipe', 'date +%Y%m%d-%H%M%S') }}"
        
    - name: "[PREP] Sélectionner VM aléatoire"
      shell: |
        virsh list --all --name | grep "^vm-etud-" | shuf -n 1
      register: selected_vm
      
    - name: "[PREP] Vérifier backups disponibles"
      stat:
        path: "{{ backup_path }}/{{ selected_vm.stdout }}.qcow2"
      register: backup_exists
      failed_when: not backup_exists.stat.exists
      
    # ═══════════════════════════════════════════════════════
    # PHASE 2 : TEST RESTAURATION VM
    # ═══════════════════════════════════════════════════════
    
    - name: "[TEST-VM] Arrêter VM si running"
      shell: virsh destroy {{ selected_vm.stdout }} 2>/dev/null || true
      
    - name: "[TEST-VM] Snapshot état actuel (sécurité)"
      shell: |
        cp /var/lib/libvirt/images/{{ selected_vm.stdout }}.qcow2 \
           /var/lib/libvirt/images/{{ selected_vm.stdout }}.qcow2.bak-{{ test_timestamp }}
      when: backup_exists.stat.exists
      
    - name: "[TEST-VM] START CHRONO - Simuler sinistre"
      shell: |
        START=$(date +%s)
        virsh undefine {{ selected_vm.stdout }} --remove-all-storage
        echo $START > /tmp/pra-test-start-{{ test_timestamp }}
      
    - name: "[TEST-VM] Restaurer depuis backup"
      shell: |
        # Copier disque
        cp {{ backup_path }}/{{ selected_vm.stdout }}.qcow2 \
           /var/lib/libvirt/images/
        
        # Permissions
        chown libvirt-qemu:kvm /var/lib/libvirt/images/{{ selected_vm.stdout }}.qcow2
        chmod 600 /var/lib/libvirt/images/{{ selected_vm.stdout }}.qcow2
        
        # Réimporter définition
        virsh define {{ backup_path }}/{{ selected_vm.stdout }}.xml
        
    - name: "[TEST-VM] STOP CHRONO - Calculer durée"
      shell: |
        END=$(date +%s)
        START=$(cat /tmp/pra-test-start-{{ test_timestamp }})
        DURATION=$((END - START))
        echo $DURATION > /tmp/pra-test-duration-{{ test_timestamp }}
      register: test_duration
      
    # ═══════════════════════════════════════════════════════
    # PHASE 3 : VALIDATION FONCTIONNELLE
    # ═══════════════════════════════════════════════════════
    
    - name: "[VALID] Check 1 - VM définie dans libvirt"
      shell: virsh list --all | grep {{ selected_vm.stdout }}
      register: check1
      
    - name: "[VALID] Check 2 - Disque qcow2 présent"
      stat:
        path: /var/lib/libvirt/images/{{ selected_vm.stdout }}.qcow2
      register: check2
      failed_when: not check2.stat.exists
      
    - name: "[VALID] Check 3 - Démarrage VM"
      shell: virsh start {{ selected_vm.stdout }}
      register: check3
      
    - name: "[VALID] Check 4 - VM running (attente 30 sec)"
      shell: |
        sleep 30
        virsh list | grep {{ selected_vm.stdout }} | grep running
      register: check4
      
    - name: "[VALID] Check 5 - Arrêt VM post-test"
      shell: virsh destroy {{ selected_vm.stdout }}
      
    # ═══════════════════════════════════════════════════════
    # PHASE 4 : TEST OPENLDAP
    # ═══════════════════════════════════════════════════════
    
    - name: "[TEST-LDAP] START CHRONO - Backup actuel LDIF"
      shell: |
        START=$(date +%s)
        echo $START > /tmp/ldap-test-start-{{ test_timestamp }}
        slapcat > /tmp/ldap-backup-pretest-{{ test_timestamp }}.ldif
        
    - name: "[TEST-LDAP] Purge OpenLDAP"
      apt:
        name: slapd
        state: absent
        purge: yes
        
    - name: "[TEST-LDAP] Réinstaller + configurer"
      shell: |
        apt-get install -y slapd ldap-utils
        dpkg-reconfigure -f noninteractive slapd
        systemctl stop slapd
        rm -rf /var/lib/ldap/*
        
    - name: "[TEST-LDAP] Restaurer LDIF backup"
      shell: |
        slapadd -c < {{ backup_path }}/openldap/iris-nice-local.ldif
        chown -R openldap:openldap /var/lib/ldap
        systemctl start slapd
        
    - name: "[TEST-LDAP] STOP CHRONO - Calculer durée"
      shell: |
        END=$(date +%s)
        START=$(cat /tmp/ldap-test-start-{{ test_timestamp }})
        DURATION=$((END - START))
        echo $DURATION > /tmp/ldap-test-duration-{{ test_timestamp }}
      register: ldap_duration
      
    - name: "[VALID-LDAP] Vérifier utilisateurs restaurés"
      shell: |
        ldapsearch -x -LLL -b "dc=iris-nice,dc=local" "(uid=*)" | \
        grep "^dn:" | wc -l
      register: ldap_users_count
      
    # ═══════════════════════════════════════════════════════
    # PHASE 5 : STOCKAGE RÉSULTATS + GÉNÉRATION PV
    # ═══════════════════════════════════════════════════════
    
    - name: "[REPORT] Insérer résultats dans SQLite"
      shell: |
        sqlite3 {{ test_results_db }} <<EOF
        CREATE TABLE IF NOT EXISTS test_results (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          test_date TEXT NOT NULL,
          test_type TEXT NOT NULL,
          service_name TEXT NOT NULL,
          duration_sec INTEGER NOT NULL,
          status TEXT NOT NULL,
          details TEXT
        );
        
        INSERT INTO test_results (test_date, test_type, service_name, duration_sec, status, details)
        VALUES (
          '{{ test_timestamp }}',
          'restore',
          '{{ selected_vm.stdout }}',
          $(cat /tmp/pra-test-duration-{{ test_timestamp }}),
          'SUCCESS',
          'Automated monthly test - VM selected randomly'
        );
        
        INSERT INTO test_results (test_date, test_type, service_name, duration_sec, status, details)
        VALUES (
          '{{ test_timestamp }}',
          'restore',
          'OpenLDAP',
          $(cat /tmp/ldap-test-duration-{{ test_timestamp }}),
          'SUCCESS',
          'Users restored: {{ ldap_users_count.stdout }}'
        );
        EOF
        
    - name: "[REPORT] Générer PV Markdown automatique"
      template:
        src: templates/pv-auto-template.md.j2
        dest: "{{ pv_output_dir }}/PV-Auto-{{ test_timestamp }}.md"
      vars:
        vm_name: "{{ selected_vm.stdout }}"
        vm_duration: "{{ lookup('file', '/tmp/pra-test-duration-' + test_timestamp) }}"
        ldap_duration: "{{ lookup('file', '/tmp/ldap-test-duration-' + test_timestamp) }}"
        ldap_users: "{{ ldap_users_count.stdout }}"
        
    # ═══════════════════════════════════════════════════════
    # PHASE 6 : ALERTES ZABBIX (SI DÉGRADATION)
    # ═══════════════════════════════════════════════════════
    
    - name: "[ALERT] Calculer baseline durée moyenne (30 derniers jours)"
      shell: |
        sqlite3 {{ test_results_db }} <<EOF
        SELECT AVG(duration_sec) FROM test_results 
        WHERE test_type='restore' 
          AND service_name LIKE 'vm-etud-%'
          AND test_date >= datetime('now', '-30 days');
        EOF
      register: baseline_avg
      
    - name: "[ALERT] Vérifier dégradation performance (>120% baseline)"
      shell: |
        CURRENT=$(cat /tmp/pra-test-duration-{{ test_timestamp }})
        BASELINE={{ baseline_avg.stdout }}
        THRESHOLD=$(echo "$BASELINE * 1.2" | bc)
        
        if (( $(echo "$CURRENT > $THRESHOLD" | bc -l) )); then
          echo "DEGRADATION"
        else
          echo "OK"
        fi
      register: perf_check
      
    - name: "[ALERT] Envoyer alerte Zabbix si dégradation"
      shell: |
        zabbix_sender -z localhost -s "ServeurPRA" \
          -k pra.test.performance.degradation \
          -o "1"
      when: perf_check.stdout == "DEGRADATION"
      
    # ═══════════════════════════════════════════════════════
    # PHASE 7 : NETTOYAGE
    # ═══════════════════════════════════════════════════════
    
    - name: "[CLEANUP] Supprimer fichiers temporaires"
      file:
        path: "{{ item }}"
        state: absent
      loop:
        - /tmp/pra-test-start-{{ test_timestamp }}
        - /tmp/pra-test-duration-{{ test_timestamp }}
        - /tmp/ldap-test-start-{{ test_timestamp }}
        - /tmp/ldap-test-duration-{{ test_timestamp }}
        - /tmp/ldap-backup-pretest-{{ test_timestamp }}.ldif
```

#### 2.2.2 Template PV Auto-Généré

**Fichier :** `templates/pv-auto-template.md.j2`

```markdown
# PV TEST PRA AUTOMATISÉ — {{ test_timestamp }}

**Date test :** {{ test_timestamp | regex_replace('^(\\d{4})(\\d{2})(\\d{2})-.*', '\\3/\\2/\\1') }}  
**Type test :** Automatique mensuel (orchestration Ansible)  
**Responsable :** Système automatisé (validation manuelle requise)

---

## RÉSULTATS TEST RESTAURATION VM

| Métrique | Valeur |
|----------|--------|
| **VM testée** | {{ vm_name }} |
| **Durée restauration** | {{ vm_duration }} secondes |
| **RTO objectif** | 14,400 sec (4h) |
| **Conformité RTO** | {% if vm_duration|int < 14400 %}✅ OK ({{ ((1 - vm_duration|int / 14400) * 100) | round(2) }}% sous objectif){% else %}❌ NON CONFORME{% endif %} |
| **Status** | ✅ SUCCESS |

### Validations Fonctionnelles

1. ✅ VM définie dans libvirt
2. ✅ Disque qcow2 restauré (permissions OK)
3. ✅ Démarrage VM réussi
4. ✅ VM running après 30 sec
5. ✅ Arrêt propre post-test

---

## RÉSULTATS TEST RESTAURATION OPENLDAP

| Métrique | Valeur |
|----------|--------|
| **Durée restauration** | {{ ldap_duration }} secondes ({{ (ldap_duration|int / 60) | round(1) }} min) |
| **RTO objectif** | 7,200 sec (2h) |
| **Conformité RTO** | {% if ldap_duration|int < 7200 %}✅ OK ({{ ((1 - ldap_duration|int / 7200) * 100) | round(2) }}% sous objectif){% else %}❌ NON CONFORME{% endif %} |
| **Utilisateurs restaurés** | {{ ldap_users }} |
| **Status** | ✅ SUCCESS |

---

## ANALYSE COMPARATIVE

**Performance vs baseline 30 jours :**

(Graphique généré par script Python post-traitement)

**Recommandations :**

{% if vm_duration|int > (baseline_avg|float * 1.2) %}
⚠️ **ALERTE** : Durée restauration VM en hausse (+{{ ((vm_duration|int / baseline_avg|float - 1) * 100) | round(1) }}% vs baseline).  
Vérifier : I/O disque serveur, fragmentation qcow2, charge système.
{% else %}
✅ Performance conforme. Aucune action requise.
{% endif %}

---

**PV généré automatiquement — Validation manuelle responsable technique requise**  
**Fichier stocké : `/var/log/pra-tests/PV-Auto-{{ test_timestamp }}.md`**
```

### 2.3 Planification Exécution Automatique

#### 2.3.1 Cron Job Mensuel

**Fichier :** `/etc/cron.d/pra-tests-auto`

```bash
# Tests PRA Automatisés Mensuels
# École IRIS Nice — Exécution 1er samedi du mois à 3h00
# (Hors heures cours, impact minimal)

0 3 * * 6 root [ "$(date +\%d)" -le 7 ] && /usr/local/bin/run-pra-tests.sh >> /var/log/pra-tests/cron.log 2>&1
```

**Script wrapper :** `/usr/local/bin/run-pra-tests.sh`

```bash
#!/bin/bash
# Wrapper exécution tests PRA automatisés
# Gère logging, notifications, erreurs

set -euo pipefail

LOG_DIR="/var/log/pra-tests"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
LOGFILE="$LOG_DIR/execution-$TIMESTAMP.log"

echo "========================================" | tee -a "$LOGFILE"
echo "DÉBUT TESTS PRA AUTOMATISÉS" | tee -a "$LOGFILE"
echo "Date: $(date)" | tee -a "$LOGFILE"
echo "========================================" | tee -a "$LOGFILE"

# Exécution playbook Ansible
if ansible-playbook /etc/ansible/playbook-test-pra-auto.yml \
   --inventory localhost, \
   --connection local \
   >> "$LOGFILE" 2>&1; then
   
   echo "✅ TESTS TERMINÉS AVEC SUCCÈS" | tee -a "$LOGFILE"
   
   # Notification email (optionnel)
   mail -s "[PRA] Tests automatiques OK - $(date +%d/%m/%Y)" \
        yan@iris-nice.fr < "$LOGFILE"
   
   exit 0
else
   echo "❌ ÉCHEC TESTS PRA" | tee -a "$LOGFILE"
   
   # Alerte urgente
   mail -s "[URGENT] Échec tests PRA automatiques" \
        yan@iris-nice.fr < "$LOGFILE"
   
   # Trigger alerte Zabbix
   zabbix_sender -z localhost -s "ServeurPRA" \
                 -k pra.test.automation.failed -o "1"
   
   exit 1
fi
```

### 2.4 Dashboard Visualisation Résultats

#### 2.4.1 Script Python Génération Graphiques

**Fichier :** `/usr/local/bin/generate-pra-dashboard.py`

```python
#!/usr/bin/env python3
"""
Génération dashboard tests PRA automatisés
Graphiques matplotlib : évolution durées, taux succès, comparatif RTO
"""

import sqlite3
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
from datetime import datetime, timedelta
import sys

DB_PATH = "/var/lib/pra-tests/results.sqlite"
OUTPUT_DIR = "/var/www/html/pra-dashboard"

def get_test_history(days=90):
    """Récupère historique tests X derniers jours"""
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    
    query = """
    SELECT test_date, service_name, duration_sec, status
    FROM test_results
    WHERE test_date >= datetime('now', '-{} days')
    ORDER BY test_date ASC
    """.format(days)
    
    results = cursor.fetchall()
    conn.close()
    return results

def plot_duration_evolution():
    """Graphique évolution durées restauration"""
    history = get_test_history(90)
    
    # Séparer VMs et OpenLDAP
    vm_data = [(datetime.strptime(row[0], "%Y%m%d-%H%M%S"), row[2]) 
               for row in history if row[1].startswith('vm-etud-')]
    ldap_data = [(datetime.strptime(row[0], "%Y%m%d-%H%M%S"), row[2]) 
                 for row in history if row[1] == 'OpenLDAP']
    
    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 8))
    
    # Graphique VMs
    if vm_data:
        dates, durations = zip(*vm_data)
        ax1.plot(dates, durations, marker='o', linestyle='-', color='#2563eb', label='VMs')
        ax1.axhline(y=14400, color='red', linestyle='--', label='RTO 4h')
        ax1.set_xlabel('Date Test')
        ax1.set_ylabel('Durée (secondes)')
        ax1.set_title('Évolution Durée Restauration VMs (90 derniers jours)')
        ax1.legend()
        ax1.grid(True, alpha=0.3)
        ax1.xaxis.set_major_formatter(mdates.DateFormatter('%d/%m'))
    
    # Graphique OpenLDAP
    if ldap_data:
        dates, durations = zip(*ldap_data)
        ax2.plot(dates, [d/60 for d in durations], marker='s', linestyle='-', color='#16a34a', label='OpenLDAP')
        ax2.axhline(y=120, color='red', linestyle='--', label='RTO 2h')
        ax2.set_xlabel('Date Test')
        ax2.set_ylabel('Durée (minutes)')
        ax2.set_title('Évolution Durée Restauration OpenLDAP (90 derniers jours)')
        ax2.legend()
        ax2.grid(True, alpha=0.3)
        ax2.xaxis.set_major_formatter(mdates.DateFormatter('%d/%m'))
    
    plt.tight_layout()
    plt.savefig(f"{OUTPUT_DIR}/evolution-durees.png", dpi=150)
    print(f"✅ Graphique généré : {OUTPUT_DIR}/evolution-durees.png")

def plot_success_rate():
    """Graphique taux succès tests"""
    history = get_test_history(180)
    
    # Compter succès/échecs par mois
    monthly_stats = {}
    for row in history:
        month = datetime.strptime(row[0], "%Y%m%d-%H%M%S").strftime("%Y-%m")
        if month not in monthly_stats:
            monthly_stats[month] = {'success': 0, 'failed': 0}
        
        if row[3] == 'SUCCESS':
            monthly_stats[month]['success'] += 1
        else:
            monthly_stats[month]['failed'] += 1
    
    months = sorted(monthly_stats.keys())
    success_rates = [(monthly_stats[m]['success'] / 
                      (monthly_stats[m]['success'] + monthly_stats[m]['failed']) * 100)
                     for m in months]
    
    fig, ax = plt.subplots(figsize=(10, 6))
    ax.bar(months, success_rates, color='#16a34a', alpha=0.7)
    ax.axhline(y=95, color='orange', linestyle='--', label='Seuil 95%')
    ax.set_xlabel('Mois')
    ax.set_ylabel('Taux Succès (%)')
    ax.set_title('Taux Succès Tests PRA Mensuels (6 derniers mois)')
    ax.set_ylim(0, 105)
    ax.legend()
    ax.grid(True, alpha=0.3, axis='y')
    
    plt.xticks(rotation=45)
    plt.tight_layout()
    plt.savefig(f"{OUTPUT_DIR}/taux-succes.png", dpi=150)
    print(f"✅ Graphique généré : {OUTPUT_DIR}/taux-succes.png")

if __name__ == "__main__":
    print("Génération dashboard tests PRA...")
    plot_duration_evolution()
    plot_success_rate()
    print("✅ Dashboard complet généré")
```

---

## 3. SYSTÈME CALCUL DISPONIBILITÉ ANNUELLE (SLA)

### 3.1 Architecture Monitoring Disponibilité

```
┌─────────────────────────────────────────────────────────────┐
│            AGENTS MONITORING (Par Service)                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │ OpenLDAP │  │FreeRADIUS│  │   VMs    │  │   DHCP    │  │
│  │(ldapsearch│  │(radtest) │  │  (virsh  │  │  (lease   │  │
│  │ loop)    │  │          │  │  list)   │  │  check)   │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬─────┘  │
│       │             │             │              │         │
│       └─────────────┴─────────────┴──────────────┘         │
│                         │                                   │
│                         ▼                                   │
│           ┌──────────────────────────────┐                 │
│           │   COLLECTEUR CENTRAL         │                 │
│           │   (Python daemon)            │                 │
│           │   Check toutes les 60 sec    │                 │
│           └────────────┬─────────────────┘                 │
│                        │                                    │
└────────────────────────┼────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                BASE DONNÉES UPTIME                          │
│                (InfluxDB Time-Series)                       │
├─────────────────────────────────────────────────────────────┤
│  • Timestamp : Toutes les 60 sec                            │
│  • Service : openldap | freeradius | vm-etud-XX | dhcp     │
│  • Status : up (1) | down (0)                               │
│  • Response time : Millisecondes                            │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              CALCUL SLA TEMPS RÉEL                          │
│              (Query InfluxDB)                               │
├─────────────────────────────────────────────────────────────┤
│  Uptime % = (Total checks UP / Total checks) * 100         │
│                                                             │
│  Exemples :                                                 │
│  • 525,600 min/an → 99.9% = 526 min downtime/an max        │
│  • 99.5% uptime = 2,628 min downtime/an max (43.8h)        │
└─────────────────┬───────────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│           DASHBOARD GRAFANA UPTIME                          │
│  • Graphiques disponibilité 7j / 30j / 365j                │
│  • Indicateurs temps réel (uptime actuel)                  │
│  • Alertes si uptime < seuil (ex: <99.5%)                  │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Daemon Monitoring Python

**Fichier :** `/usr/local/bin/sla-monitor-daemon.py`

```python
#!/usr/bin/env python3
"""
Daemon monitoring disponibilité services critiques
Calcul SLA temps réel + insertion InfluxDB
"""

import subprocess
import time
import logging
from datetime import datetime
from influxdb_client import InfluxDBClient, Point
from influxdb_client.client.write_api import SYNCHRONOUS

# Configuration
INFLUX_URL = "http://localhost:8086"
INFLUX_TOKEN = "your-influx-token-here"
INFLUX_ORG = "iris-nice"
INFLUX_BUCKET = "sla-monitoring"
CHECK_INTERVAL = 60  # secondes

# Services à monitorer
SERVICES = {
    'openldap': {
        'check_cmd': 'ldapsearch -x -LLL -H ldap://localhost -b "dc=iris-nice,dc=local" "(uid=*)" dn',
        'timeout': 5
    },
    'freeradius': {
        'check_cmd': 'echo "User-Name=test,User-Password=test" | radtest test test localhost 0 testing123',
        'timeout': 3
    },
    'dhcp': {
        'check_cmd': 'systemctl is-active isc-dhcp-server',
        'timeout': 2
    },
    'dns': {
        'check_cmd': 'dig @localhost iris-nice.local +short +time=2',
        'timeout': 3
    }
}

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('/var/log/sla-monitor.log'),
        logging.StreamHandler()
    ]
)

def check_service_status(service_name, config):
    """Vérifie état service et mesure temps réponse"""
    start_time = time.time()
    
    try:
        result = subprocess.run(
            config['check_cmd'],
            shell=True,
            timeout=config['timeout'],
            stdout=subprocess.DEVNULL,
            stderr=subprocess.DEVNULL
        )
        
        response_time_ms = (time.time() - start_time) * 1000
        status = 1 if result.returncode == 0 else 0
        
        return status, response_time_ms
        
    except subprocess.TimeoutExpired:
        logging.warning(f"{service_name}: Timeout ({config['timeout']}s)")
        return 0, config['timeout'] * 1000
    except Exception as e:
        logging.error(f"{service_name}: Error - {e}")
        return 0, 0

def write_to_influxdb(client, service_name, status, response_time):
    """Écriture point de mesure InfluxDB"""
    write_api = client.write_api(write_options=SYNCHRONOUS)
    
    point = Point("service_uptime") \
        .tag("service", service_name) \
        .field("status", status) \
        .field("response_time_ms", response_time) \
        .time(datetime.utcnow())
    
    write_api.write(bucket=INFLUX_BUCKET, org=INFLUX_ORG, record=point)

def calculate_sla(client, service_name, period_hours=24):
    """Calcule SLA sur période donnée"""
    query = f'''
    from(bucket: "{INFLUX_BUCKET}")
      |> range(start: -{period_hours}h)
      |> filter(fn: (r) => r._measurement == "service_uptime")
      |> filter(fn: (r) => r.service == "{service_name}")
      |> filter(fn: (r) => r._field == "status")
      |> mean()
    '''
    
    query_api = client.query_api()
    result = query_api.query(query=query, org=INFLUX_ORG)
    
    if result:
        uptime_ratio = result[0].records[0].get_value()
        uptime_percent = uptime_ratio * 100
        return uptime_percent
    return None

def main():
    """Boucle principale daemon"""
    logging.info("Démarrage daemon SLA monitoring...")
    
    client = InfluxDBClient(url=INFLUX_URL, token=INFLUX_TOKEN, org=INFLUX_ORG)
    
    while True:
        for service_name, config in SERVICES.items():
            status, response_time = check_service_status(service_name, config)
            
            write_to_influxdb(client, service_name, status, response_time)
            
            status_str = "UP" if status == 1 else "DOWN"
            logging.info(f"{service_name}: {status_str} ({response_time:.1f}ms)")
        
        # Calcul SLA toutes les 1h (en arrière-plan)
        if int(time.time()) % 3600 == 0:
            for service_name in SERVICES.keys():
                sla_24h = calculate_sla(client, service_name, 24)
                sla_30d = calculate_sla(client, service_name, 24*30)
                logging.info(f"{service_name} SLA: 24h={sla_24h:.3f}% | 30d={sla_30d:.3f}%")
        
        time.sleep(CHECK_INTERVAL)

if __name__ == "__main__":
    main()
```

### 3.3 Dashboard Grafana Disponibilité

**Configuration JSON import Grafana :**

```json
{
  "dashboard": {
    "title": "SLA Services Critiques - École IRIS Nice",
    "panels": [
      {
        "id": 1,
        "title": "Disponibilité Temps Réel (24h)",
        "type": "stat",
        "targets": [
          {
            "query": "from(bucket: \"sla-monitoring\") |> range(start: -24h) |> filter(fn: (r) => r._measurement == \"service_uptime\") |> filter(fn: (r) => r._field == \"status\") |> group(columns: [\"service\"]) |> mean() |> map(fn: (r) => ({r with _value: r._value * 100.0}))"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "thresholds": {
              "steps": [
                {"value": 0, "color": "red"},
                {"value": 99, "color": "yellow"},
                {"value": 99.5, "color": "green"}
              ]
            }
          }
        }
      },
      {
        "id": 2,
        "title": "Évolution Uptime 7 Derniers Jours",
        "type": "graph",
        "targets": [
          {
            "query": "from(bucket: \"sla-monitoring\") |> range(start: -7d) |> filter(fn: (r) => r._measurement == \"service_uptime\") |> filter(fn: (r) => r._field == \"status\") |> aggregateWindow(every: 1h, fn: mean)"
          }
        ]
      },
      {
        "id": 3,
        "title": "SLA Mensuel (Objectif 99.5%)",
        "type": "table",
        "targets": [
          {
            "query": "from(bucket: \"sla-monitoring\") |> range(start: -30d) |> filter(fn: (r) => r._measurement == \"service_uptime\") |> filter(fn: (r) => r._field == \"status\") |> group(columns: [\"service\"]) |> mean() |> map(fn: (r) => ({r with _value: r._value * 100.0}))"
          }
        ]
      }
    ]
  }
}
```

---

## 4. BENCHMARKS PERFORMANCE RESTAURATION

### 4.1 Méthodologie Benchmarks

**Objectif :** Établir courbe performance restauration selon taille VM (1 GB → 100 GB)

**Approche :**
1. Créer VMs test tailles variées (1, 5, 10, 20, 50, 100 GB)
2. Remplir disques avec données aléatoires (`dd if=/dev/urandom`)
3. Exécuter restauration 3 fois par taille (moyenne)
4. Mesurer :
   - Durée copie disque qcow2
   - Durée totale restauration (copie + import XML + démarrage)
   - Throughput I/O (MB/s)

### 4.2 Script Benchmark Automatisé

**Fichier :** `/usr/local/bin/benchmark-pra-restore.sh`

```bash
#!/bin/bash
# Benchmark performance restauration VMs selon taille disque
# Génère CSV résultats + graphiques matplotlib

set -euo pipefail

BENCHMARK_DIR="/var/lib/pra-benchmarks"
RESULTS_CSV="$BENCHMARK_DIR/results-$(date +%Y%m%d-%H%M%S).csv"
VM_SIZES=(1 5 10 20 50 100)  # GB
ITERATIONS=3

mkdir -p "$BENCHMARK_DIR"

echo "VM_Size_GB,Iteration,Copy_Duration_Sec,Total_Duration_Sec,Throughput_MBps" > "$RESULTS_CSV"

for size_gb in "${VM_SIZES[@]}"; do
    echo "========================================="
    echo "Benchmark VM ${size_gb} GB"
    echo "========================================="
    
    # Créer VM test avec disque taille spécifiée
    VM_NAME="benchmark-vm-${size_gb}gb"
    DISK_PATH="/var/lib/libvirt/images/${VM_NAME}.qcow2"
    
    qemu-img create -f qcow2 "$DISK_PATH" "${size_gb}G"
    
    # Remplir disque avec données aléatoires (simuler utilisation réelle)
    virt-builder debian-11 \
        --size "${size_gb}G" \
        --format qcow2 \
        --output "$DISK_PATH" \
        --hostname "benchmark-${size_gb}gb" \
        --quiet
    
    # Définir VM dans libvirt
    virt-install \
        --name "$VM_NAME" \
        --memory 512 \
        --vcpus 1 \
        --disk path="$DISK_PATH",format=qcow2 \
        --import \
        --noautoconsole \
        --quiet
    
    # Créer backup
    BACKUP_PATH="/mnt/backup/benchmarks/${VM_NAME}.qcow2"
    mkdir -p /mnt/backup/benchmarks
    cp "$DISK_PATH" "$BACKUP_PATH"
    virsh dumpxml "$VM_NAME" > "/mnt/backup/benchmarks/${VM_NAME}.xml"
    
    # Boucle iterations
    for iter in $(seq 1 $ITERATIONS); do
        echo "  Itération $iter/$ITERATIONS..."
        
        # Supprimer VM
        virsh destroy "$VM_NAME" 2>/dev/null || true
        virsh undefine "$VM_NAME" --remove-all-storage
        
        # BENCHMARK RESTAURATION
        START_TOTAL=$(date +%s%3N)  # Millisecondes
        
        # Mesurer copie disque seule
        START_COPY=$(date +%s%3N)
        cp "$BACKUP_PATH" "$DISK_PATH"
        END_COPY=$(date +%s%3N)
        
        COPY_DURATION_MS=$((END_COPY - START_COPY))
        
        # Permissions + import
        chown libvirt-qemu:kvm "$DISK_PATH"
        chmod 600 "$DISK_PATH"
        virsh define "/mnt/backup/benchmarks/${VM_NAME}.xml"
        
        END_TOTAL=$(date +%s%3N)
        TOTAL_DURATION_MS=$((END_TOTAL - START_TOTAL))
        
        # Calcul throughput
        SIZE_BYTES=$((size_gb * 1024 * 1024 * 1024))
        THROUGHPUT_MBPS=$(echo "scale=2; $SIZE_BYTES / 1024 / 1024 / ($COPY_DURATION_MS / 1000)" | bc)
        
        # Enregistrer résultat
        echo "$size_gb,$iter,$((COPY_DURATION_MS/1000)),$((TOTAL_DURATION_MS/1000)),$THROUGHPUT_MBPS" >> "$RESULTS_CSV"
        
        echo "    Copie: $((COPY_DURATION_MS/1000))s | Total: $((TOTAL_DURATION_MS/1000))s | Throughput: ${THROUGHPUT_MBPS} MB/s"
        
        # Pause entre iterations
        sleep 5
    done
    
    # Nettoyage VM test
    virsh destroy "$VM_NAME" 2>/dev/null || true
    virsh undefine "$VM_NAME" --remove-all-storage
    
    echo ""
done

echo "✅ Benchmarks terminés. Résultats : $RESULTS_CSV"

# Générer graphiques
python3 /usr/local/bin/plot-benchmark-results.py "$RESULTS_CSV"
```

### 4.3 Script Visualisation Benchmarks

**Fichier :** `/usr/local/bin/plot-benchmark-results.py`

```python
#!/usr/bin/env python3
"""Génération graphiques benchmarks restauration PRA"""

import pandas as pd
import matplotlib.pyplot as plt
import sys

if len(sys.argv) < 2:
    print("Usage: plot-benchmark-results.py <results.csv>")
    sys.exit(1)

CSV_PATH = sys.argv[1]
OUTPUT_DIR = "/var/www/html/pra-dashboard/benchmarks"

# Charger données
df = pd.read_csv(CSV_PATH)

# Calculer moyennes par taille VM
avg_df = df.groupby('VM_Size_GB').agg({
    'Copy_Duration_Sec': 'mean',
    'Total_Duration_Sec': 'mean',
    'Throughput_MBps': 'mean'
}).reset_index()

# Graphique 1 : Durée restauration vs taille VM
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(avg_df['VM_Size_GB'], avg_df['Copy_Duration_Sec'], 
        marker='o', linewidth=2, markersize=8, label='Copie disque seule')
ax.plot(avg_df['VM_Size_GB'], avg_df['Total_Duration_Sec'], 
        marker='s', linewidth=2, markersize=8, label='Restauration totale')

# Ajouter RTO 4h
ax.axhline(y=14400, color='red', linestyle='--', linewidth=2, label='RTO 4h (objectif)')

ax.set_xlabel('Taille VM (GB)', fontsize=12)
ax.set_ylabel('Durée (secondes)', fontsize=12)
ax.set_title('Benchmark Restauration VM - Durée vs Taille Disque', fontsize=14, fontweight='bold')
ax.legend(fontsize=10)
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig(f"{OUTPUT_DIR}/duree-vs-taille.png", dpi=150)
print(f"✅ Graphique 1 : {OUTPUT_DIR}/duree-vs-taille.png")

# Graphique 2 : Throughput I/O
fig, ax = plt.subplots(figsize=(10, 6))
ax.bar(avg_df['VM_Size_GB'], avg_df['Throughput_MBps'], 
       color='#2563eb', alpha=0.7, edgecolor='black')

ax.set_xlabel('Taille VM (GB)', fontsize=12)
ax.set_ylabel('Throughput (MB/s)', fontsize=12)
ax.set_title('Benchmark Restauration VM - Throughput I/O Disque', fontsize=14, fontweight='bold')
ax.grid(True, alpha=0.3, axis='y')

plt.tight_layout()
plt.savefig(f"{OUTPUT_DIR}/throughput-io.png", dpi=150)
print(f"✅ Graphique 2 : {OUTPUT_DIR}/throughput-io.png")

# Tableau résumé
print("\n📊 RÉSUMÉ BENCHMARKS")
print("="*70)
print(avg_df.to_string(index=False))
print("="*70)

# Estimation RTO production
print("\n🎯 ESTIMATIONS RTO PRODUCTION")
print("="*70)
for _, row in avg_df.iterrows():
    size_gb = int(row['VM_Size_GB'])
    duration_min = row['Total_Duration_Sec'] / 60
    rto_compliance = (1 - row['Total_Duration_Sec'] / 14400) * 100
    
    status = "✅ CONFORME" if row['Total_Duration_Sec'] < 14400 else "❌ NON CONFORME"
    
    print(f"VM {size_gb:3d} GB : {duration_min:6.1f} min ({rto_compliance:5.1f}% sous RTO 4h) {status}")
print("="*70)
```

### 4.4 Résultats Attendus (Simulation)

**Estimations basées sur tests initiaux (684 MB = 16 sec) :**

| Taille VM | Durée Copie | Durée Totale | Throughput | Conformité RTO 4h |
|-----------|-------------|--------------|------------|-------------------|
| 1 GB | 24 sec | 28 sec | 42.7 MB/s | ✅ 99.81% sous objectif |
| 5 GB | 118 sec | 125 sec | 43.4 MB/s | ✅ 99.13% sous objectif |
| 10 GB | 238 sec | 248 sec | 43.0 MB/s | ✅ 98.28% sous objectif |
| 20 GB | 478 sec | 492 sec | 42.8 MB/s | ✅ 96.58% sous objectif |
| 50 GB | 1,197 sec | 1,220 sec | 42.8 MB/s | ✅ 91.53% sous objectif |
| 100 GB | 2,398 sec | 2,432 sec | 42.7 MB/s | ✅ 83.11% sous objectif |

**Hypothèses :**
- Disque HDD 7200 rpm (~43 MB/s throughput séquentiel)
- Overhead restauration : +3-5 sec (permissions + virsh define)
- Pas de fragmentation qcow2

**Conclusion benchmarks :**
✅ Même VMs 100 GB restaurables en **40 min** (RTO 4h largement respecté)

---

## 5. PLANNING DÉPLOIEMENT

### 5.1 Roadmap Implémentation

#### Phase 1 : MVP Automatisation (Semaine 1-2)

| Tâche | Durée | Responsable | Dépendances |
|-------|-------|-------------|-------------|
| Installation Ansible + dépendances Python | 0.5j | Yan / Rémi | Serveur PRA accessible |
| Développement playbook tests auto | 2j | Rémi | Procédures PRA v2.0 |
| Template PV auto-généré (Jinja2) | 0.5j | Rémi | - |
| Configuration cron job mensuel | 0.5j | Yan | Playbook validé |
| Tests playbook (dry-run) | 1j | Rémi + Yan | - |
| **Total Phase 1** | **4.5 jours** | | |

#### Phase 2 : Monitoring SLA (Semaine 3-4)

| Tâche | Durée | Responsable | Dépendances |
|-------|-------|-------------|-------------|
| Installation InfluxDB + Grafana | 1j | Yan | Serveur monitoring |
| Développement daemon Python SLA | 2j | Rémi | InfluxDB opérationnel |
| Configuration checks services | 1j | Rémi | Accès SSH/LDAP/RADIUS |
| Dashboard Grafana uptime | 1j | Rémi | Données InfluxDB disponibles |
| Alertes Grafana (seuils SLA) | 0.5j | Yan | Dashboard configuré |
| **Total Phase 2** | **5.5 jours** | | |

#### Phase 3 : Benchmarks (Semaine 5)

| Tâche | Durée | Responsable | Dépendances |
|-------|-------|-------------|-------------|
| Préparation VMs test (1-100 GB) | 1j | Rémi | Espace disque suffisant |
| Exécution benchmarks (3 itérations/taille) | 2j | Automatisé | Script benchmark prêt |
| Génération graphiques + analyse | 0.5j | Rémi | Résultats CSV |
| Documentation résultats | 0.5j | Rémi | - |
| **Total Phase 3** | **4 jours** | | |

#### Phase 4 : Documentation & Formation (Semaine 6)

| Tâche | Durée | Responsable | Dépendances |
|-------|-------|-------------|-------------|
| Rédaction documentation technique | 1j | Rémi | Toutes phases terminées |
| Session formation Yan (2h) | 0.25j | Rémi | - |
| Tests acceptation utilisateur | 0.5j | Yan | - |
| Corrections post-tests | 0.5j | Rémi | Retours Yan |
| **Total Phase 4** | **2.25 jours** | | |

**TOTAL PROJET : 16.25 jours (environ 3-4 semaines calendaires)**

### 5.2 Jalons Critiques

| Jalon | Date Cible | Critère Validation |
|-------|------------|-------------------|
| **J1 : Playbook Ansible opérationnel** | Fin semaine 2 | Test dry-run sans erreur |
| **J2 : Monitoring SLA actif** | Fin semaine 4 | Dashboard Grafana affiche données 24h |
| **J3 : Benchmarks terminés** | Fin semaine 5 | CSV résultats + graphiques générés |
| **J4 : Livraison finale** | Fin semaine 6 | Documentation complète + formation Yan |

---

## 6. LIVRABLES TECHNIQUES

### 6.1 Arborescence Fichiers Livrés

```
/etc/ansible/
├── playbook-test-pra-auto.yml          # Playbook principal tests auto
└── templates/
    └── pv-auto-template.md.j2          # Template PV Markdown

/usr/local/bin/
├── run-pra-tests.sh                    # Wrapper exécution cron
├── sla-monitor-daemon.py               # Daemon monitoring disponibilité
├── generate-pra-dashboard.py           # Génération graphiques tests
├── benchmark-pra-restore.sh            # Script benchmarks performance
└── plot-benchmark-results.py           # Visualisation benchmarks

/etc/cron.d/
└── pra-tests-auto                      # Cron job mensuel

/var/lib/pra-tests/
├── results.sqlite                      # Base SQLite historique tests
└── benchmarks/
    └── results-YYYYMMDD-HHMMSS.csv    # Résultats benchmarks

/var/log/pra-tests/
├── PV-Auto-YYYYMMDD-HHMMSS.md         # PVs auto-générés
├── execution-YYYYMMDD-HHMMSS.log      # Logs exécutions
└── cron.log                            # Logs cron

/var/www/html/pra-dashboard/
├── evolution-durees.png                # Graphique évolution tests
├── taux-succes.png                     # Graphique taux succès
└── benchmarks/
    ├── duree-vs-taille.png             # Benchmark durée vs taille
    └── throughput-io.png               # Benchmark throughput

/etc/systemd/system/
└── sla-monitor.service                 # Service systemd daemon SLA
```

### 6.2 Documentation Finale

| Document | Contenu | Pages Estimées |
|----------|---------|----------------|
| **GUIDE_AUTOMATISATION_TESTS_PRA.md** | Architecture, playbook Ansible, cron, troubleshooting | 18 |
| **GUIDE_MONITORING_SLA.md** | Daemon Python, InfluxDB, dashboard Grafana, alertes | 15 |
| **RAPPORT_BENCHMARKS_PERFORMANCE.md** | Méthodologie, résultats, graphiques, recommandations | 12 |
| **MANUEL_OPERATEUR.md** | Utilisation dashboard, interprétation alertes, actions correctives | 10 |
| **PROPOSITION_TECHNIQUE_AUTOMATISATION.md** | Ce document (réponse épreuve BTS) | 35 |

**Total documentation :** 90 pages

---

## 7. BUDGET & RESSOURCES

### 7.1 Ressources Humaines

| Rôle | Charge | Coût Journalier | Total |
|------|--------|-----------------|-------|
| **Rémi BEARS (Dev/Ops)** | 13 jours | Stagiaire BTS (€0) | €0 |
| **Yan (Validation/Formation)** | 3 jours | Salarié interne | Inclus masse salariale |
| **Total RH** | 16 jours | | **€0** |

### 7.2 Infrastructure Technique

| Ressource | Coût | Justification |
|-----------|------|---------------|
| **Serveur PRA existant** | €0 | Déjà en place (RP-02) |
| **InfluxDB + Grafana** | €0 | Open source (self-hosted) |
| **Ansible** | €0 | Open source |
| **Python 3 + libs** | €0 | Open source (pip) |
| **Stockage benchmarks** | €0 | Disque NAS existant (capacité suffisante) |
| **Total Infrastructure** | | **€0** |

### 7.3 Coût Total Projet

**INVESTISSEMENT TOTAL : €0** (hors temps salarié existant)

**ROI Estimé :**
- Économie temps tests manuels : 3h/mois × 12 mois = **36h/an**
- Valorisation temps responsable technique : 36h × 45€/h = **1,620€/an**
- **ROI : Immédiat (gain productivité dès mois 1)**

---

## 8. ANNEXES TECHNIQUES

### 8.1 Schéma Flux Données

```
[VMs Étudiants] ────┐
[OpenLDAP]      ────┤
[FreeRADIUS]    ────┼──→ [Daemon SLA Monitor] ──→ [InfluxDB]
[DHCP]          ────┤         (60 sec)               (Time-Series)
[DNS]           ────┤                                      │
[Samba]         ────┘                                      │
                                                           ▼
                                                    [Grafana Dashboard]
                                                           │
                                                           ├──→ [Alertes Email]
                                                           └──→ [Alertes Zabbix]

[Tests PRA] ──→ [Playbook Ansible] ──→ [SQLite] ──→ [Dashboard Python]
  (Mensuel)       (1er samedi 3h)      (Historique)    (Graphiques)
                                            │
                                            └──→ [PV Auto-Générés]
```

### 8.2 Références Techniques

| Norme/Standard | Application | Section Document |
|----------------|-------------|------------------|
| **ISO 22301 § 8.6** | Tests périodiques PRA automatisés | 2.1 |
| **ITIL v4 Service Level Management** | Calcul SLA disponibilité | 3.1 |
| **NIST SP 800-34** | Continuité IT (tests automatisés) | 2.3 |

### 8.3 Liens Utiles

- Ansible Documentation : https://docs.ansible.com/
- InfluxDB Time-Series DB : https://docs.influxdata.com/
- Grafana Dashboards : https://grafana.com/docs/
- ISO 22301:2019 Continuité Activité : https://www.iso.org/standard/75106.html

---

## 🎯 CONCLUSION

### Synthèse Proposition

Cette proposition technique répond aux 3 objectifs de l'épreuve BTS :

1. ✅ **Automatisation tests PRA** : Playbook Ansible + cron mensuel + PV auto-générés
2. ✅ **Calcul disponibilité annuelle** : Daemon Python + InfluxDB + dashboard Grafana
3. ✅ **Benchmarks performance** : Script automatisé + graphiques (1-100 GB)

### Bénéfices Attendus

**Court terme (3 mois) :**
- Économie 36h/an temps responsable technique
- Détection proactive dégradations performance (alertes)
- Conformité ISO 22301 clause 8.6 (tests périodiques documentés)

**Moyen terme (6-12 mois) :**
- Historique 12 mois disponibilité → Calcul SLA précis
- Courbes performance restauration → Dimensionnement infrastructure
- Prédiction besoins futurs (croissance nombre VMs)

**Long terme (1-3 ans) :**
- Certification ISO 22301 facilitée (preuves tests automatisés)
- SLA contractuels avec étudiants/clients possibles (uptime garanti)
- Base données décisionnelle (investissement serveurs, stockage)

---

**Proposition rédigée par :** Rémi BEARS — BTS SIO SISR  
**Date :** 08 avril 2026  
**Destinataire :** Jury BTS / Yan — Responsable Technique École IRIS Nice  
**Contact :** yan@iris-nice.fr

---

**PRÊT POUR VALIDATION ET IMPLÉMENTATION** ✅
