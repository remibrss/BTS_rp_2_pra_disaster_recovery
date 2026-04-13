# BENCHMARK SOLUTIONS AUTOMATISATION PRA

**Contexte** : Proposition d'automatisation pour tests PRA périodiques (uniquement)  
**Date** : 08/04/2026  
**Auteur** : Rémi BEARS (BTS SIO SISR)  
**Version** : 2.0 - **Solution finale : Ansible + cron uniquement**

> **Note** : Après validation, seule l'automatisation des tests PRA est requise.  
> La surveillance de disponibilité annuelle (SLA) n'est pas demandée pour ce projet.

---

## 1. AUTOMATISATION TESTS PRA MENSUELS

### Objectif
Automatiser les tests de restauration (VM KVM + OpenLDAP) avec génération automatique de PV de test.

### Solutions comparées

| Critère | Ansible + cron | Bash + cron | Python + APScheduler |
|---------|----------------|-------------|---------------------|
| **Idempotence** | ✅ Natif (modules libvirt) | ❌ Manuel (risque rejeu) | ⚠️ Avec code custom |
| **Gestion erreurs** | ✅ `failed_when`, `rescue` | ❌ `trap`, `set -e` manuel | ✅ `try/except` natif |
| **Génération PV** | ✅ Jinja2 templates | ⚠️ Heredoc (limité) | ✅ Jinja2 via pip |
| **Modules système** | ✅ `community.libvirt`, `systemd` | ❌ Commandes CLI | ✅ `libvirt-python` |
| **Logs structurés** | ✅ JSON natif | ❌ Texte brut | ✅ JSON via logging |
| **Maintenabilité** | ✅ YAML lisible | ❌ Difficile >500 lignes | ✅ POO, modules |
| **Dépendances** | ⚠️ `apt install ansible` | ✅ Natif Linux | ⚠️ `pip install` |
| **Performance** | ⚠️ Overhead Python (~2s) | ✅ Natif (~0.5s) | ⚠️ Interprété (~1.5s) |
| **Courbe apprentissage** | ⚠️ YAML + modules (2-3h) | ✅ Bash connu (30min) | ⚠️ Libs Python (2h) |
| **Valorisation CV** | ✅ DevOps standard | ❌ Basique | ✅ Moderne |
| **Coût** | 0€ | 0€ | 0€ |
| **Temps setup** | 3h | 1h | 4h |
| **Score** | **9/10** | 6/10 | 7/10 |

### Avantages / Inconvénients détaillés

#### ANSIBLE + cron (RECOMMANDÉ)

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| Idempotent : peut rejouer test sans risque corruption | Installation nécessaire : `apt install ansible` |
| Modules libvirt intégrés : `virt` community collection | Syntaxe YAML à apprendre (2-3h formation) |
| Templates Jinja2 : génération PV automatique | Plus lent que bash pur (overhead Python) |
| Gestion erreurs native : `failed_when`, `ignore_errors`, `rescue` | Config initiale 2-3h (playbook + templates) |
| Standard industrie : valorisable sur CV BTS SIO | Documentation dispersée (Ansible Galaxy) |
| Logs structurés JSON : parsing facile | |

**Exemple technique** :
```yaml
- name: Test restauration VM
  community.libvirt.virt:
    command: restore
    state: running
    name: vm-etudiant-01
    xml: /backup/vm-etudiant-01.xml
  register: result
  failed_when: result.rc != 0
```

#### Bash + cron

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| Ultra simple : pas de dépendances externes | Pas idempotent : risque doublon si rejeu |
| Rapide à coder : MVP en 1-2h | Gestion erreurs manuelle : `trap EXIT`, `set -euo pipefail` |
| Natif Linux : déjà installé sur Debian 13 | Génération PV via heredoc : limité, escaping complexe |
| Performance maximale : ~500ms vs 2s Ansible | Difficile à maintenir au-delà de 500 lignes |
| Débug facile : `set -x`, `bash -x script.sh` | Peu valorisable CV : niveau junior |

**Exemple technique** :
```bash
virsh restore /backup/vm-etudiant-01.xml || {
  echo "ERREUR restauration VM" >&2
  exit 1
}
```

