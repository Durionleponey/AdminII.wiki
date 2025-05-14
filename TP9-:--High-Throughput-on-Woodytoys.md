
## (utilisation de gpt4o pour la relecture et pour la mise en forme)

**Noms des auteurs :**  
- De Henau Dudley  
- Gendebien Jonas  
- Clarembaux Robin  


**Date de réalisation :** mai 2025  


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build`ne convient pas dans le contexte Docker Swarm. 
Elle ne convient pas car pour faire un build il faut un docker file qui doit être présent sur la machine ne local hors ce ne serait pas pratique de devoir exactement le même fichier dans les différents node.

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

1. L'user demande d'afficher le site
2. Nginx répond avec le front
3. 

<img src="https://github.com/dudleydehenau/AdminII/blob/Dudley/TP09/image.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 
- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
- Documentez votre campagne de mesure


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