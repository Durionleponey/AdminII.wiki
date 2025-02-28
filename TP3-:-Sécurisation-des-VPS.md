# WIP

# TP3 : Sécurisation des VPS

Noms des auteurs : De Henau Dudley; Gendebien Jonas; Clarembaux Robin
Date de réalisation : février 2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer **ce qui est réalisé** et de **documenter les commandes** que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé son implémentation**.

- [✅] Mettre à jour le système d'exploitation.
a) ce qui est réalisé:
sudo apt update: pour recharger les dernières version des sources.
sudo apt upgrade: pour mettre à jours
b) documentation de la commandes:

c) validation de son implémentation :
quand je refais les commandes aucune mise à jour est disponible.

- [✅] Modifier le port d'écoute SSH par défaut. 
a) ce qui est réalisé:
sudo nano /etc/ssh/sshd_config
enlever le '#' du commentaire de Port et remplacer le nombre par un port autre qui n'est pas utilisé.
Sauvé, relancer sshd (sudo systemctl restart sshd)
b) documentation de la commandes:
c) validation de son implémentation : 
quand on est loggé sudo ss -ptnlu. regarder le port d'écoute de sshd j'utilise sudo pour afficher les nom de service

quand on est hors de la machine nmap -p- adresse ip. Le '-p-' sert à scanner tout les ports de la machine.

- [✅] Créer un utilisateur avec des droits restreints
a) ce qui est réalisé:
sudo adduser normal
configuration des mdp ect
sudo usermod -aG docker normal
b) documentation de la commandes:
c) validation de son implémentation :

groups normal
cat /etc/passwd
lire le nouvel utilisateur ou essayer de se connecter en ssh
- [✅] Désactiver l'accès SSH de l'utilisateur ```root```
a) ce qui est réalisé:
sudo nano /etc/ssh/sshd_config
modification deu PermitRootLogin en no
restart du service
b) documentation de la commandes:
c) validation de son implémentation 
- [✅] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
a) ce qui est réalisé:
sudo apt-get install iptables (pour voit si le part feu est installer et à jour)
sudo iptables -A INPUT -i lo -j ACCEPT (lo = loopback accepte les communications en interne)
sudo -s iptables-save -c (sauvegardé les modifs)

Chain INPUT (policy ACCEPT)
target     prot opt source               destination
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:http
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:49947

Chain FORWARD (policy DROP)
target     prot opt source               destination
DOCKER-USER  all  --  anywhere             anywhere
ACCEPT     all  --  anywhere             anywhere             match-set docker-ext-bridges-v4 dst ctstate RELATED,ESTABLISHED
DOCKER-ISOLATION-STAGE-1  all  --  anywhere             anywhere
DOCKER     all  --  anywhere             anywhere             match-set docker-ext-bridges-v4 dst
ACCEPT     all  --  anywhere             anywhere

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination

Chain DOCKER (1 references)
target     prot opt source               destination
DROP       all  --  anywhere             anywhere

Chain DOCKER-ISOLATION-STAGE-1 (1 references)
target     prot opt source               destination
DOCKER-ISOLATION-STAGE-2  all  --  anywhere             anywhere

Chain DOCKER-ISOLATION-STAGE-2 (1 references)
target     prot opt source               destination
DROP       all  --  anywhere             anywhere

Chain DOCKER-USER (1 references)
target     prot opt source               destination
RETURN     all  --  anywhere             anywhere
b) documentation de la commandes:

c) validation de son implémentation :
nmap -p- ipDuVPS (vérification des ports ouvert)

- [✅] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
a) ce qui est réalisé:
sudo apt update
sudo apt install fail2ban -y
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
bantime = 3h
maxretry = 3
enabled = true
sauver le fichier
sudo systemctl restart fail2ban

b) documentation de la commandes:
c) validation de son implémentation :
Spamming de mots de passe en ssh
sudo fail2ban-client status sshd


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  

création du dossier .ssh (mkdir .ssh)
ssh-keygen -t ed25519 -a 100

## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 

