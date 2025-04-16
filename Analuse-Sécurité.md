# **0. Introduction Infrastructure**

L'infrastrucutre analysé est composé de 6 éléments :

5 Conteneurs : 
   - DNS (BIND9)
   - Serveur Web (NGINX)
   - PHP
   - Base de donnée (MariaDB)
   - Serveur Mail (docker-mailserver)

Et un pare-feu installé directement sur l'hôte. 

![V1_ShemaVps drawio](https://github.com/user-attachments/assets/a4e33e01-e462-49cf-9e24-bd3be3999c5d)

Note : chaque port accesible depuis internet est annoté

# **1. Liste des biens à protéger**

| Bien | Type de bien | Description | Importance (Haute/Moyenne/Faible) |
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

L’analyse ci-dessous repose sur les biens identifiés à l’étape précédente, et prend en compte les trois piliers de la sécurité de l’information : **Confidentialité**, **Intégrité** et **Disponibilité** (le modèle CIA).

## Légende

- **C** : Confidentialité
- **I** : Intégrité
- **D** : Disponibilité

---

## **1. Accès SSH**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Connexions autorisées avec clé | Divulgation de clé de connection |
| I | Mauvais contrôle des accès / sudo | Perte du contrôle des permissions |
| D | Port SSH exposé sans protection | Tentatives de connexions non voulu, déni de service |

---

## **2. Base de données**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Données non chiffrées | Vol de données sensibles (injection SQL, dump DB) |
| I | Absence de validation des entrées | Injection SQL, altération des données |
| D | Pas de réplication ou de sauvegarde | Perte totale en cas de panne ou attaque |

---

## **3. Service mail**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Mails envoyés sans chiffrement | Interception des communications |
| I | Mauvaise configuration SPF/DKIM/DMARC | Falsification des mails (SPAM, FISHING) |
| D | Serveur SMTP ouvert ou non protégé | Usage comme relais de spam, mise en blacklist |

---

## **4. Réputation de l’organisation**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C *(Confidentialité)* | Fuite de données sensibles (utilisateurs, mails, mots de passe) | Perte de confiance des utilisateurs, impact médiatique |
| I *(Intégrité)* | Défiguration du site web, envoi de mails frauduleux | L’image de l’organisation est associée à des activités malveillantes (phishing, escroquerie) |
| D *(Disponibilité)* | Pannes fréquentes, services inaccessibles (web, mail, DNS) | Utilisateurs mécontents, mauvaise réputation en ligne |

---

## **5. Sauvegardes**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Sauvegardes non chiffrées ou stockées localement | Accès non autorisé ou vol |
| I | Aucune vérification d’intégrité | Données altérées sans possibilité de restauration fiable |
| D | Sauvegardes absentes ou non testées | Perte définitive de données après incident |

---

## **6. Zone DNS**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Zone DNS modifiable sans authentification forte | Redirection malveillante des noms de domaine |
| I | Modification non autorisée des enregistrements | Empoisonnement DNS |
| D | Serveur DNS mal configuré ou vulnérable | Rupture de service DNS (sites inaccessibles) |

---

## **7. Serveur VPS**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Mots de passe faibles compte Administrateur VPS | Prise de contrôle du serveur via panneau administateur |
| I | OS ou services non à jour | Altération des fichiers système via exploit |
| D | Server VPS Down | Indisponibilité totale du serveur |

---

## **8. Comptes utilisateurs**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Mots de passe stockés en clair ou faibles | Vol d’identité, accès non autorisé |
| I | Absence de contrôle des accès | Usurpation ou modification de privilèges |
| D | Absence de système de réinitialisation fiable | Utilisateur bloqué ou abus possible via spam de reset |

---

## **9. Certificats TLS/SSL**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Certificats expirés ou auto-signés | Risque de MITM (man-in-the-middle) |
| I | Mauvais renouvellement ou usage | Dégradation du niveau de confiance utilisateur |
| D | Erreur de configuration (ex: HTTPS désactivé) | Site considéré comme non sécurisé, perte de trafic |

---

## **10. Service web (Apache/Nginx)**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Mauvaise configuration SSL | Interception de trafic (MITM) |
| I | Mauvaise configuration des permissions | Défigurations, attaques sur le contenu |
| D | Failles non corrigées (DoS via HTTP, faille CVE) | Indisponibilité du site |

---

## **11. Code source des sites web**
| CIA | Vulnérabilités | Menaces |
|-----|----------------|---------|
| C | Dépôt public ou exposé par erreur | Révélation d’informations sensibles (mots de passe, configs) |
| I | Failles de sécurité | Modification du site ou attaque contre les utilisateurs |
| D | Dépendances obsolètes/non maintenues | Plantage ou indisponibilité du service |

# **3. Analyse des risques**

| # | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
|--:|--------|-------------|--------|-----------------------|----------------|
| 1 | Piratage du VPS via un mot de passe SSH faible | Moyenne | Fort (prise de contrôle du serveur) | Élevé | Authentification par clé SSH, désactivation de root, fail2ban |
| 2 | Détournement du DNS pour rediriger les utilisateurs | Moyenne | Fort (utilisateurs envoyés vers un faux site) | Élevé | DNSSEC, sécurisation de la config BIND |
| 3 | Injection SQL sur le site web | Moyenne | Fort | Moyen | Échappement des entrées utilisateurs, utilisation d’ORM |
| 4 | Fuite de mails via une mauvaise configuration SMTP | Faible | Moyen (perte de confidentialité) | Moyen | Configuration stricte de Postfix/Dovecot, TLS, SPF/DKIM/DMARC |
| 5 | Perte de données de la base à cause d’un crash du VPS | Moyenne | Fort | Élevé | Sauvegarde automatique de la base + export régulier hors du site |
| 6 | Indisponibilité du site web (attaque DDoS ou crash PHP) | Faible | Fort (site inaccessible, perte d’image) | Moyen | Monitoring, redémarrage automatique, limite de requêtes |
| 7 | Usurpation d’identité via envoi de faux mails | Faible | Moyen | Faible à moyen | Mise en place de SPF, DKIM et DMARC |
| 8 | Mauvaise configuration DNS qui rend les services inaccessibles | Moyenne | Moyen | Moyen | Vérifications régulières, supervision DNS |