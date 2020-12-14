Réalisée par :
Bombaert Andréas
De Dryver Cédric
30 Octobre 2020

***


### Table des matières
## 1 Le client 
## 2 Le projet 
## 3 Les objectifs 
## 4 Intervenants
## 5 Cible/Utilisateurs 
## 6 Demandes fonctionnelles
## 7 Charte graphique et ergonomique 
## 8 Enveloppe budgétaire 
## 9 Planification et organisation 
## 10 Contraintes 
## 11 Diagramme UML 
## 12 Architecture Hardware Software



## 1 Le client 👍 

    Monsieur Daniel est un passionnée de jeux vidéos rétro et il organise
notamment des tournois ou se défient des joueurs sur différents jeux.
Pour organiser ces tournois, il lui arrive de devoir utiliser des versions
modifiées des jeux pour les adapter au mode multijoueur


## 2 Le projet :

     Monsieur Daniel veut donc assembler ses 2 passions, notamment avec
un jeu qu’il affectionne tout particulièrement : Pac-Man. Il aimerait donc
un Pac-Man en duel sur le même ordinateur afin de simplifier le cout de ses
tournois.
Il souhaiterait donc disposer d’une application Pac-Man duel afin d’animer ses tournois les plus rocambolesques.
Il a choisit Pac-Man car c’est un classique des jeux de bornes d’arcades.
C’est donc, selon lui, nécessaire d’avoir cette figure emblématique dans ses
tournois. De plus, il aimerait ajouter a ses tournois une rivalité face a face,
que les joueurs s’affrontent dans un même endroit, cote-à-cote, afin de rajouter un petit plus lors des parties (car avant les tournois étaient principalement sans cotés social, seulement des joueurs qui ont pour objectif de faire
le meilleur score), alors qu’avec un face a face, il va y avoir de la rivalité et
plus de concentration, ce qui rend la compétition meilleur et plus complexe
a la fois !

## 3 Les objectifs :

    L’objectif du client est d’avoir une application fonctionnelle qui permet
a deux utilisateur de se défier entre eux pour faire le plus gros score sur Pac
Man, avec un système de meilleur score, mais aussi avec un mode solo afin
de s’entrainer.

## 4 Intervenants :

  * — Le client, Monsieur Daniel
  * — Le prestataire, 2TL1-4, composé de Cédric de Dryver et Andréas Bombaert
  * — Les joueurs qui s’affronteront sur le jeu

## 5 Cible/Utilisateurs : 

     La version multijoueurs finale est destinée aux joueurs qui souhaiteront
s’affronter dessus dans le cadre de tournois ou pour déterminer qui d’entre
eux est le meilleur joueur

## 6 Demandes fonctionnelles

1. L’utilisateur peut choisir entre une partie solo ou duel.
2. Les deux modes doivent respecter le jeu de base au mieux possible, du
comportement des ennemis, jusqu’à la bande son du jeu.
3. Pour le mode solo, ¸ca sera un mode qui fera office d’entrainement ou
de performance .Il pourra s’entrainer tout seul
4. Le mode duel, doit se passer sur une seule et même machine, devoir
 allouer un pc par joueur serait trop couteux pour le tournois, donc une
 partie doit se passer sur 1 seul écran et donc sur un même clavier.
5. Il y aura donc 1 gagnant et 1 perdant sur le même PC. Nous tenons
 a féliciter les meilleurs joueurs qui auront réussi a battre des records.
 Nous pointons donc l’importance de sauvegarder les scores de tout les
 joueurs.
 6. Afin de respecter les traditions de jeux d’arcades, nous souhaitons que