#### Python + APScheduler

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| Langage moderne : POO, async/await | Dépendances pip : `libvirt-python`, `APScheduler`, `Jinja2` |
| Bibliothèques riches : `libvirt-python`, `jinja2` | Performance < bash : interprété (~1.5s overhead) |
| Planification flexible : `IntervalTrigger`, `CronTrigger` | Daemon à superviser : service systemd custom |
| Tests unitaires faciles : pytest, mock | Code verbeux vs Ansible : 300 lignes pour même résultat |

**Exemple technique** :
```python
import libvirt
conn = libvirt.open('qemu:///system')
dom = conn.restoreFlags('/backup/vm-etudiant-01.xml')
```

---

## 2. CALCUL DISPONIBILITÉ ANNUELLE (SLA)

### Objectif
Calculer et visualiser la disponibilité annuelle des services critiques (AD/LDAP, VMs, supervision).

### Solutions comparées

| Critère | Prometheus + Grafana | InfluxDB + Grafana | Zabbix | Bash + logs |
|---------|---------------------|-------------------|--------|-------------|
| **Installation** | ✅ **Déjà maîtrisé** | ⚠️ 2 services (6h) | ⚠️ Jamais installé (4h) | ✅ Natif |
| **Rétention** | ✅ Config 365j (storage.tsdb) | ✅ Automatique (policies) | ✅ 365j configurable | ❌ Fichier géant |
| **Calcul SLA** | ✅ PromQL natif | ✅ Automatique (InfluxQL) | ⚠️ Semi-auto (API) | ❌ Manuel (grep) |
| **Graphiques** | ✅ Publication-ready | ✅ Publication-ready | ❌ Moches (PhP 2006) | ❌ Aucun |
| **Alertes** | ✅ Alertmanager | ✅ Intégrées Grafana | ✅ Email natif | ⚠️ `mail` basique |
| **Time-series** | ✅ Optimisé | ✅ Optimisé (100x rapide) | ⚠️ MySQL backend | ❌ Texte brut |
| **API REST** | ✅ Natif | ✅ Natif | ✅ Natif | ❌ Aucune |
| **RAM** | 400 MB (256+144) | 500 MB (256+256) | 256 MB | 0 MB |
| **Collecte données** | ✅ **Exporters déjà connus** | ⚠️ Scripts custom | ✅ Items natifs | ⚠️ Cron ping |
| **Courbe apprentissage** | ✅ **0h (déjà fait)** | ⚠️ InfluxQL + panels (6h) | ⚠️ UI complexe (4h) | ✅ Immédiat |
| **Expérience acquise** | ✅ **OUI (déjà installé)** | ❌ Non | ❌ Non | ✅ Basique |
| **Coût** | 0€ | 0€ | 0€ | 0€ |
| **Temps setup** | **2h** (exporters custom) | 6h | 4h | 30min |
| **Score global** | **9/10** | 8/10 | 6/10 | 3/10 |

### Avantages / Inconvénients détaillés

#### Prometheus + Grafana (RECOMMANDÉ - DÉJÀ MAÎTRISÉ)

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| **DÉJÀ MAÎTRISÉ** : expérience pratique acquise | Exporters custom : node_exporter, libvirt_exporter, openldap_exporter |
| Dashboards Grafana : publication-ready (oral BTS) | Rétention 365j : config `storage.tsdb.retention.time=365d` nécessaire |
| PromQL puissant : calcul SLA natif `avg_over_time()` | RAM 400 MB : Prometheus 256 + Grafana 144 MB |
| Alertmanager : routing email/Slack configuré | Setup initial : 2h (exporters + scrape configs) |
| Pull model : pas d'agent lourd sur VMs | Courbe apprentissage PromQL : déjà fait ✅ |
| Standard cloud-native : valorisable CV DevOps | |
| Grafana interactif : zoom, annotations, drill-down | |

**Exemple technique** :
```yaml
# prometheus.yml - Scrape config
scrape_configs:
  - job_name: 'openldap'
    static_configs:
      - targets: ['localhost:9330']  # openldap_exporter
  - job_name: 'libvirt'
    static_configs:
      - targets: ['localhost:9177']  # libvirt_exporter
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']  # node_exporter
```

**PromQL calcul SLA** :
```promql
# SLA OpenLDAP sur 365 jours
avg_over_time(up{job="openldap"}[365d]) * 100

# Disponibilité par service
(1 - (sum(rate(up{job="openldap"}[365d] == 0)) / 
      sum(rate(up{job="openldap"}[365d])))) * 100
```

