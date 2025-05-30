# **0. Introduction à l'infrastructure**

L'infrastructure analysée est composée de 6 éléments :

**5 conteneurs** :  
- DNS (BIND9)  
- Serveur Web (NGINX)  
- PHP  
- Base de données (MariaDB)  
- Serveur mail (docker-mailserver)

Et un pare-feu installé directement sur l’hôte.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d36aa867-13ea-4a8d-b26e-ef2993bea865" alt="Shéma Réseaux VPS" width="300">
</p>

### Description du schéma
Le schéma représente un VPS et les services (conteneurs Docker) qu'il héberge.
Pour chaque conteneur, nous avons :

* Son FQDN (s’il y a lieu)
* Ses ports publiés et ouverts
* Son nom de conteneur

Nous pouvons aussi voir les différents réseaux qui isolent les communications des conteneurs.
Le premier, **Zone DMZ**, permet la communication entre DNS, Nginx et PHP.
Le deuxième, **Zone DB**, permet la communication entre PHP et MariaDB.
Cette organisation permet à nos services sensibles (MariaDB) d’être plus isolés et de ne pas être directement ouverts sur la machine à porté de vulnérabilité.

En ce qui concerne **MailServer**, il ne nécessite pas de communication avec les autres conteneurs. Il est donc isolé.

Et tous ces conteneurs se trouvent derrière un pare-feu (UFW) ne laissant passer que les ports autorisés.

Tout cela se trouve dans l'hôte, qui lui-même est directement connecté à Internet.


# **1. Liste des biens à protéger**

| Bien | Type de bien | Description | Importance (Haute/Moyenne/Basse) |
|------|--------------|-------------|-----------------------------------|
| **Serveur VPS** | Physique/Logique | Serveur hébergeant les différents services (web, mail, DNS) | Haute |
| **Accès SSH** | Logique | Point d’entrée pour l’administration du serveur | Haute |
| **Zone DNS** | Logique | Enregistrements DNS pour les domaines hébergés | Haute |
| **Base de données** | Logique | Contient les données applicatives (ex. : utilisateurs, contenus) | Haute |
| **Code source des sites web** | Logique | Fichiers PHP hébergés sur le serveur | Basse |
| **Service web** | Logique | Sert les pages web accessibles par les utilisateurs | Basse |
| **Comptes utilisateurs** | Immatériel | Identifiants des utilisateurs, clients ou admins | Haute |
| **Mails envoyés/reçus** | Logique | Contenu des communications mail, potentiellement sensibles | Haute |
| **Réputation de l’organisation** | Immatériel | Impact potentiel si services web/mail sont compromis ou utilisés à des fins malveillantes (spam, phishing) | Haute |
| **Certificats TLS/SSL** | Logique | Assurent le chiffrement des communications | Moyenne |
| **Sauvegardes** | Logique | Permettent de restaurer en cas d’attaque ou de perte de données | Haute |

## Classement par ordre de priorité

1. Accès SSH
2. Base de données
3. Mails envoyés/reçus
4. Réputation de l’organisation
5. Sauvegardes 
6. Zone DNS
7. Serveur VPS
8. Comptes utilisateurs
9. Certificats SSL
10. Service web
11. Code source des sites web

# **2. Vulnérabilités et menaces**

L’analyse ci-dessous repose sur les biens identifiés à l’étape précédente et prend en compte les trois piliers de la sécurité de l’information : **Confidentialité**, **Intégrité** et **Disponibilité** (le modèle CIA).

## Légende

- **C** : Confidentialité  
- **I** : Intégrité  
- **D** : Disponibilité

---

## **1. Accès SSH**



| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Connexions autorisées avec clé ou avec mot de passe | Divulgation de clé de connexion ou du mot de passe | Accès non autorisé au VPS, fuite de données, confidentialité des utilisateurs compromise, Indisponibilité du service suite à une intrusion non autorisée |
| I | Mauvais contrôle des accès / sudo | Perte du contrôle des permissions | Effacement accidentel des données utilisateurs, panne de service |
| D | Port SSH exposé sans protection | Tentatives de connexion non voulues, déni de service, brut force sans limite | Saturation du service SSH, panne partielle ou totale du serveur, Indisponibilité du service suite à une intrusion non autorisée (brut force) |



---

