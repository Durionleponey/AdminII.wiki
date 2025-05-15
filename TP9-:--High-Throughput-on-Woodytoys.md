
## (utilisation de gpt4o pour la relecture et pour la mise en forme)

**Noms des auteurs :**  
- De Henau Dudley  
- Gendebien Jonas  
- Clarembaux Robin  


**Date de réalisation :** mai 2025  



# Un nouveau service Web pour WoodyToys avec Docker Swarm

## 1. Découverte du service Web

### Pourquoi `build` ne convient pas dans Docker Swarm

La directive `build` n'est pas adaptée à Docker Swarm car elle nécessite que le fichier `Dockerfile`
soit présent localement sur chaque noeud du cluster. Cela rend le déploiement complexe, car il faudrait 
s'assurer que tous les noeud disposent exactement du même contexte de build. 
Il est préférable d'utiliser une image déjà construite et poussée sur un registre Docker.


- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

1. L'utilisateur accède au site → envoie une requête HTTP.
2. NGINX reçoit la requête et renvoie le frontend.
3. L'utilisateur interagit avec l'interface → requête API envoyée.
4. NGINX transmet la requête à l'API.
5. Si besoin, l'API interroge MySQL.
6. MySQL répond à l'API.
7. L'API renvoie la réponse à NGINX.
8. NGINX renvoie la réponse finale à l'utilisateur.


<img src="https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/image.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm.
Modifications :
- Suppression des directives `restart`.
- Remplacement des `build:` par des `image:`.
- Création d'un réseau pour connecter les services entre eux.

-Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 


### Observations et limitations — Performances mesurées

Tests réalisés pour évaluer les limites de performance de la stack déployée sur Docker Swarm.  
Les captures d’écran suivantes illustrent les résultats observés.

---

#### 🔹 Test 1 : Un seul client connecté

![Temps de réponse - 1 client](https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/Capture%20d'%C3%A9cran%202025-05-15%20085142.png)

Temps de réponse moyen : **~15 secondes**.  
Le service reste utilisable mais lent.

---

#### 🔹 Test 2 : Deux requêtes simultanées

![Temps de réponse - Début du test](https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/Capture%20d'%C3%A9cran%202025-05-15%20094032.png)

![Temps de réponse - Deuxième requête plus lente](https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/Capture%20d'%C3%A9cran%202025-05-15%20095210.png)

Lors de deux connexions simultanées :
- Le premier client reçoit sa réponse en **~15 sec**.
- Le second client subit un délai d’environ **~30 sec**.

Conclusion : la stack ne supporte pas bien la concurrence sans optimisation.

---

#### 🔹 Test 3 : Redondance des services

![Redondance - amélioration des temps de réponse](https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/Capture%20d'%C3%A9cran%202025-05-15%20095756.png)

Après mise en place d’une redondance (réplicas du service backend) :
- Les performances s’améliorent nettement.
- Le temps de réponse se stabilise.
- Les requêtes simultanées sont mieux traitées.

---

#### 🔹 Test 4 : Cache avec Redis

![Réponse rapide grâce au cache Redis](https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/Capture%20d'%C3%A9cran%202025-05-15%20103945.png)

Avec Redis :
- Les ressources déjà demandées sont servies **quasi instantanément**.
- La charge sur MySQL est fortement réduite.

Conclusion : l’ajout d’un cache est **très efficace** pour améliorer les performances et l’expérience utilisateur.


### Documentez votre campagne de mesure

Pour évaluer les performances du service WoodyToys déployé sur Docker Swarm, nous avons réalisé une **campagne de mesure** simple basée sur des outils en ligne de commande. Le but était de mesurer les **temps de réponse HTTP** dans différents scénarios.

####  Outils utilisés

- `wget` : pour simuler une requête client HTTP.
- `time` : pour mesurer le temps total d’exécution de la commande.

####  Méthodologie

Nous avons utilisé la commande suivante :

time wget l'ipDunVPS/api/produits



#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 
>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))


# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)


Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />