# ⏰ AUTOMATISATION TESTS PRA AVEC CRON

## 📅 FRÉQUENCE RECOMMANDÉE

**Pour tests PRA** (selon ISO 22301) :
- ✅ **Mensuel** : 1er jour du mois à 02h00 (recommandé)
- Alternative : Hebdomadaire (dimanche 03h00)
- Alternative : Trimestriel (tous les 3 mois)

---

## 🚀 CONFIGURATION CRON COMPLÈTE

### **OPTION 1 : MENSUEL (Recommandé)**

```bash
# Créer fichier cron
sudo bash -c 'cat > /etc/cron.d/pra-tests << EOF
# Automatisation tests PRA - Mensuel
# Lance le 1er jour de chaque mois à 02h00
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# MIN HEURE JOUR MOIS JOUR_SEMAINE UTILISATEUR COMMANDE
0 2 1 * * root /usr/bin/ansible-playbook /etc/ansible/ansible-pra-tests-ldap-only.yml >> /var/log/pra-tests/cron.log 2>&1
EOF'

# Vérifier création
cat /etc/cron.d/pra-tests

# Activer cron
sudo chmod 644 /etc/cron.d/pra-tests
sudo systemctl restart cron
```

---

### **OPTION 2 : HEBDOMADAIRE**

```bash
# Créer fichier cron
sudo bash -c 'cat > /etc/cron.d/pra-tests << EOF
# Automatisation tests PRA - Hebdomadaire
# Lance chaque dimanche à 03h00
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# MIN HEURE JOUR MOIS JOUR_SEMAINE UTILISATEUR COMMANDE
0 3 * * 0 root /usr/bin/ansible-playbook /etc/ansible/ansible-pra-tests-ldap-only.yml >> /var/log/pra-tests/cron.log 2>&1
EOF'

sudo chmod 644 /etc/cron.d/pra-tests
sudo systemctl restart cron
```

---

### **OPTION 3 : TEST IMMÉDIAT (Toutes les 5 minutes)**

**⚠️ UNIQUEMENT POUR TESTS** (désactiver après validation) :

```bash
# Créer fichier cron TEST
sudo bash -c 'cat > /etc/cron.d/pra-tests << EOF
# TEST - Toutes les 5 minutes
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

# MIN HEURE JOUR MOIS JOUR_SEMAINE UTILISATEUR COMMANDE
*/5 * * * * root /usr/bin/ansible-playbook /etc/ansible/ansible-pra-tests-ldap-only.yml >> /var/log/pra-tests/cron.log 2>&1
EOF'

sudo chmod 644 /etc/cron.d/pra-tests
sudo systemctl restart cron
```

**Après test, passer en MENSUEL** (Option 1)

---

## ✅ VÉRIFICATION CRON CONFIGURÉ

```bash
# 1. Vérifier fichier cron existe
cat /etc/cron.d/pra-tests

# 2. Vérifier service cron actif
systemctl status cron

# 3. Vérifier logs cron système
sudo grep CRON /var/log/syslog | tail -20

# 4. Surveiller exécution en temps réel (attendre 5 min si Option 3)
tail -f /var/log/pra-tests/cron.log
```

---

## 📊 COMMANDES SURVEILLANCE

### **Voir dernière exécution**

```bash
# Log cron
tail -50 /var/log/pra-tests/cron.log

# Dernier PV généré
cat /var/pra/pv/test-ldap-$(date +%Y-%m-%d).txt

# Dernier résultat JSON
cat /var/log/pra-tests/ldap-result-$(date +%Y-%m-%d).json | python3 -m json.tool
```

### **Voir historique complet**

```bash
# Lister tous les PV
ls -lh /var/pra/pv/

# Lister tous les logs JSON
ls -lh /var/log/pra-tests/*.json
```

---

## 🛠️ GESTION CRON

### **Activer cron**

```bash
sudo systemctl enable cron
sudo systemctl start cron
```

### **Désactiver temporairement**

```bash
# Commenter ligne dans fichier
sudo sed -i 's/^0 2/# 0 2/' /etc/cron.d/pra-tests
sudo systemctl restart cron
```

### **Réactiver**

```bash
# Décommenter
sudo sed -i 's/^# 0 2/0 2/' /etc/cron.d/pra-tests
sudo systemctl restart cron
```

### **Supprimer automatisation**

```bash
sudo rm /etc/cron.d/pra-tests
sudo systemctl restart cron
```

---

## 📧 NOTIFICATIONS EMAIL (Optionnel)

Pour recevoir emails si échec (nécessite Postfix configuré) :

```bash
# Installer Postfix
sudo apt install -y postfix mailutils

# Configurer email dans cron
sudo bash -c 'cat > /etc/cron.d/pra-tests << EOF
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=remss@iris-nice.fr

0 2 1 * * root /usr/bin/ansible-playbook /etc/ansible/ansible-pra-tests-ldap-only.yml >> /var/log/pra-tests/cron.log 2>&1 || echo "ÉCHEC TEST PRA" | mail -s "ALERTE PRA" remss@iris-nice.fr
EOF'
```

---

## 🎯 SYNTAXE CRON

```
MIN HEURE JOUR MOIS JOUR_SEMAINE UTILISATEUR COMMANDE

MIN         : 0-59
HEURE       : 0-23
JOUR        : 1-31
MOIS        : 1-12
JOUR_SEMAINE: 0-7 (0 et 7 = dimanche)

Exemples:
0 2 1 * *     = 1er jour du mois à 02h00 (MENSUEL)
0 3 * * 0     = Chaque dimanche à 03h00 (HEBDOMADAIRE)
*/5 * * * *   = Toutes les 5 minutes (TEST)
0 2 1 */3 *   = Tous les 3 mois (TRIMESTRIEL)
30 4 15 * *   = Le 15 de chaque mois à 04h30
```

---

## 📋 CHECKLIST DÉPLOIEMENT

- [ ] Fichier `/etc/cron.d/pra-tests` créé
- [ ] Permissions `644` configurées
- [ ] Service cron redémarré
- [ ] Test immédiat validé (Option 3)
- [ ] Logs `/var/log/pra-tests/cron.log` vérifiés
- [ ] Configuration finale MENSUEL (Option 1)
- [ ] Documentation BTS mise à jour

---

## 🎓 PRÉSENTATION BTS

**À l'oral** :

> *"J'ai automatisé les tests PRA mensuels via cron.*  
> *Le playbook Ansible s'exécute automatiquement le 1er jour*  
> *de chaque mois à 02h00, génère un PV conforme ISO 22301,*  
> *et archive les résultats pour audit sur 5 ans."*

**Démontrer** :
1. Fichier cron : `cat /etc/cron.d/pra-tests`
2. Historique PV : `ls -lh /var/pra/pv/`
3. Logs structurés : `cat /var/log/pra-tests/ldap-result-*.json`

---

## ✅ CONFORMITÉ ISO 22301

**Clause 8.6** : Tests périodiques documentés
- ✅ Fréquence mensuelle (> trimestre requis)
- ✅ PV automatique avec horodatage
- ✅ Archivage 5 ans (`/var/pra/pv/`)
- ✅ Traçabilité complète (JSON + PV)

---

**Choix recommandé pour production : OPTION 1 (Mensuel)**