## **2. Base de données**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Données non chiffrées | Vol & lecture possible directement sans protection des données sensibles si injection SQL / dump de la db | Exploitation de données sensible de l'utilisateur en cas de dataleak
| I | Absence de validation des entrées | Injection SQL, altération des données | Utilisation d’injections pour exécuter du code malveillant côté client
| D | Pas de réplication ni de sauvegarde | Perte totale en cas de panne, d'erreur ou d’attaque | Perte des données importantes ou altération des données utilisateur, obligeant à des actions fastidieuses comme la reconfiguration du compte

---

## **3. Service mail**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Mails envoyés sans chiffrement | Interception des communications | Espionnage, récupération d’informations confidentielles
| I | Mauvaise configuration SPF/DKIM/DMARC | Falsification de mails | Usurpation d'identité via l'envoi de faux mails (SPAM, phishing)
| D | Serveur SMTP ouvert ou mal sécurisé | Utilisé comme relais de spam, risque de blacklistage | Perte de réputation du domaine, interruption du service

---

## **4. Réputation de l’organisation**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Fuite de données sensibles (utilisateurs, mails, mots de passe) | Perte de confiance des utilisateurs, impact médiatique | Perte de client, perte financière
| I | Défiguration du site web, envoi de mails frauduleux | L’image de l’organisation est associée à des activités malveillantes (phishing, escroquerie) | Perte de client, perte financière
| D | Pannes fréquentes, services inaccessibles (web, mail, DNS) | Utilisateurs mécontents, mauvaise réputation en ligne | Perte de client, perte financière

---

## **5. Sauvegardes**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Sauvegardes non chiffrées ou stockées localement | Accès non autorisé ou vol | Exploitation de données sensible de l'utilisateur en cas de dataleak
| I | Aucune vérification d’intégrité | Données altérées sans possibilité de restauration fiable | Propagation d’erreurs dans les systèmes & Risque de sécurité
| D | Sauvegardes absentes ou non testées | Perte définitive de données après incident | Perte des données importantes ou altération des données utilisateur


## **6. Zone DNS**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Zone DNS modifiable sans authentification forte, sans DNSSEC | Redirection malveillante des noms de domaine | Détournement du DNS pour rediriger les utilisateurs
| I | Modification non autorisée des enregistrements | Empoisonnement DNS | Détournement du DNS pour rediriger les utilisateurs
| D | Serveur DNS mal configuré ou vulnérable | Rupture du service DNS | Indisponibilité du site web

---

## **7. Serveur VPS**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Mots de passe faibles du compte administrateur VPS | Prise de contrôle du serveur | Piratage du VPS via un mot de passe SSH faible
| I | Système d’exploitation ou services non mis à jour | Altération ou compromission via vulnérabilité connue | Piratage du VPS par exploitation d’une faille non corrigée
| D | Serveur VPS hors service | Indisponibilité totale du serveur |

---

## **8. Comptes utilisateurs**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Mots de passe stockés en clair ou trop faibles | Vol d’identité, accès non autorisé |Exploitation de données sensible de l'utilisateur en cas de dataleak
| I | Absence de contrôle des accès | Usurpation ou modification de privilèges | Perte d’intégrité du site, compromission de l’image de l’entreprise, risque pour la sécurité des clients
| D | Absence de système de réinitialisation fiable | Utilisateur bloqué ou abus possible via spam de demandes de réinitialisation | Indisponibilité du site web

---

## **9. Certificats TLS/SSL**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Certificats TLS/SSL expirés | Risque d’attaque de type MITM (man-in-the-middle) & gros warning sur le navigateur du client, créant de la confusion et de la méfiance | Perte de confiance chez le client ou client en danger à cause de le non encryptions des données.
| I | Mauvaise gestion du renouvellement ou usage inadapté | Dégradation de la confiance des utilisateurs | Perte de confiance chez le client ou client en danger à cause de le non encryptions des données.
| D | Erreur de configuration (ex : HTTPS désactivé) | Site considéré comme non sécurisé, perte de trafic | Perte de confiance chez le client ou client en danger à cause de le non encryptions des données.

---

## **10. Service web (Apache/Nginx)**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Mauvaise configuration SSL | Interception du trafic (MITM) | Perte de confiance chez le client ou client en danger à cause de le non encryptions des données.
| I | Mauvaise configuration des permissions | Défigurations, attaques sur le contenu | Perte d’intégrité du site, compromission de l’image de l’entreprise, risque pour la sécurité des clients
| D | Failles non corrigées (DoS via HTTP, CVE connues) | Indisponibilité du site | Piratage du VPS par exploitation d’une faille non corrigée

