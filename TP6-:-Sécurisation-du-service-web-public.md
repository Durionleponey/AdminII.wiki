[WIP] utilisation de gtp4o pour la relecture et la correction


## Auteurs
- **De Henau Dudley**  
- **Gendebien Jonas**  
- **Clarembaux Robin**  
**Date de réalisation** : 27/03/25  

---

## 2. Sécurisation du serveur
- **Conteneurisation** : Nginx, PHP, MariaDB dans Docker, isolation des services.  
- **Ports exposés** : uniquement le port 80 (HTTP).  
- **Accès DB** : uniquement en interne, pas d’exposition directe.  
- **SSL manquant** : trafic HTTP visible par tout le monde.

---

## 3. Sécurisation des données

### 3.1. Isolation de la base de données
- Base de données déplacée dans un réseau Docker privé, port DB non exposé.  
- **Procédure de validation** : vérifier via `docker network inspect` que la DB n’écoute pas sur l’hôte.  

### 3.2. Configuration d'un utilisateur non privilégié
- Création d’un compte MySQL avec droits limités (pas de DROP/ALTER).  
- **Procédure de validation** : tester une requête dangereuse (ex: DROP) depuis l’app → refus.  

### 3.3. Backup de la DB
- **Procédure** : utilisation de `mysqldump`, stockage dans un volume ou un script `cron`.  
- **Bonus** : automate (script + crontab).  

### 3.4. Logs de la DB
- Logs disponibles dans `/var/lib/mysql/` ou via `docker logs <container_DB>`.

---

## 4. Sécurisation des communications avec HTTPS

### 4.1. HTTPS via un certificat auto-signé
- Génération via `openssl req -x509 -newkey rsa:4096 ...`.  
- Configuration de Nginx pour pointer vers ce certificat.  
- Le navigateur affiche un avertissement car le certificat n’est pas signé par une CA reconnue.

### 4.2. Obtention d'un certificat Let's Encrypt
- **Certbot** : `certbot --nginx -d www...`.  
- **Logs** : `/var/log/letsencrypt/letsencrypt.log` (contient challenges, tokens, conf temporaire).  
- **Certificat** : stocké dans `/etc/letsencrypt/live/...`. Composé de plusieurs parties (cert, chain, fullchain).  
- **Validation** : site en HTTPS validé, vHost secondaire (blog...) nécessite son propre certificat ou SAN.

### 4.3. Obtention manuelle d'un certificat pour le domaine
- Génération clé + CSR avec OpenSSL, validation ACME manuelle (HTTP/DNS challenge).  
- Intégration du certificat au vHost Nginx.  

---