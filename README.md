# Born2BeRoot
This project has been created as part of the 42 curriculum by lurenaul.

Born2beroot est un projet ayant pour objectif d’initier aux bases de l’administration système et à la virtualisation.
Ce projet est bénéfique pour apprendre à utiliser une machine virtuel (ex:VirtualBox) et à configurer une distribution avec des commandes Linux ce qui est la première étape pour bien comprendre les bases de l'administration système.

Le projet met l’accent sur :

La compréhension du fonctionnement d’un système Linux
La mise en place de règle de sécurité (Mot de passe)
La gestion des utilisateurs et des permissions ( sudo, SSH,..)
La configuration d’un pare-feu (UFW)
L'Automatisation des tâches
Surveiller le système (monitoring.sh)

L'objectif finale est de créer un serveur virtuel fonctionnel , complet et qui rentre dans les règles du sujet .

#Description du projet et choix techniques

Choix du système d’exploitation : Debian

J’ai choisi Debian pour sa simplicité de configuration.

#Debian vs Rocky Linux
Debian	Rocky Linux
Rocky plus centré sur les entreprises , plus stable
Debian plus simple à utilisé et plus centré sur unusage public.

AppArmor vs SELinux

AppArmor (Debian) :

Plus simple à configurer

Basé sur des profils par application

Moins complexe pour un débutant

SELinux (Rocky) :

Plus puissant

Plus strict

Configuration plus complexe

J’ai utilisé AppArmor car j'étais déjà sur Debian

UFW vs Firewalld

UFW (Uncomplicated Firewall)

Interface simplifiée 

Facile à configurer

Firewalld

Plus avancé

Gestion dynamique des zones

J’ai utilisé UFW car plus simple à utiliser

VirtualBox vs UTM

VirtualBox

Compatible Windows, Linux, macOS

Stable et largement documenté

Interface simple

UTM

Principalement pour macOS (Apple Silicon)


J’ai utilisé VirtualBox car je l'avais déjà utilisé.

#Installation et configuration
1. Installation de la machine virtuelle

Création d’une VM sous VirtualBox

Installation de Debian en mode complet avec LVM

Aucun environnement graphique installé

2. Partitionnement

Partitionnement avec LVM

3. Sécurité

Politique de mot de passe forte :

Expiration

Longueur minimale

Complexité obligatoire

Installation de sudo

Configuration des groupes utilisateurs

Interdiction de connexion root en SSH

Port SSH modifié

Activation d’UFW (port SSH uniquement ouvert)

4. Services installés

SSH

UFW

cron

sudo

#Monitoring Script

Un script Bash a été créé pour afficher :

Architecture système

Version du noyau

Nombre de processeurs

Utilisation RAM

Utilisation disque

Charge CPU

Dernier redémarrage

Nombre de connexions TCP

Utilisateurs connectés

Adresse IP et MAC

Nombre de commandes sudo exécutées

Le script s’exécute toutes les 10 minutes via cron.

Lancement

Lancer la machine virtuelle

Se connecter via SSH :

ssh <user>@<ip_address> -p <port>

Vérifications

Vérifier que UFW est actif :

sudo ufw status


Vérifier AppArmor :

sudo aa-status


Vérifier les règles de mot de passe :

sudo chage -l <user>

Ressources

Documentation officielle Debian : https://www.debian.org/doc/