---

## **11. Code source des sites web**
| CID | Vulnérabilités | Menaces | Risque associé | 
|-----|----------------|---------|---------|
| C | Dépôt public ou exposé par erreur | Révélation d’informations sensibles (mots de passe, configurations) | Piratage du VPS via divulgation de clé de connexion ou du mot de passe
| I | Failles de sécurité dans le code | Modification du site ou attaque contre les utilisateurs | Utilisation d’injections pour leak des données & Utilisation d’injections pour exécuter du code malveillant côté client
| D | Dépendances obsolètes ou non maintenues | Plantage ou indisponibilité du service | Problème de stabilité, mauvaise expérience utilisateur, service non disponible

# **3. Analyse des risques**

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
|---:|--------|-------------|--------|-----------------------|----------------|
| 1a | Piratage du VPS via divulgation de clé de connexion ou du mot de passe | Faible| Fort (prise de contrôle du serveur) | Élevé | Authentification par clé SSH et mot de passe combinés + Rotation régulière du mot de passe |
| 1b | Piratage du VPS via un mot de passe SSH faible | Moyenne | Fort (prise de contrôle du serveur) | Élevé | Authentification par clé SSH, désactivation du compte root, fail2ban |
| 1c | Piratage du VPS par exploitation d’une faille non corrigée | Moyenne | Fort (prise de contrôle du serveur) | Élevé | Mettre en place des mises à jour régulières & scanner régulièrement les vulnérabilités avec un soft exemple (Nessus)|
| 2 | Détournement du DNS pour rediriger les utilisateurs | Moyenne | Fort (redirection des utilisateurs vers un faux site) | Élevé | DNSSEC, sécurisation de la configuration BIND |
| 3a | Utilisation d’injections pour leak des données | Moyenne | Extrême | Moyen | Échappement des entrées utilisateurs, utilisation d’un ORM |
| 3b | Utilisation d’injections pour exécuter du code malveillant côté client  | Moyenne | Extrême (perte de confiance des utilisateurs, réputation de l'entreprise, utilisateurs en danger, attaque en justice, amende) | Moyen | Échappement des entrées utilisateurs, utilisation d’un ORM |
| 4 | Fuite de mails due à une mauvaise configuration SMTP | Faible | Moyen (perte de confidentialité) | Moyen | Configuration stricte de Postfix/Dovecot, TLS, SPF/DKIM/DMARC |
| 5 | Perte de données de la base due à un crash du VPS | Moyenne | Fort | Élevé | Sauvegarde automatique de la base + export régulier hors du site |
| 6a | Indisponibilité du site web (attaque DNS) | Faible | Fort | Moyen | DNSSEC, sécurisation de la configuration BIND, surveiller les requêtes DNS |
| 6b | Indisponibilité du site web (attaque DDoS ou crash PHP) | Faible | Fort (site inaccessible, perte d’image) | Moyen | Surveillance, redémarrage automatique, limitation des requêtes |
| 7 | Usurpation d'identité via l'envoi de faux mails (SPAM, phishing) | Faible | Haut | Faible à moyen | Mise en place de SPF, DKIM et DMARC |
| 8 | Mauvaise configuration DNS rendant les services inaccessibles | Moyenne | Moyen | Moyen | Vérifications régulières, supervision DNS |
| 9 | Exploitation de données sensible de l'utilisateur en cas de dataleak | Moyenne | Extrême (perte de confiance des utilisateurs, réputation de l'entreprise, utilisateurs en danger, attaque en justice, amende) | Moyen | Hachage des données sensibles (mot de passe & carte de crédit) |
| 10 | Perte des données importantes ou altération des données utilisateur | Moyenne | Moyen | Moyen | Faire des backups sur plusieurs supports, de façon automatisée et testée |
| 11 | Espionnage, récupération d’informations confidentielles en exploitant un service mail non encrypté | Moyenne | Moyen | Moyen | Utiliser le chiffrement des mails |
| 12 | Perte de réputation du domaine, interruption du service | Moyenne | Moyen | Moyen | filtre mails destinés à votre domaine uniquement & authentification SMTP |
| 13 | Absence de vérification d’intégrité des données | Propagation d’erreurs dans les systèmes, exécution de données altérées, risques de sécurité | Faible | Moyen | Moyen | Mettre en place des mécanismes d’intégrité (hash, signature, contrôle de version, sauvegardes vérifiées)
| 14 | Données non chiffrées en raison d’une mauvaise configuration ou de certificats expirés | Perte de confiance des clients, exposition de données sensibles | Faible | Moyen | Moyen | Mettre en place une gestion automatique des certificats (Let’s Encrypt, Certbot), surveiller leur expiration, vérifier régulièrement la configuration TLS/SSL
| 15 | Perte d’intégrité du site, compromission de l’image de l’entreprise, risque pour la sécurité des clients à cause d'une modification des fichiers de configuration du a des droits mal géré en cas de compromission du serveur web | Perte de confiance des clients, exposition de données sensibles | Faible | Moyen | Moyen | Mettre en place un système de permissions strictes exemple :ro
| 16 | Instabilité du service causée par des dépendances obsolètes ou non maintenues | Problèmes de stabilité, mauvaise expérience utilisateur, indisponibilité du service | Faible | Moyen | Moyen | Mettre en place une gestion rigoureuse des dépendances : veille technologique, mises à jour régulières, outils de gestion de vulnérabilités




