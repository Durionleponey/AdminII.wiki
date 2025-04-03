# TP5 : Configuration du service web public

# 1. Configuration de base d'un serveur web

Documentation de la première version de ma configuration Web avec : 
- La première configuration de notre Nginx était la suivante. 
```
user nginx;
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status ' '"$request" $body_bytes_sent';

    access_log /dev/stdout log_per_virtualhost;

    include /etc/nginx/conf.d/*.conf;

    server {
        listen 80;
        server_name hello.l2-6.ephec-ti.be;

        root /var/www/html/accueil;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }

        access_log /dev/stdout log_per_virtualhost;
    }

    server {
        listen 80;
        server_name blog.l2-6.ephec-ti.be;

        root /var/www/html/blog;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }

        access_log /dev/stdout log_per_virtualhost;
    }

    server {
        listen 80;
        server_name www.l2-6.ephec-ti.be;

        root /var/www/html/www;
        index index.html;

        location ~*\.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
```

La configuration est valider par l'outils de test Nginx. 

![image](https://github.com/user-attachments/assets/4c5ededa-8ee0-474c-87d8-66cf2034838e)

- le Virtual Hosting est fonctionnel. En utilisant les différents nom de domaine, on est bien rediriger vers les différents sites. 

![image](https://github.com/user-attachments/assets/f1a626b5-d2e9-4cb9-ab03-7c6b964c5a81)

![image](https://github.com/user-attachments/assets/632ee350-5a6a-464b-9e5a-836dedafd660)

- la configuration des logs. 

Et pour les logs, il suffit de rajouter ceci au fichier de configuration nginx. 

![image](https://github.com/user-attachments/assets/2c9dac7d-e8d9-4600-9f7f-177b684b80df)

Et cela fonctionne et on a accès au logs depuis la commande ```docker logs <container>```

![image](https://github.com/user-attachments/assets/8123b448-9454-4a7e-8e45-d75e024e5b4c)
  
# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  