le joueurs ne puisse seulement enregistrer un pseudo sans vérification
par mot de passe. Nous n’utiliserons pas de gestion de compte, seul
le pseudo du joueur nous intéresse, il aura le choix d’enregistrer un
pseudo, ou pas. Si il n’enregistre pas de pseudo lors du tournois il ne
sera pas pris en compte dans les point et il sera donc éliminé de la
compétition
7. les scores seront affichés sur une page python a l’application, ce site
web devra afficher les meilleurs score et les scores du joueur quand il
a recherché son nom dans un filtre. Il pourra de même comparer son
score avec d’autre joueur.
8. Dans le menu principal, il devra y avoir plusieurs fonctionnalités :
a) Une fonctionnalité mode de jeu, un choix de carte et le lancement
d’une partie.
(b) Une seconde fonctionnalité qui permettra de montrer les
meilleurs score si le joueur s’est bien authentifié lors de la partie ou
il a réalisé son meilleur score. Le bouton ouvrira une page python
dans l’application qui va répertorier les meilleurs score avec un onglet pour trouver son pseudo et un outil de comparaison de
score avec les autres joueurs.
(c) Et un dernier bouton qui ouvrira un menu d’option pour le son.
9. Les touches pour le contrôle du PacMan du joueur 1 devront être
différentes de celles du joueur 2 mais elles doivent être User-Friendly
et être assez simple a la prise en main. .
10. Le score sera comptabilisé comme le jeu de base, et le nombre de niveau
ne sera pas infini, fidèle au jeu de base, si un joueur atteint le niveau
256, le jeu s’arrête et félicite le joueur.
11. Les joueurs disposeront de 3 vies, mais si ils dépassent un certain palier
de points, une vie supplémentaire sera attribué au joueur ayant dépassé
ce palier.
12. Il y aura 3 cartes différentes. La première sera celle du jeu d’origine, et
les deux autres seront des création de votre part.

## 7 Charte graphique et ergonomique

Monsieur Daniel est un féru du jeu Pac-Man, il est donc très attaché a
la charte graphique ! Il aimerait donc une interface simple, avec les couleurs
phares du Pac-Man, c’est a dire du noir pour l’arrière plan, le bleu pour les
mur et les contours des boutons, la police d’écriture un peu pixélisé, sans
courbe. Le personnage principal sera évidemment jaune.

## 8 Enveloppe budgétaire

Le prestataire et le client ont conclu un accord pour un budget de 3200€
Hors TVA, à savoir 80€/h et donc 40h. La réception du budget se fera en 2
parties, la première moitié en avance pour le bon déroulement du projet et
l’autre moitié à la livraison finale du produit. Le client est prêt à rémunérer
le prestataire pour des éventuelles heures supplémentaires nécessaires à la
production.

## 9 Planification et organisation

Le projet sera réalisé sur une durée de 2 mois, avec mise à jour de l’état
d’avancement hebdomadaire pour permettre au client de constater l’avancée
du produit.
Un MVP sera d’abord réalisé pour que le client puisse valider et approuver la poursuite du projet.
La livraison du produit final se fera lorsque le client aura validé celui-ci
et quand toutes les demandes auront été satisfaites

## 10 Contraintes

Monsieur Daniel souhaite que l’application soit développée en python
car c’est le langage avec lequel il pourra amener de nouvelles fonctionnalités
si de nouvelles idées lui viennent.

## 11 Diagramme UML

Il y aura 2 classes mères, à savoir les entités et la carte, les deux interagiront entre elles pendant les parties. Les classes découlant de la classe
Entité seront le Pacman et les Fantomes. La classe Pacman sera celle destinée au joueur et la classe Fantomes permettra de générer les 4 ennemis. La
classe mère Carte quand `a elle permettra de générer la carte et de se mouvoir
dessus.

![Image du diagramme UML](https://image.noelshack.com/fichiers/2020/51/1/1607937195-uml-retry.png)

## 12 Architecture Hardware Software

— L’application affichera donc une interface graphique et une interface
console, le ou les utilisateurs pourront choisir sur quelle interface ils
vont jouer / s’affronter. Ils pourront accéder a une page python qui
affichera leurs scores avec l’aide d’une base de donnée qui retiendra les
scores enregistrés via l’application.

![Image diagramme d'architecture](https://image.noelshack.com/fichiers/2020/51/1/1607937195-fricadelle.png)