---

# **4. Contre-mesures**

Une fois les risques évalués, nous devons adopter des contre-mesures efficaces pour y faire face.

Ces contre-mesures peuvent être classées selon trois grandes catégories : **les personnes, les éléments physiques et les éléments informatiques.**

---

## **Contre-mesures sur les personnes**
La sécurité passe avant tout par la sensibilisation et la bonne formation des utilisateurs et administrateurs. Il est donc nécessaire de :
- Mettre en place une **politique stricte sur les mots de passe** (longueur minimale, complexité, changement régulier).
- **Sensibiliser aux risques de phishing**, notamment pour les services de messagerie.
- Former les utilisateurs aux **bonnes pratiques d’administration** (connexion en SSH uniquement avec des clés, ne pas utiliser le compte root, etc.).
- Documenter les procédures de sauvegarde, de restauration et d’intervention en cas d’incident.

---

## **Contre-mesures sur les éléments physiques**
- Restreindre l’**accès physique aux machines** (VPS).
- Posséder plusieurs VPS chez différents fournisseurs et sur différents sites (ex. : incident de type incendie chez OVH).

---

## **Contre-mesures sur les éléments informatiques**
La majorité des contre-mesures concerne les machines, les logiciels et les services réseau :
- **VPS** :
  - Activation du **pare-feu (UFW)**.
  - Désactivation du login root, **authentification par clé SSH**, installation de **Fail2ban**.
- **DNS** :
  - Sécurisation de la configuration de BIND ou Unbound, application de **DNSSEC**.
  - Surveillance des fichiers de zone et journalisation.
- **Web et base de données** :
  - Validation et échappement des entrées utilisateur.
  - Configuration correcte des permissions sur la base de données (utilisateur avec accès limité).
  - Sécurisation des accès à phpMyAdmin, si utilisé.
- **Mail** :
  - Mise en place de **TLS**, **SPF**, **DKIM** et **DMARC**.
  - Filtrage des ports inutiles (par ex. : SMTP ouvert uniquement si nécessaire).
  - Surveillance des journaux pour détecter les abus ou erreurs.

---

## **Suivi des contre-mesures**

La mise en œuvre d’une contre-mesure ne suffit pas à garantir la sécurité sur le long terme. Pour être réellement efficace, chaque mesure doit être suivie dans le temps à travers plusieurs actions structurées et rigoureuses :

---

## **Validation lors du déploiement**
Avant de considérer une contre-mesure comme effective, il faut valider son bon fonctionnement :
- **Test SSH** : s'assurer que la connexion au VPS ne fonctionne qu'avec une clé privée et que le mot de passe est désactivé.
- **Test du pare-feu** : vérifier que seuls les ports nécessaires sont ouverts (par exemple 80/443 pour le web, 53 pour le DNS, 25/587/993 pour les mails).
- **Vérification DNSSEC** : tester que la signature des zones DNS fonctionne avec un outil comme `dig +dnssec`.
- **Simulation d’injection SQL** : tester un formulaire avec des caractères spéciaux pour vérifier la bonne protection de la base de données.

---

## **Documentation claire et accessible**
La documentation est essentielle pour assurer la continuité en cas de changement d’administrateur :
- **Procédures pas à pas** pour l’installation, la configuration et la mise à jour des services.
- **Fiches de configuration** pour chaque machine/service (ex. : `/etc/ssh/sshd_config`, `/etc/bind/named.conf.options`, `nginx.conf`, etc.).
- **Inventaire des services et des ports utilisés**, avec un schéma réseau si possible.