**Exporters à installer** :
| Service | Exporter | Port | Métriques clés |
|---------|----------|------|----------------|
| OpenLDAP | `openldap_exporter` | 9330 | `openldap_up`, `openldap_bind` |
| VM KVM | `libvirt_exporter` | 9177 | `libvirt_domain_state`, `libvirt_domain_info_cpu_time_seconds_total` |
| Système | `node_exporter` | 9100 | `node_systemd_unit_state`, `node_time_seconds` |

#### InfluxDB + Grafana (RECOMMANDÉ LONG TERME)

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| Base time-series optimisée : requêtes 100x plus rapides | Installation 2 services : InfluxDB + Grafana |
| Dashboards Grafana : publication-ready (oral BTS) | RAM ~500 MB : 256 MB InfluxDB + 256 MB Grafana |
| Calcul SLA automatique : continuous queries InfluxQL | Configuration complexe : datasources, panels, alertes |
| Rétention automatique : policies (365j + archivage) | Scripts collecte custom : Telegraf ou Python |
| Alertes intégrées : notifications Slack/email | Courbe apprentissage : InfluxQL + panel config (6h) |
| Interactif : zoom, drill-down, annotations | |
| API REST : queries programmables | |

**Exemple technique** :
```sql
-- Calcul SLA OpenLDAP sur 365 jours
SELECT (SUM("uptime") / COUNT(*)) * 100 AS sla
FROM "service_status"
WHERE "service" = 'openldap'
  AND time > now() - 365d
```

**Architecture collecte** :
```
┌─────────────┐    ┌──────────────┐    ┌──────────────┐
│ Python      │───>│ InfluxDB     │<───│ Grafana      │
│ daemon      │    │ (time-series)│    │ (dashboards) │
│ (ping + ps) │    │   port 8086  │    │  port 3000   │
└─────────────┘    └──────────────┘    └──────────────┘
```

#### Zabbix

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| Items natifs : `system.uptime`, `icmpping`, `systemd.unit` | **JAMAIS INSTALLÉ** : 4h installation + config |
| Historique 365j : configurable dans Housekeeping | UI vieillotte : PhP 2006, interface chargée |
| Alertes email : intégrées | Calcul SLA semi-automatique : scripts API requis |
| RAM faible : 256 MB | Graphiques moches : pas publication-ready (oral BTS) |
| API REST : export JSON facile | Pas optimisé time-series : MySQL backend (lent) |
|  | Courbe apprentissage : 4h (UI complexe) |

**Exemple technique** :
```bash
# Calcul SLA via API Zabbix
curl -X POST http://localhost/zabbix/api_jsonrpc.php \
  -d '{"jsonrpc":"2.0","method":"sla.get","params":{"itemids":["12345"],"time_from":1640995200},"id":1}'
```

#### Bash + logs

| ✅ Avantages | ❌ Inconvénients |
|-------------|------------------|
| Ultra simple : cron + ping + logger | Pas d'agrégation : fichier log géant (365 * 1440 lignes) |
| Pas de dépendances : natif Linux | Calcul SLA manuel : grep + wc + bc |
| Logs texte lisibles : `/var/log/sla.log` | Pas de graphiques : Excel manuel ou gnuplot moche |
| Immédiat : 30 min setup | Alertes basiques : if [ ] + mail |
|  | Pas valorisable BTS : niveau débutant |

**Exemple technique** :
```bash
# Calcul SLA manuel
uptime=$(grep -c "OK" /var/log/sla.log)
total=$(wc -l < /var/log/sla.log)
echo "scale=2; ($uptime / $total) * 100" | bc
```

---

## 3. RECOMMANDATION FINALE

### Stack technique recommandée

| Composant | Solution | Justification technique |
|-----------|----------|------------------------|
| **Automatisation tests PRA** | **Ansible + cron** | Idempotent + PV auto + valorisable CV BTS |

> **Note** : Monitoring de disponibilité annuelle **NON REQUIS** pour ce projet.

### Justification détaillée

#### Pourquoi Ansible (tests PRA) ?

