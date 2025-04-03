# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS
## 1.1 Préparation
Pour ce qui est de l'organisation du VPS, l'organisation de notre hiérarchie de répertoires sera comme suit : 
```
/home/mcqueen/docker/
│-- config/
│   │-- <nom_du_conteneur>/
│   │   ├── docker-compose.yml
│   │   ├── autres fichiers de configuration...
│-- data/
│   │-- <nom_du_conteneur>/
│       ├── données persistantes du conteneur
```
Le repo github sera séparée en une branche par étudiant du groupe, celle de Dudley faisant autorité (puisqu'il est l'administrateur du vps ayant été assigné le nom de domaine). 
La structure des fichiers restera très simple au sein du repo, avec un directory par TP et les fichiers nécessaires à la réalisation du TP inclus dans le directory.
Le wiki suivera de près la structure des instructions des tps.

le nom de domaine du groupe est le suivant : l2-6.ephec-ti.be.
## 1.2 Mise en place du serveur autoritaire
### 1.2.1 Premier test du container
Une fois le container lancé voici le résultat de la commande dig @localhost www.google.com : 
![dig_first](https://github.com/user-attachments/assets/c4f57415-c16e-43fe-8db0-8e39eb050ced)
par défaut l'on peut constater que le serveur arrive à résoudre www.google.com. cela signifie que le serveur se comporte en résolveur récursif et qu'il cache les résultats. Ce n'est pas le comportement que nous chercons à atteindre
### 1.2.2 Configuration du mode autoritaire
Voici le named.conf que nous utilisons pour répondre aux fonctionalitées souhaitées de notre container : 
```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-6.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-6.zone.signed";
  inline-signing yes;
  dnssec-policy default;
  allow-transfer {
    none;
  };
};
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-6.ephec-ti.be." {
  type master;
  file "/etc/bind/l2-6.zone.signed";
  inline-signing yes;
  dnssec-policy default;
  allow-transfer {
    none;
  };
};
```

- Pour l'interdiction de la recursion et du caching : 
  recusion no;
  allow_query-cache { none; };
- Pour l'acceptation de queries vanant de n'import où : 
  allow-query { any; };
- Pour la définition du serveur en tant que maître de la zone : 
  zone "l2-6.ephec-ti.be." {...}
  type master;

La récursion est interdite car le rôle d'un serveur authoritaire est uniqement de répondre à des questions par rapport à la zone qu'il gère. On ne veut pas qu'il puisse intéroger d'autres vps.

Non, il n'est pas nécessaire de configurer une zone inverse pour le sous domaine car ce genre de choses est pour la plupart du temps géré par l'entité contrôlant le bloc IP
## 1.3 Délégation de la zone
## 1.4 Validation du serveur autoritaire
# 2. Sécurisation DNSSEC
## 2.1 Génération des clés et signature de la zone
## 2.2 Validation de la clé publique via la zone parent
## 2.3 Tester la sécurisation d'une zone DNS
## 2.4 Configurer un résolveur pour valider le DNSSEC