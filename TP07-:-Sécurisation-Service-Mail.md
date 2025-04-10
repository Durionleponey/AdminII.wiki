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

Pour configurer le SPF, il suffit de rajouter une ligne dans notre zone DNS : 
```@    IN    TXT    "v=spf1 mx -all"```


Je tente un envoie vers Gmail, il est bien reçu mais il apprait dans les spam : 

![image](https://github.com/user-attachments/assets/7c1d31f0-6be4-4822-818d-62b65476843b)

A partir d'ici, on devrait voir que le SPF fonctionne correctement.
![image](https://github.com/user-attachments/assets/4e0c1126-220e-4e94-b020-f55df6532e85)


### 2.2.3. DKIM

- Pour mettre en place le DKIM, il faut tout d'abord générer les clés : ```docker exec -it mailserver setup config dkim```

Cela crée les clés et la configuration à rajouter dans notre dns.

![image](https://github.com/user-attachments/assets/4956cb08-fa54-4f47-9788-754c37f0cb06)

On rajoute cela dans le DNS et on restart notre serveur mail en faisant un docker compose down puis up -d. (Sans faire cella, cela n'a pas fonctionné pour moi)
- Et dans l'en-tête mail, j'ai bien ma signature DKIM : 

![image](https://github.com/user-attachments/assets/5b20ecc6-6ce7-48bf-b3a3-ec97e0e48f12)

- Resultat MXToolBox : 

![image](https://github.com/user-attachments/assets/9398b364-8b63-42de-80b3-80c9eec0d142)

### 2.2.4. DMARC

- Pour mettre en place le Dmarc, il suffit de rajouter une ligne dans le DNS qui servira à savoir comment traiter les mail potentiellement malveillant. Moi j'ai décidé de les mettres en quarantaine et d'ensuite envoyé un rapport sur mon mail : 
```_dmarc.l2-6.ephec-ti.be.  3600  IN  TXT  "v=DMARC1; p=quarantine; rua=mailto:dudley@l2-6.ephec-ti.be; ruf=mailto:dudley@l2-6.ephec-ti.be; fo=1"```
On rajoute ça sur le DNS et on rédermarre le DNS et le mailserver. 

Il suffit ensuite de faire un DMARC sur MXToolBox pour vérifier si tout fonctionne. 

![image](https://github.com/user-attachments/assets/a5d8f5bf-824f-4edb-a4ba-2ae93f5face4)

-  Voici le score Spam Assasin :
![image](https://github.com/user-attachments/assets/614baa95-1661-4de8-a78f-06907e215195)
Les sécurité DKIM DMARC et SPF étant mis en place. Pour l'optimiser, il suffit d'éviter d'avoir un mail ressemblant à un mail frauduleux (mot "gratuit" "promo" ..., lien douteux, en-tête modifier, ...) 

## 2.3. Filtrage du spam

- Il suffit d'activer l'option dans mailserver.env en changeant ```ENABLE_SPAMASSASSIN=0``` à ```ENABLE_SPAMASSASSIN=1```
- Dans mon mail Clean, rien a signaler : 

![image](https://github.com/user-attachments/assets/ef5a723e-3721-40ce-8d94-799b8217dacc)

- Dans mon mail douteux par contre : 

![image](https://github.com/user-attachments/assets/338d97c8-b99f-4d2d-96b7-b079045c8fc0)
J'ai un flag et un score de quasi 1000 points spam.

