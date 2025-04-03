
Noms des auteurs : 
De Henau Dudley; Jonas Gendebien; Robin Clarembaux

Date de réalisation : 21-02-25
<details>
  <summary><h2> 1. Premier container</h2></summary>
<details>
  <summary><h3>1.1. Hello World </h3></summary>

![image](https://github.com/user-attachments/assets/dd9586d7-90f1-4730-9a38-62437e4680dd)
le conteneur docker sert à m'assurer que mon installation fonctionne et précise ce que le containeur à fait. 
Le message entourré en rouge permet généralement à confirmer que tout fonctionne bien correctement.

</details>

<details>
  <summary><h3>1.2.  Observer un container</h3></summary>

Pour récupérer les différentes informationns sur les containeurs, sufit d'éxecuter ```sudo docker container ls -a```. 

![image](https://github.com/user-attachments/assets/e0ed61f6-b0c9-4279-9d73-bb6cebaa62a6)

1. Son identifiant
2. Son nom 
3. Son état 
4. Le nom de son image provenant du Docker Hub 
5. Le containeur à éxecuté ```/hello```
6. Dans Docker Desktop, voici ou trouver les informations :
 
![docker-desktop-hero](https://github.com/user-attachments/assets/ad53a8ce-0099-40f2-babb-f69ee0ee145b)

_Source de l'image : [Wiki Github](https://www.docker.com/products/docker-desktop/) et modifier par nos soins._

</details>

<details>
<summary><h3> 1.3. Les images </h3></summary>

En éxecutant ```sudo docker images``` ou ```sudo docker image ls -a```, nous avons ceci : 

![image](https://github.com/user-attachments/assets/3aa8c91b-3e08-428a-a7d0-8b93eee0f0c9)

1. Cela nous informe de quelle image il s'agit, la version de l'image, l'ID de l'image, à quelle moment celle-ci à été créer et la place qu'elle prend sur la machine. Nous retrouvons ici le nom de l'image comme sur le docker : hello-world

2. Pour comparer avec la vue desktop : 

![image](https://github.com/user-attachments/assets/ca062542-fee0-480a-b831-f66c6e9f3b4f)

_Source de l'image : [Docker Community](https://www.google.com/url?sa=i&url=https%3A%2F%2Fforums.docker.com%2Ft%2Fcannot-find-docker-images-in-windows-11%2F126564&psig=AOvVaw3qaUp6Az2yNyWHHj71KlBK&ust=1740220910497000&source=images&cd=vfe&opi=89978449&ved=0CBQQjRxqFwoTCJiDmZzK1IsDFQAAAAAdAAAAABAI)_

Nous retrouvons ici la même chose :)

3. Pour supprimer l'image, il suffit d'éxecuter ```sudo docker image rm {id_de_l_image}```

</details>

</details>

<details>
  <summary><h2> 2. Utiliser un container </h2></summary>
<details>
  <summary><h3>2.1. Interagir avec un container</h3></summary>

pour intéragir avec un docker, nous allons utiliser la commande ```sudo docker exec```. Cette commande permet d'intéragir directement avec nos container. Pour exemple, pour entrer en cli dans un container, la commande approprié est ```sudo docker exec -it {nom_ou_id_du_container} /bin/bash```

Pour l'exercice, nous allos prendre l'exemple de cette commande : ```docker run -it ubuntu bash```

1. Dans -it, le i signifie interactif. On garde la session d'échange ouverte dans le but que docker reçois nos prochaine entrée. le t lui sert à nous affiché un terminal pour que cela soit plus clair. 
2. Ici la commande est bash. On peux supposé qu'un alias à été configurer pour que la commande bash execute /bin/bash.
3. Dans le container, le processus présent est la bash.

![image](https://github.com/user-attachments/assets/0da95542-165f-4001-8805-c8038a5e5ecb)

_note : j'ai retiré de l'affichage le processus du gestionnaire de tâche_

Son PID est 1

4. Nous somme loggé avec root.

![image](https://github.com/user-attachments/assets/8e0075ef-d6d7-440e-beed-614cdda6e2fd)

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

Mon container à accès à internet et son resolver est 213.186.33.99.

![image](https://github.com/user-attachments/assets/98a04220-4809-40bb-8ea5-bf51d681ba3e)

_note : J'ai dû executer ```apt update && apt upgrade -y && apt install iputils-ping -y ``` pour pouvoir ping_

</details>

<details>
  <summary><h3> 2.2. Inspecter un container</h3></summary>

Pour avoir un container qui reste actif même sans interaction avec celui-ci, nous avons lancé un container nginx.

1. Chaque container dispose d'une interface réseau. Après exécutions de ceci ```sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' 87934c32ae``` voici celui de notre container nginx: 

![image](https://github.com/user-attachments/assets/94f9901d-3b91-4e2c-908a-fe78a1d9fced)

ça c'est la méthode qui récupère uniquement la ligne adresse ip. Sinon, ```sudo docker inspect 87934c32aeb2``` permet de récupérer quasi toutes les infos de configuration.

2.  Pour récupérer le ports, il suffira de chercher avec la commande note juste au-dessus. 

![image](https://github.com/user-attachments/assets/49017d2d-dca1-4edc-9a7f-f832d6ba9adb)

</details>

<details>
  <summary><h3> 2.3. Faire tourner un service dans un container</h3></summary>

Dans un premier temps, j'exécute ceci ```docker run -d --name=mon-serveur-web nginx```.

Je ne peux pas accéder à mon site en exécuter un ```curl http://localhost```

![Capture d’écran du 2025-04-03 19-34-39](https://github.com/user-attachments/assets/c8b07945-db9c-43fd-8fff-99a3f4e9a119)

Depuis le docker ps, on peux voir que le port 80 est utilisé mais qu'on ne peux pas y accèder depuis l'extérieur.

Si maintenant je précise les ports dans la commande docker run (```docker run -d -p 81:80 --name=mon-serveur-web nginx```) je peux maintenant accèder à la page. 

![Capture d’écran du 2025-04-03 19-39-41](https://github.com/user-attachments/assets/865d1555-f93d-4e14-8b69-e43b5c274872)

Et maintenant, le curl fonctionne. 

![Capture d’écran du 2025-04-03 19-37-12](https://github.com/user-attachments/assets/677791f5-e335-423d-9ca0-02f1e6201117)

</details>

</details>

<details>
  <summary><h2>3. Construire des images</h2></summary>

<details>
  <summary><h3>3.1. Figer un container </h3></summary>

</details>

<details>
  <summary><h3>3.2. Créer une image sur base d'un Dockerfile</h3></summary>

</details>

</details>

<details>
  <summary><h2>4. Exercices récapitulatifs</h2></summary>

<details>
  <summary><h3>4.1. Démarrer un serveur Web Apache</h3></summary>

</details>

<details>
  <summary><h3>4.2. Lancer un résolveur Bind dans un container Docker</h3></summary>

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

</details>

<details>
  <summary><h3>4.3. Container avec script Python</h3></summary>

</details>