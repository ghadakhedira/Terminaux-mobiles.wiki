# Choix du langage de programmation:
## Pourquoi on a choisi **Java**?

### 1. Java est sécurisé, aucune menace pour la sécurité car rien n'est exécuté en dehors de la JVM
### 2. Paradigmes orientés objet.
### 3. Paradigmes orientés objet.
### 4. Riche ensemble de fonctionnalités de base (les fonctionnalités de base de Java sont complètes et vastes. De plus, elles sont régulièrement mises à jour et maintenues par oracle).
### 5. JVM (optimisé pour Android): une machine virtuelle facilite la vie d'un développeur / programmeur. Android utilise dalvik, une machine virtuelle optimisée pour répondre aux besoins d’Android.
### 6. Frameworks & Classes: en dehors de la bibliothèque principale, Java dispose de nombreux cadres et classes pour des fonctionnalités telles que la mise en réseau, le filetage, les opérations d'E / S. Les programmeurs peuvent ainsi exploiter ces qualités dans leurs applications.
### 7. Nature open source de java et android.

![Les langages les plus demandés ](https://anomaly.developpez.com/article/langages-2018.png)

# Choix des outils de la Machine Learning :
## Pourquoi on a choisi **Google Vision**?

### Google a encapsulé ses modèles d'apprentissage automatique dans une API pour permettre aux développeurs d'utiliser leur technologie Vision. L'API Vision peut rapidement classer les images en milliers de catégories et leur attribuer des étiquettes judicieuses. Il peut même détecter des objets individuels, des visages et des morceaux de texte dans une image.

### À un très haut niveau, l'API Vision de Google vous permet de faire deux choses:
### 1. Utilisez l'API directement à partir de votre code pour effectuer une analyse d'image puissante à l'échelle.
### 2. Construisez des modèles personnalisés à l'aide de l'API pour permettre plus de flexibilité pour votre cas d'utilisation particulier.

### Cette API est particulièrement utile car, à l’heure actuelle, le besoin de praticiens «Full-Stack» augmente très rapidement. Maintenant, considérons un scénario dans lequel un développeur Web Full-Stack (cela signifie essentiellement que le développeur est équipé à la fois des technologies front-end et back-end liées au développement Web) est invité à créer un site Web qui prend des images et détecte son type. . Or, cela nécessiterait certainement une bonne connaissance de Computer Vision (s’ils ne le font pas déjà) car le développeur devra donner des instructions à son code d’arrière-plan de manière à pouvoir détecter avec précision une image donnée. En outre, supposons que la date limite n’est pas très longue.

### Maintenant, dans une situation comme celle-ci, si les développeurs commencent à apprendre Computer Vision à partir de rien, puis implémentent les tâches requises, ils risquent davantage de ne pas respecter l'échéance. Au lieu de cela, s'il  utilise des modèles de vision informatique pré-formés et apprend les concepts sous-jacents au fur et à mesure qu'ils avancent dans le développement, ce serait plus pratique. C’est précisément l’une de ces situations où l’API Vision est très utile. L'API fournit de nombreux modèles pré-formés à la pointe de la technologie pour répondre à de nombreux cas d'utilisation métier réels.
![Google Vision Position](https://d2slcw3kip6qmk.cloudfront.net/marketing/techblog/managed-computer-vision-services/service-constraints-comparison-table-v2.png)


# Data Hosting / serveur

### Dans cette partie , on va utiliser l'outils AlwaysData: un serveur en ligne gratuit qui permet de créer des API pour accéder aux différents Data . Possibilité de développer avec le langage de votre choix.
### Nous pouvons déjà établir que son utilisation se couplera très bien avec Java, car tous les deux développés pour 
### s'adapter avec différents environnents. 
### Ses autres avantages sont :
### * Des bibliothèques clients efficaces.
### * Support complet.
### * Un ensemble de règles de sécurité compréhensif.
### Always data prévoit une utilisation gratuite, permettant largement de développer l'application sans payer. 

# Choix de l'algorithme

### Notre algorithme est un algorithme non supervisé qui sert à faire la segmentation,dans ce cas on a choisi Kmeans qui distribue l'image en un nuage de points et qui les regroupent selon des points centraux

