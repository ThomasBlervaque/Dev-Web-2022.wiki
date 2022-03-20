# Architecture 

[Schéma représentant l'architecture de l'application Web]

[Explication textuelle du schéma]

# Backend

**NodeJs**

1. Justification du choix 

* NodeJs est une technologie simple à prendre en main (utilisation du langage Javascript). Ayant déjà développer en javascript par le passé, cela nous permet de ne pas devoir réapprendre tout un nouveau langage et nous offre un gain de temps de développement.

* Le fait d'utiliser des technologies Javascript pour le frontend et le backend nous permet la réutilisation de code et une division des tâches plus simple au sein du groupe.

* NodeJs est apprécié pour sa rapidité. Il utilise la version 8 du moteur développé par google qui permet de compiler très rapidement le javascript en code machine natif. Les tâches interagissant avec une base de données, les lectures/écritures dans les fichiers et les connexions réseaux sont plus rapide avec NodeJs plutôt qu'avec leurs concurrents.

* NodeJs possède une communauté très active, ce qui permet de trouver facilement et rapidement des solutions lorsque nous nous heurtons à un obstacle. De plus, NodeJs possède un gestionnaire de Node package (NPM) comprenant plus de 50 000 modules ce qui permet aux développeur de construire les solutions les plus efficace possible. Le NPM maintint les modules isolés des autres projets, ce qui permet d'éviter les conflits de version.

* NodeJs permet d'avoir des performances optimales. Le fonctionnement de NodeJs est basé sur une boucle événementielle lui permettant de supporter de fortes montées en charge. L'utilisation de NodeJs en tant que serveur web permet de traiter un gros volume de requêtes simultanément de manière efficace.

* NodeJS est une technologie stable qui est utilisé et éprouvée par des géants du web tel que Netflix, Trello, Paypal, LinkedIn, Walmart,... Une politique stricte concernant les mise à jour et le suivi de version en font une technologie stable et solide.


2. Organisation du code

[
![image](https://user-images.githubusercontent.com/93136077/159176494-0d82fbd6-41f2-4c0c-96f8-fe789b31a7e3.png)
]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

![image](https://user-images.githubusercontent.com/93136077/158988069-a3d2988e-f40c-466d-bd05-922e0c27901d.png)


[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : [Technologie choisie]

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

**ReactJs**

1. Justification du choix du framework JS

* ReactJs est doté d'une grande flexibilité et de bonne performances grâce à l'utilisation d'un DOM virtuel permettant au navigateur de ne se mettre à jour qu'en cas de besoin. React a l'avantage de limiter les interactions avec celui-ci.

* ReactJs n'impose pas de bibliothèque spécifique pour la data, il n'est que la partie "Vue" de l'interface. Cela permet une plus grande liberté dans les choix concernant la structure de l'interface.

* La communauté autour de ReactJs est bien plus grande que celle de ses concurrents, donc en cas de problème, trouver une solution en ligne, ou trouver un autre aide sera très rapide et facile. La grande communauté apporte aussi beaucoup de librairies compatibles, et de conseils de développement.

* React utilise une syntaxe spéciale appelée JSX qui permet de mixer l'HTML et le javascript. Cette syntaxe permet d'écrire facilement nos composants.

* ReactJs permet de produire du code simple à lire et donc à comprendre. Cela permet de déterminer facilement quelles sont les fonctionnalités de notre application et donc aide à simplifier la maintenance de l'application. Cela rend également plus facile l'expansion des projets en React dans le temps.

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]