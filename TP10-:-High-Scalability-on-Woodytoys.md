
## (utilisation de gpt4o pour la relecture et pour la mise en forme)

**Noms des auteurs :**  
- De Henau Dudley  
- Gendebien Jonas  
- Clarembaux Robin  


**Date de réalisation :** mai 2025  


# 1. Micro-services

Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.

J'ai créé 3 micro-services pour tester :
- `api`
- `api_produits`
- `api_etc`

Tout est routé vers `api`, sauf :
- `/products/NOM_DU_PRODUIT` pour ajouter un produit (route avec paramètre)
- `/products/last` pour obtenir le dernier produit (route sans paramètre)

Cela m’a permis de tester les deux types de routes.

![Architecture Woody Microservices](https://github.com/dudleydehenau/AdminII/raw/Robin/TP10/woody_microservices.png)

---

### Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?

J'ai ajouté 2 autres services `api_produits` et `api_etc` en utilisant la **même image Docker**, mais lancés comme des services différents dans le `docker-compose.yml`.

---

### Qu'avez-vous changé dans votre configuration nginx ?

J'ai modifié le fichier de configuration de reverse proxy pour ajouter les redirections vers les différents services API.

```nginx
server {
    listen 8080;

    # Route spécifique prioritaire : /api/products/last
    location ^~ /api/products/last {
        proxy_pass http://api_produits:5000/api/products/last;
    }

    # Route générique pour les produits avec paramètre
    location ~ ^/api/products/(.*) {
        proxy_pass http://api_produits:5000/api/products/$1;
    }

    # Redirection des autres appels API
    location /api {
        proxy_pass http://api:5000;
    }

    # Redirection du trafic vers le frontend
    location / {
        proxy_pass http://front:80;

        # Limitation du débit pour simuler une situation de trafic élevé
        limit_rate 300k;
    }
}
```


# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma. 

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 
 - Expliquez votre procédure de validation de votre API Gateway. 
 