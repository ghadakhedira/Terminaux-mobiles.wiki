# Environnements logiciels pour la programmation avancée de terminaux mobiles

## Polytech Nice Sophia-Antipolis


### Reconnaissance DLC
Equipe de travail:
* Ghada Khedira
* Rihab Zaafouri

### Introduction
ce projet est réalisé dans le cadre d'un apprentissage académique du module des terminaux mobiles de la majeur IAM. Il vise à intégrer le concept de l'embarqué avec les applications mobiles à travers la communication entre les capteurs , les différents composants embarqués ainsi que les services web intégrés.

### Contexte de réalisation
Les nouvelles technologies sont devenues primordiales dans notre vie quotidienne, alors pour nous permettre de garder une vie saine et de préparer des repas équilibrés en quelques minutes nous avons décidé de créer une application mobile intitulée "Frigolthy" (Frigo-healthy). 
Cette application nous proposera des recettes avec un coût minimal, avec des produits qui existent réellement dans notre réfrigérateur et elle veillera à ce qu'on ne dépasse pas la date d'expiration de nos aliments.

### Scénario
*  Tout d'abord pour accéder à Frigolthy l'utilisateur peut s'identifier avec son empreinte digitale.
*  L'utilisateur scanne les dates de fabrication et les dates d'expiration des produits achetés avec la caméra du téléphone. Par suite, les dates scannées vont être traitées à l'aide d'un algorithme de reconnaissance d'écriture, afin d'alerter l'utilisateur en cas de dépassement de ces dates.
*  Notre application vous proposera des recettes faciles et des repas healthy rapides en fonction des ingrédients disponibles dans votre frigo.
* Dans le cas d'absence d'un ingrédient nécessaire pour la préparation d'une recette choisie, Frigolthy vous proposera aussi le magasin le plus proche de votre emplacement par le biais du GPS.

# Choix Technologique 

## Développement Mobile
Dans cette partie , on va developper une application mobile avec Kotlin , un langage crée par Google facilitant le développement mobile avec Android. Ce dernier est  plus riche comparant avec Java , flexible et concis.c'est un langage de programmation orienté objet et fonctionnel , avec un typage statique qui permet de compiler pour la machine virtuelle Java et JavaScript . 

Cette technologie offre plein d'avantages , nous allons les décrire selon les aspects suivant:

* UX: Il offre de très bonne performance , de sorte qu'il y est un code natif , il nous assure la portabilité du code et la variété de la faisabilité tout en gardant des meilleurs fonctionnalités 
* Développement: Notre outils de développement sera Android Studio , IntelliJ ou même Visual Code , et ce  afin de garantir une compilation plus rapide grâce à la possibilité de recharge automatique lors du changement du code et de façon instantanée . 
* Design: Intégration de plein d'outils d'animation et faire recourt aux composants matériels déjà existants
* Maintenance: Débogage de l'application en cas de besoin. Maintenabilité de l'application de sorte qu'elle est supporté par un langage développé par Google. Anciennes versions sont supportés

## Data Hosting / serveur
Dans cette partie , on va utiliser l'outils AlwaysData: un serveur en ligne gratuit qui permet de créer des API pour accéder aux différents Data . Possibilité de développer avec le langage de votre choix.
Nous pouvons déjà établir que son utilisation se couplera très bien avec Kotlin, car tous les deux développés pour s'adapter avec différent environnent. Ses autres avantages sont :
* Des bibliothèques clients efficaces.
* Support complet.
* Un ensemble de règles de sécurité compréhensif.
always data prévoit une utilisation gratuite, permettant largement de développer l'application sans payer. 

## Backend 
Afin de pouvoir traiter les données facilement , nous pourrons utiliser Kotlin qui permet de créer une harmonie robuste avec les données qu'on tente de récupérer .

# Planning/Conduite du projet

## Sprint 0
Dans cette partie , on va mettre en place l'environnement technologique et définir le sujet clairement , Renseignement et documentation ainsi que la planification . 
## Sprint 1
premièrement , on souhaite mettre en place une application basique où l'utilisateur peut entrer les coordonnées relatifs au produit acheté : saisir le nom du produit et prendre avec l'appareil photo du téléphone l'image de la date de fabrication et d'expiration du produit en question pour ensuite notifier l'utilisateur s'il y a un produit qui va bientôt s'expirer .
## Sprint 2
ce sprint consiste à améliorer l'application et la saisie des différentes dates soient manuscrites ou mal-imprimés ou bien aussi mal-photographié . Après le faite de lire l'information prise en photo , les données seront stockés dans notre serveur et par la suite traités .
## Sprint 3
Durant ce sprint on souhaite analyser les données a travers le machine learning , permettre à l'algorithme de reconnaissance de caractère de mieu capter les différentes formes des lettres et des chiffres . Ainsi que effectuer différents tests aléatoires pour entraîner l'algorithme à lire les différentes formes compliqués ou illisibles .
## Sprint 4
Dans ce sprint , nous souhaitons améliorer notre application et la porter vers de nouveau horizons à travers le concepts de machine learning qui va cumuler les données et en créer une base interne afin d'y stocker les différentes formes possibles ,pour accélérer l’opération de reconnaissance et de lecture de l'image prise par l'utilisateur .

### Les capteurs
* Appareil photo
### Environnement de développement
* Android Studio
### Langage de programmation
* Kotlin

# Les esquisses de notre GUI/Web App
### Interface 1: "Accueil"
Dans cette page il y aura la description de l'application
et un formulaire d'inscription ou bien de connexion

### Interface 2:
Dans cette page l'utilisateur peut consulter sa liste de produit ou 
bien en ajouter d'autres

### Interface 3:
Dans le cas d'ajout d'un nouveau produit, l'utilisateur va entrer le nom du produit
et prendre en photo la date d'expiration 

### [Architecture Logicielle](https://github.com/ghadakhedira/Terminaux-mobiles/wiki/Architecture-Logicielle)
### [Choix Technologiques](https://github.com/ghadakhedira/Terminaux-mobiles/wiki/Choix-Technologiques)
### [Conduite du projet](https://github.com/ghadakhedira/Terminaux-mobiles/wiki/Conduite-du-projet)
### [Les méthodes Agiles](https://github.com/ghadakhedira/Terminaux-mobiles/wiki/Les-m%C3%A9thodes-agiles)