---

## **Maintenance régulière**
Une contre-mesure non maintenue perd en efficacité, voire devient une vulnérabilité :
- **Mises à jour système automatiques** ou planifiées régulièrement (via `unattended-upgrades`, `apt`, `dnf`, etc.).
- **Mises à jour des applications** (ex. : PHP, MariaDB/MySQL, Postfix, Dovecot) pour éviter les failles critiques (CVE).
- **Revue périodique de la configuration** (ex. : s’assurer que les règles Fail2ban sont toujours actives).

---

## **Monitoring actif**
La surveillance continue permet de détecter rapidement les anomalies ou tentatives d’attaque :
- **Surveillance des journaux** :
  - `/var/log/auth.log` pour SSH et les tentatives de connexion.
  - `/var/log/mysql/error.log` pour la base de données.
  - `/var/log/mail.log` pour le serveur de messagerie.
- **Utilisation d’outils de supervision** :
  - **Prometheus + Grafana** pour suivre la charge serveur, les accès, l’espace disque, etc.
  - **Logwatch / Rsyslog** pour des rapports automatiques des journaux critiques.
- **Alertes par mail** ou via webhook en cas d’anomalie (erreurs HTTP 500, trop de tentatives SSH, etc.).

---

## **Vérifications périodiques et audits**
Même une configuration initialement sécurisée peut devenir vulnérable avec le temps :
- **Tests de vulnérabilités** (Nessus, OpenVAS, Lynis).
- **Audit SSH** : vérifier que seules les IP ou utilisateurs autorisés ont accès.
- **Contrôle des permissions des fichiers sensibles** : fichiers de zone DNS, etc.
- **Revue des comptes utilisateurs** : suppression des comptes inutiles ou oubliés.

# 5. Gestion des risques résiduels et procédures de détection / réaction / récupération

Même après l’identification des menaces et la mise en place de contre-mesures adaptées, certains risques subsistent. On parle alors de **risques résiduels**, qui peuvent être de deux types :
- **Risques connus mais non traités**, souvent en raison de contraintes budgétaires, techniques ou propres à une société.
- **Risques inconnus**, comme les failles 0-day ou des erreurs de configuration.

La sécurité ne peut pas être assurée à 100 %, il faut donc mettre en place des procédures de **détection**, de **réaction** et de **récupération**, afin de **limiter l’impact** d’un incident de sécurité sur la société.

---

## **Détection des incidents**
Pour pouvoir réagir à une attaque, encore faut-il être capable de la **détecter rapidement**. Cela passe par :
- **La supervision des services critiques** (web, base de données, DNS, mail, etc.) via des outils comme **Prometheus** et des tableaux de bord Grafana.
- **La surveillance des logs système** (authentification, erreurs, accès web, logs MySQL, etc.) avec des outils comme **Fail2ban**, **Logwatch** ou **Wazuh/OSSEC**.
- **La mise en place de systèmes de détection d’intrusion**, comme **Snort** ou **Suricata**, pouvant alerter sur des comportements réseau anormaux.
- **Des alertes automatisées** (email, SMS, webhook) dès qu’un seuil critique est dépassé (ex. : trop de connexions SSH échouées, usage CPU/disque anormal, etc.).

---

## **Réaction aux incidents**
Une fois l’attaque détectée, une **réponse rapide et coordonnée** est nécessaire pour limiter les dégâts :
- **Procédures claires et documentées** pour mobiliser les bonnes personnes rapidement (même en dehors des heures de travail).
- **Isolation du système compromis** (ex. : couper temporairement un service web ou un accès SSH).
- **Analyse de l’incident** pour comprendre la faille exploitée (analyse des logs, comparaison avec un état de référence, etc.).
- **Communication interne** et externe si nécessaire (clients, fournisseur VPS…).
- **Correction immédiate** : mise à jour, changement de mot de passe, modification des règles de pare-feu, etc.

---

## **Récupération après incident**
Une fois la menace stoppée, il faut **restaurer les services** le plus rapidement possible, avec un objectif de continuité d’activité :
- **Utilisation d’infrastructures de secours**, si disponibles (serveur de sauvegarde, répliques DNS, second site web…).
- **Restauration depuis une sauvegarde saine**, après s’être assuré que celle-ci n’est pas compromise.
- **Vérification de l’intégrité** des données et des services restaurés.
- **Suivi post-incident** : rapport d’analyse, identification des leçons à tirer, amélioration des défenses.

