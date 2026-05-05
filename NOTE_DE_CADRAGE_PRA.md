# Note de cadrage PRA
## École IRIS Nice — Continuité de service sur 2 serveurs locaux

**Version :** 3.1  
**Date :** 05/05/2026  
**Auteur :** Rémi BEARS (BTS SIO SISR)  
**Statut :** Document de référence

---

## 1. Contexte

L’infrastructure actuelle repose sur des services critiques (OpenLDAP, partages, DNS/DHCP, VMs KVM) dont l’indisponibilité bloque rapidement l’activité pédagogique.

Le projet PRA vise à réduire ce risque en mettant en place une architecture locale à deux serveurs virtuels :

- **SRV-PRA1 (primaire)** : `192.168.99.100`
- **SRV-PRA2 (secondaire)** : `192.168.99.200`

Le principe est simple : en fonctionnement normal, le primaire porte les services ; en cas de panne, le secondaire assure la continuité.

---

## 2. Objet de cette note

Cette note définit :

1. Le périmètre du PRA.
2. L’architecture retenue.
3. Les exigences techniques et opérationnelles.
4. Le plan de mise en œuvre.
5. Les critères de validation.

Elle remplace les formulations redondantes ou trop générales et sert de base de pilotage pour la mise en place réelle.

---

## 3. Périmètre

### 3.1 Inclus

- OpenLDAP
- Partages de fichiers
- DNS / DHCP
- VMs KVM nécessaires à l’activité
- Sauvegarde et restauration automatisées
- Mécanisme de bascule primaire/secondaire

### 3.2 Hors périmètre

- Infrastructure matérielle réseau hors VMs PRA
- Postes utilisateurs
- Services Internet externes (FAI, cloud tiers)

---

## 4. Architecture retenue

### 4.1 Topologie

- Deux VM Debian dédiées au PRA sur le réseau de management.
- Supervision de l’état des nœuds.
- Sauvegardes synchronisées vers le nœud secondaire.
- Adresse de service virtuelle pour éviter les changements côté clients.

### 4.2 Fonctionnement

1. Les services critiques sont actifs sur SRV-PRA1.
2. SRV-PRA2 reste prêt à reprendre.
3. En cas de perte du primaire, la bascule s’effectue vers le secondaire.
4. Après incident, retour au nominal avec resynchronisation contrôlée.

---

## 5. Exigences

### 5.1 Exigences de service

- Disponibilité des services critiques après panne du primaire.
- Procédure de reprise exécutable par le responsable technique.
- Traçabilité des tests de reprise dans des PV datés.

### 5.2 Exigences techniques

- Cluster local avec mécanisme de bascule.
- Réplication des données critiques (LDAP et partages).
- Sauvegardes versionnées.
- Scripts et playbooks centralisés dans le dépôt.

---

## 6. Plan de mise en œuvre

### Phase 1 — Préparation des serveurs

- Création des 2 VM.
- Configuration IP, SSH, droits administrateur, NTP.
- Vérification de la connectivité inter-nœuds.

### Phase 2 — Installation des services

- Déploiement des services critiques.
- Uniformisation des chemins de données et journaux.
- Mise en place des sauvegardes initiales.

### Phase 3 — Bascule

- Configuration du mécanisme de bascule.
- Mise en place de l’adresse virtuelle de service.
- Définition de l’ordre de démarrage et des dépendances.

### Phase 4 — Automatisation Ansible

- Inventaire 2 nœuds.
- Playbook d’installation.
- Playbook de test de bascule.
- Playbook de restauration.

### Phase 5 — Validation

- Test de perte de SRV-PRA1.
- Validation de la reprise sur SRV-PRA2.
- Vérification de cohérence des données.
- Rédaction et archivage des PV.

---

## 7. Critères d’acceptation

Le dispositif est considéré validé si :

1. La bascule fonctionne sans interruption majeure de service.
2. Les données LDAP restent cohérentes après bascule.
3. Les procédures sont rejouables à l’identique.
4. Les résultats de test sont documentés et signés.

---

## 8. Documents de référence du projet

1. `NOTE_DE_CADRAGE_PRA.md` (document principal)
2. `INVENTAIRE_ACTIFS_CRITIQUES.md`
3. `DEFINITION_RPO_RTO.md`
4. `PRA_COMPLET.md`
5. `PROCEDURE_EXECUTABLE_RESTORE_OPENLDAP.md`
6. `PROCEDURE_EXECUTABLE_RESTORE_VM_KVM.md`
7. `PV_TESTS_RESTAURATION.md`

---

## 9. Prochaine étape

Déployer la configuration HA sur les deux VM, puis exécuter un test complet de bascule avec génération automatique du PV.

---

## 10. Dossier de présentation jury (ordre conseillé)

Pour la soutenance BTS, utiliser cet ordre :

1. `NOTE_DE_CADRAGE_PRA.md` (contexte, cible, plan).
2. `PRA_COMPLET.md` (procédures opérationnelles).
3. `PV_TESTS_RESTAURATION.md` (registre des preuves).
4. `PV-Test-VM-20260407-RBEARS.md` (preuve détaillée d’un test réel).
