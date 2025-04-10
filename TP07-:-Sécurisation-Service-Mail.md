# TP7 : Sécurisation du service mail

# 1.  Mise en place du service mail

Dans un premier temps, il a fallu configurer notre zone DNS pour ajouter notre MX et A pour notre subdomain mail.l2-6.ephec-ti.be.

![image](https://github.com/user-attachments/assets/969cfb7f-9054-4d95-9eec-42bc8836eb74)

Et configurer le reverse DNS via en configurant le PTR côté OVH en spéacifiant, comme PTR, l'adresse mail.l2-6.ephec-ti.be
(mail envoyé à Mme Van Den Shriek, elle étant l'admin de nos VPS)


Nous somme prêt à déployer le service mail. Dans un premier temps, il faut déployer le container. Voici le docker compose file : 
```
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    hostname: mail.l2-6.ephec-ti.be
    env_file: mailserver.env
    ports:
      - "25:25"
      - "465:465"
      - "587:587"
      - "993:993"
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - tp05_letsencrypt:/etc/letsencrypt:ro  # Montée du volume
    restart: always
    stop_grace_period: 1m
    healthcheck:
      test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
      timeout: 3s
      retries: 0

volumes:
  tp05_letsencrypt:
    external: true
```

Note interessante, nous récuperons le volume letsencrypt de la partie sécursiation server web. Cela me permet d'avoir une unicité dans la signature de mes clés. Il fort encombrant de posséder ses clé letsenrypt dans plusieurs docker.
Je l'ai aussi configurer en RO. Ayant certbot déjà installé sur mon container NGINX, il est inutile de le réinstallé là et je risque moins de problème de surécriture de clé. 

Ensuite, il faut créer de nouvelles clé pour mon nouveau subdomaine. 

```sudo docker exec -it nginx_web certbot certonly --standalone -d mail.lx-y.ephec-ti.be```

Et ces clés doient être accessible pour le server web. La bonne pratique veut que les clés soit stocké dans ```/tmp/docker-mailserver/ssl/```. Seulement, mes clés se trouvent dans /etc/letsencrypt. Nous allons donc créer des liens symboliques. Ainsi, je ne dois pas bouger mes clé et respecte les règles de bonne pratique. 

Dans un premier temps, dans le fichier mailserver.env, je m'assure que les lignes suivantes soient présentes : 
```
SSL_TYPE=letsencrypt
SSL_CERT_PATH=/tmp/docker-mailserver/ssl/fullchain.pem
SSL_KEY_PATH=/tmp/docker-mailserver/ssl/privkey.pem
```

Je démarre le container et à l'intérieur de celui-ci, je crée mes liens symbolique : 
```
sudo docker exec -it servermail mkdir -p ./docker-data/dms/config/ssl

sudo docker exec -it servermail ln -sf /etc/letsencrypt/live/mail.l2-6.ephec-ti.be/fullchain.pem /tmp/docker-mailserver/ssl/fullchain.pem
sudo docker exec -it servermail ln -sf /etc/letsencrypt/live/mail.l2-6.ephec-ti.be/privkey.pem /tmp/docker-mailserver/ssl/privkey.pem
```

Et maintenant, notre machine est prête a accueil les premiers user : 
```
docker exec -it mailserver setup email add dudley@l2-6.ephec-ti.be
docker exec -it mailserver setup email add paty@l2-6.ephec-ti.be
```
Ainsi que l'user postman :
```docker exec -it mailserver setup alias add postmaster@l2-6.ephec-ti.be dudley@l2-6.ephec-ti.be```

Après avoir adapté le pare-feu, nous pouvons maintenant testé notre server mail. 

Première étape est de se connecté via un client mail. 

![image](https://github.com/user-attachments/assets/67fcb91f-d2ad-4bde-b258-492aea956ea7)

Une fois connecté, tenter un premier envoi de mail. 

![image](https://github.com/user-attachments/assets/39029a77-666e-4898-82a7-ca841cb922dd)

Qui est correctement reçu : 

![image](https://github.com/user-attachments/assets/217ffd2e-eee6-4aa0-bea5-cca351dbbed0)

Les échanges interne fonctionne.
Je tente ensuite sur une boite mail Google. 

![image](https://github.com/user-attachments/assets/2d8abccb-52a7-41c0-a761-999be63bd34d)

Qui lui est refusé par google car le server mail n'est pas authentifié. 

![image](https://github.com/user-attachments/assets/7374ba16-0cd9-45f9-8478-a20f727dca0d)

Nous verrons ça plus tard dans le TP.
J'essaye donc avec une boite mail peu sécurisé et j'ai bien reçu le mail : 

![Email-temporaire-–-Email-à-usage-unique-Email-anonyme-04-10-2025_02_27_PM](https://github.com/user-attachments/assets/2be9da6e-7d33-4bb8-a206-73f25d1da582)

Et enfin, voici ce que retourne le test avec MXToolBox de mon service : 

![Capture d’écran du 2025-04-10 14-30-49](https://github.com/user-attachments/assets/dac50b74-658b-4155-97db-97adcad69936)


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
2. Quel est le format de mailbox utilisé?  

Les utilisateurs sont gérés via des fichiers de configuration "postfix-accounts.cf" dans le conteneur Docker Mailserver. Donc pas d'user unix ni de db.
Les boîtes mail utilisent le format Maildir, qui stocke les mails dans des dossiers "cur/", "new/", "tmp/" séparés par utilisateur.

# 2. Sécurisation du service mail

## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

	- Pour l'envoi, quel est le numéro de port utilisé est le 465 et on est sur du TLS implicite (reconnaisable à la présence de Client Hello et au port utilisé)
![image](https://github.com/user-attachments/assets/48d4f972-be51-4dd0-9cf0-d25c9121fa0b)


	- Pour la réception, le port utilisé est le 993 et on est sur du TLS implicite. 

![image](https://github.com/user-attachments/assets/1bc905ae-ca68-47ba-af09-2d63d10e7611)

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

![image](https://github.com/user-attachments/assets/034a20c4-403e-4a66-8b61-8c21b007c076)
Tout est OK, record A fonctionnel.

![image](https://github.com/user-attachments/assets/ccdf8bb3-6d8e-4bb3-a5b1-5abe2e3dc48f)
Tout est OK, record MX fonctionnel. 

![image](https://github.com/user-attachments/assets/1a265236-a1d1-41d5-ad1b-e57914bc2d77)
Tout est OK, pas de Dmarc trouver mais nous ne l'avons pas encore configurer.


### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  