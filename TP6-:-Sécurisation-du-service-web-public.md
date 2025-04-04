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

## 3.1. Isolation de la base de données

- Création d'un autre réseau dans le docker-compose pour isoler la DB.
- Nginx est uniquement connecté au réseau principal (ex: monreseau).
- PHP est connecté aux deux réseaux : monreseau (avec Nginx) et monreseau2 (avec MariaDB).
- MariaDB n'est connecté qu'au réseau monreseau2.
- Ainsi, Nginx peut communiquer avec PHP, PHP peut communiquer avec MariaDB,
  mais Nginx ne peut pas accéder directement à la base de données.
- En cas de compromission de Nginx, cela limite l'attaque à PHP et empêche l'accès direct à MariaDB.

## Procédure de validation de l'isolation

1. Depuis le conteneur `php`, ping `mariadb` :
   docker exec -it php ping mariadb

2. Depuis le conteneur `web`, ping `mariadb` :
   docker exec -it web ping mariadb

   

## 3.2. Configuration d'un utilisateur non privilégié

# Validation de l’isolation des droits entre services

## Objectif

S'assurer que le serveur web (Nginx) ne peut pas effectuer d’opérations dangereuses (ex: INSERT, DELETE, DROP) sur la base de données MariaDB.

## Contexte

- Un utilisateur `wt-user@php` est créé via un script au démarrage de MariaDB.
- Il a uniquement le droit `SELECT` sur la base `woodytoys`.

## Procédure de validation

1. Depuis le conteneur `php`, se connecter à MariaDB avec `wt-user` :
   docker exec -it php mysql -u wt-user -p -h mariadb woodytoys

2. Tester une requête `SELECT` (doit réussir) :

   SELECT * FROM products;

3. Tester une requête `INSERT` (doit échouer) :

   INSERT INTO products (product_name, product_price) VALUES ('loooool', 999);


## Résultat attendu

- Les requêtes `INSERT` et `DROP` doivent échouer avec une erreur `Access denied`.
- Seules les requêtes `SELECT` doivent être autorisées pour cet utilisateur depuis le conteneur `php`.

## 3.3.  Backup de la DB

- Le répertoire `/var/lib/mysql` du conteneur MariaDB contient toutes les données.
- Ce dossier est monté via un bind mount, ce qui garantit que les données sont stockées sur l’hôte.

(volumes:
    - mariadb_data:/var/lib/mysql)

## 3.4. Logs de la DB

Docker logs -f mariadb

ou en interne

docker exec -it mariadb bash
cd /var/log
ls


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