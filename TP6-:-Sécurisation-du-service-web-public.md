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