---

## **Métriques pour la planification de la continuité d’activité**

- **RPO (Recovery Point Objective)** : définit la **quantité de données** que l’on accepte de perdre en cas de panne.  
  > _Exemple : un RPO de 1 h implique une sauvegarde toutes les heures, au minimum._

- **RTO (Recovery Time Objective)** : correspond au **temps maximum acceptable d’indisponibilité** du service.  
  > _Exemple : un RTO de 2 h implique que les services doivent être restaurés dans les deux heures suivant l’incident._

---

## **Exemple de mise en pratique (infrastructure VPS)**

| Événement                     | Détection                              | Réaction                                                   | Récupération                                          |
|------------------------------|-----------------------------------------|------------------------------------------------------------|------------------------------------------------------|
| SSH compromis                | Alerte Fail2ban + pic d’échecs dans les logs | Interruption du service SSH, révocation des clés concernées | Réactivation avec de nouvelles clés, rotation des mots de passe |
| Ransomware sur site web      | Alertes CPU/disque + logs suspects      | Isolation du conteneur/dossier, arrêt du service           | Restauration depuis une sauvegarde distante          |
| Faille 0-day sur DNS BIND    | Annonce de CVE + scan régulier          | Application du patch, redémarrage contrôlé du service      | Vérification de l’intégrité des zones et des logs    |

# **6. Amélioration continue**

La gestion des risques et la sécurité informatique ne se limitent pas à une unique analyse. L'informatique évolue constamment : de nouvelles vulnérabilités apparaissent, les attaquants trouvent de nouvelles failles, et les infrastructures évoluent. C’est pourquoi l’analyse de sécurité doit s'**améliorer de manière continue**.

L’objectif :
1. **S’assurer que les contre-mesures mises en place restent efficaces dans le temps**.
2. **Identifier de nouvelles menaces ou faiblesses potentielles** avant qu’elles ne soient exploitées.

---

## **Cycle d'amélioration continue**

Ce cycle peut être structuré autour de quatre étapes principales, inspirées de la méthode **PDCA** (Plan – Do – Check – Act) :

- **Plan (Planifier)** : Évaluation régulière des besoins en sécurité, des nouveaux risques apparus, et définition des améliorations à apporter.  
- **Do (Mettre en œuvre)** : Application des nouvelles mesures ou modifications nécessaires (ex : mise à jour de configurations, ajout d’une solution de monitoring).  
- **Check (Vérifier)** : Audit des changements, test de l’efficacité des nouvelles mesures, vérification des logs, surveillance de l’activité réseau.  
- **Act (Agir / Ajuster)** : Adaptation des procédures, mise à jour de la documentation, formation continue du personnel concerné.

---

## **Moyens de mise en œuvre**

Pour garantir l’efficacité de cette amélioration continue, plusieurs moyens peuvent être mobilisés :

- **Veille technologique active** : suivre les annonces de sécurité (CVE, CERT, éditeurs de logiciels), les publications spécialisées, et rester informé des nouvelles menaces (malwares, vulnérabilités critiques, etc.).
- **Suivi du fonctionnement quotidien** : analyser les journaux systèmes, les alertes de sécurité et les comportements réseau pour détecter des signaux faibles d’attaque ou de dysfonctionnement.
- **Audits réguliers** : réaliser des audits internes ou faire appel à des auditeurs externes pour tester la résilience des systèmes et identifier d’éventuelles failles non documentées.
- **Tests de sécurité (Pentests)** : organiser ponctuellement des tests d’intrusion pour simuler les actions d’un attaquant et valider la robustesse des contre-mesures.
- **Mise à jour des procédures et de la documentation** : chaque changement ou incident doit être noté, analysé, et intégré dans les procédures futures.
- **Formation continue des équipes** : les administrateurs et utilisateurs doivent être régulièrement formés aux nouvelles pratiques de sécurité, aux nouveaux outils déployés, et aux évolutions du règlement interne.

---

## **Conclusion**

En définitive, la sécurité évolue de manière constante. C’est cette capacité à s’adapter et à évoluer qui permettra à l'entreprise de résister efficacement aux menaces actuelles et futures.

## **Documentation**

Usage de l'IA : Utilisé pour l'orthographe et la grammaire uniquement. 