| Critère | Ansible | Bash | Justification |
|---------|---------|------|---------------|
| **Idempotence** | ⭐⭐⭐⭐⭐ | ⭐ | Rejouer test sans risque corruption données |
| **Gestion erreurs** | ⭐⭐⭐⭐⭐ | ⭐⭐ | `rescue` vs `trap` manuel |
| **Templates PV** | ⭐⭐⭐⭐⭐ | ⭐⭐ | Jinja2 vs heredoc limité |
| **Maintenabilité** | ⭐⭐⭐⭐ | ⭐ | YAML lisible vs bash 500+ lignes |
| **Valorisation CV** | ⭐⭐⭐⭐⭐ | ⭐⭐ | DevOps standard vs basique |
| **Performance** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 2s vs 0.5s (négligeable tests mensuels) |
| **Simplicité** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | YAML 2h vs bash 30min (ROI long terme) |
| **SCORE TOTAL** | **31/40** | **21/40** | **Ansible gagne** |

**Décision** : Ansible pour projet BTS professionnel (maintenabilité + valorisation).

### Budget et délais

| Phase | Temps | Coût | Ressources |
|-------|-------|------|------------|
| **Phase 1 : Playbook Ansible** | 2h | 0€ | `apt install ansible`, playbook tests VM + LDAP |
| **Phase 2 : Templates PV Jinja2** | 1h | 0€ | Templates génération automatique PV |
| **Phase 3 : Cron mensuel + tests** | 30min | 0€ | Crontab config + test complet |
| **TOTAL MVP** | **3h30** | **0€** | Ansible + cron uniquement |

### Compétences acquises (valorisables BTS SIO)

| Compétence | Niveau | Certification possible |
|------------|--------|----------------------|
| Ansible (IaC) | Intermédiaire | Red Hat Certified Specialist |
| Jinja2 (templates) | Débutant | - |
| YAML (configuration) | Intermédiaire | - |
| Cron (planification) | Débutant | - |
| DevOps (tests automatisés) | Débutant | - |

---

## 3. ALTERNATIVES ÉCARTÉES

### Pourquoi PAS Jenkins ?

| Raison | Explication technique |
|--------|----------------------|
| Overkill | CI/CD pour pipelines applicatifs, pas orchestration système |
| Complexité | Installation JRE + config plugins (8h vs 3h Ansible) |
| RAM | 512 MB minimum (vs 0 MB cron) |
| Cas d'usage | Tests unitaires code, pas tests PRA infrastructure |

### Pourquoi PAS Kubernetes CronJob ?

| Raison | Explication technique |
|--------|----------------------|
| Infrastructure | Pas de cluster K8s à IRIS Nice (1 serveur physique) |
| Complexité | Déployer K8s pour 1 tâche cron = anti-pattern |
| Overhead | 2 GB RAM (control plane) vs 0 MB cron |

### Pourquoi PAS monitoring SLA (Prometheus/Zabbix/InfluxDB) ?

| Raison | Explication technique |
|--------|----------------------|
| Hors périmètre | Validation projet : automatisation tests PRA uniquement |
| Complexité | Setup monitoring 2-6h vs besoins réels |
| Budget temps | Concentration sur MVP Ansible (3h30) |

---

## 4. CONCLUSION

### Synthèse

| Besoin | Solution recommandée | Temps | Coût |
|--------|---------------------|-------|------|
| Tests PRA automatisés | Ansible + cron (mensuel) | 3h30 | 0€ |
| **TOTAL MVP** | **Ansible + cron uniquement** | **3h30** | **0€** |

### Critères de succès

| Indicateur | Cible | Mesure |
|------------|-------|--------|
| Tests PRA mensuels | 12/an | Logs Ansible `/var/log/pra-tests/` |
| Génération PV auto | 100% | Templates Jinja2 |
| Taux succès restauration VM | >95% | RTO <4h validé |
| Taux succès restauration LDAP | >95% | RTO <2h validé |
| Conformité ISO 22301 | Clause 8.6 | Archivage PV 5 ans |

### Livrables attendus

1. **Playbook Ansible** : `/etc/ansible/pra-tests.yml` (200 lignes YAML)
2. **Templates PV** : `/etc/ansible/templates/pv-test-*.md.j2` (50 lignes Jinja2)
3. **Crontab** : `/etc/cron.d/pra-tests` (exécution 1er jour du mois 02h00)
4. **Logs** : `/var/log/pra-tests/YYYY-MM-DD.log` (JSON structuré)
5. **Documentation** : Procédure exploitation (3 pages)

---

**Document rédigé par** : Rémi BEARS  
**École** : IRIS Nice (Mediaschool)  
**Formation** : BTS SIO option SISR  
**Date** : 08/04/2026  
**Référence** : RP-02 Plan de Reprise d'Activité
