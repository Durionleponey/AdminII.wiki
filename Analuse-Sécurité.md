# 0. Introduction Infrastructure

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

# 1. Liste des biens à protéger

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

