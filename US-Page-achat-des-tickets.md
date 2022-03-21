# US Page achat des tickets

En tant qu'utilisateur je veux avoir accès à une page afin d’acheter mon/mes ticket(s) pour le festival

## valeurs d’importance : 
Élevé, car c’est un des buts principale du site (vendre des places pour le festival)
Difficulté : abordable
Temps de travail estimé : 20h

## Complexité de l'US :
Cette US semble assez complexe a réaliser du a l'implémentation du au système d'achat des tickets qui est lié a la base de donnée (mangoDB) 
## Valeur de l'US :
Pour le client, cette US est primordial car comme dit plus haut , c'est le but même de site que de vendre des tickets pour son festival 

## description :
Accessible depuis la page des navigation, la page contiendra différentes formules pour accéder au festival, le tout sera lié a la db pour savoir la quantité de place restante pour ne pas vendre des places qui n’existe pas.
Une fois avoir choisis ses places elles seront ajouter à un panier pour ensuite procéder au payement.

A tester :
-acheter plusieurs tickets du meme type
-acheter 0 tickets
-supprimer des tickets dans le panier
-acheter plusieurs tickets de type different
-ajouter tickets dans le panier et ensuite recharger la page

## Dépendance technique : 
Base de donnée (MangoDB) : 
[table pas encore crée donc à remplir plus tard]
## maquette :
<img width="505" alt="Capture d’écran 2022-03-21 à 11 15 28" src="https://user-images.githubusercontent.com/99662408/159264089-0f1b5396-ff67-467e-b19e-1145a71673d8.png">


## critères d’acceptation :

Bouton Tickets présent dans la barre de navigation
Pouvoir acheter en toute sécurité différents types de tickets
Pouvoir accéder a son panier pour valider l’achat
Nombre tickets disponible actualiser en « direct » garce à la db.