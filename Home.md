## Ceci est le wiki - le "TRAC" du projet Q-Pulsed.

Ce github a été créé le 12 décembre 2016, la première séance après notre première soutenance de projet, où nous avons eu 14/20.

A cette date, le premier prototype est fini et nous sommes en train de nous organiser, tout en travaillant sur les DSMap (système de fichiers) et les fonctions mathématiques.


# Le retour : séance 1
Le **09/01/2017** : _changements_:

Changement principal : Notes générés au démarrage du niveau, chaque note a sa position calculée et si elle n'est pas dans l'écran, elle n'est pas calculée

Il faut une seule fonction pour gérer le placement des notes. On a plus besoin de voir les bpms qui suivent et calculer leur déplacement en fonction

delta_time pour se baser sur les milisecondes plutot que la frame

Les DSMap sont transformées en Array: c'est bien plus simple à créer pour stocker des informations


**A faire 👍 **

### Fichiers

1-Les créer

2-Les lire

3-Les analyser


### Partie jeu

Génerer les notes courtes, longues, lasers

Faire des fonctions mathématiques

## Compte-rendu de séance 

Mathieu et Corentin travaillent sur les fichiers

Alix et Brendan travaillent sur les fonctions maths/le code du jeu

Stéven supervise les deux

Alan est parti


#Voir l'avancement au 23/01/2017 sur la feuille fournie à Mme. Jezequel : ci dessous

-Ce qui a été fait

->Approche des contrôles Android (tactile, accéléromètre)

->Lecture/génération de fichier de création de niveau (prototype)

->Calcul de position des notes en fonction du temps

->Changement d'approche sur la gestion de l'affichage : tout est basé sur le temps réel (à la microseconde) plutôt que sur la vitesse du jeu

-Nouvelles méthodes d'acquisition

->mise en place d'un GitHub (non utilisé pour le moment)

->chaque Lundi, une réunion est faite pour voir ce qui a été fait, ce qu'il y a à faire puis une répartition des tâches jusqu'à la semaine suivante

-Autres points:

->Alan Commereuc a quitté l'IUT et donc le groupe

->Une partie du temps a été consacrée à l'apprentisage du logiciel

-Prochains objectifs

->S'intéresser aux autres types de notes

->Adapter la génération à ces nouvelles notes

->Commencer à réaliser un menu

-Objectifs plus lointains

->partie jouable(score,vie,contrôle,...)

->proposer un moyen de visualiser et d'installer plusieurs niveaux

->réaliser un didacticiel

->réaliser le prototype d'un éditeur de niveau

-Objectifs probablement non réalisables

->créer un éditeur de niveau fonctionnel respectant le CDC

###

##Programme du 23/01/2017

->Notes longues | Nouvel objet

->Génération note Gauche/Droite, Longue/Simple, Laser, ... | Mod scripts (faire multi ?)

->Menu (écran titre, play, crédit,tuto(vide))

avec lancement jeu -> room init -> écran titre avec play et crédit et tuto

##

Explication fichiers

lecture ligne par ligne, exemple : 

BPM //bpm à 140

140

32001 //à ce temps ci

0001 //il y aura une note simple gauche

35001

0001

BPM

280

56000

0001

##

##Programme du 26/01/2017

Codage notes longues et laser finies par Stéven et Corentin

Mathieu a avancé la gestion du menu

##

##Programme du 30/01/2017

Présent(s) : Mathieu DUC, Corentin DUCHATELET , Stéven PICARD, Brendan JULIEN

Absent(s) : Alix Lemee

###Tâches

Lecture du fichier de map : Stéven, Corentin

Système de score, etc. : Stéven, Corentin

Gestion des fichiers de musiques  : Brendan, Mathieu

###Avancée des tâches

Gestion des fichiers de musiques : Réglage d'un problème de fonctionnement/Tâche à finir

Lecture du fichier de map : Fini 👍 

Système de score : Validation score notes simples/Tâche à finir

##


##Programme du 06/02/2017

Présent(s) : Mathieu DUC, Corentin DUCHATELET , Stéven PICARD, Brendan JULIEN

Absent(s) : Alix Lemee

###Tâches
Extension GMS pour avoir un dossier accessible à l'utilisateur sur smartphone ( extension payante : 1€ ) : Tout le monde

https://marketplace.yoyogames.com/assets/4257/folderpick

Calculer score, combo... : Stéven, Corentin

Réflexion sur les Feedbacks ? : Tout le monde

Analyse dossiers pour les maps : Mathieu, Brendan

###Avancée des tâches

Extension GMS : 

Calculer score, combo... : Calcul de la précision total du joueur + des combos afin de pouvoir calculer un score ( score non calculé pour le moment )

Réflexion sur les Feedbacks ? :  Reporté

Analyse dossiers pour les maps : Changement de la structure du fichier en un tableau pour avoir le nom des dossiers, et le contenu des dossiers afin de créer le menu de sélection des niveaux


##Avancée lors des vacances

Amélioration du visuel

Implémentation des contrôles pour les notes longues

Réflexion sur les combos

##Programme du 27/02/2017

Présent(s) : Mathieu DUC, Corentin DUCHATELET , Stéven PICARD, Brendan JULIEN

Absent(s) : Alix Lemee

###Tâches

Avancer efficacement pour pouvoir faire une démo lors de la Journée Porte Ouverte

Gestion des lasers : Stéven, Corentin

Gestion des combos : 

###Avancée des tâches

Gestion des lasers : 

Gestion des combos : 

##Programme du 06/03/2017

Présent(s) : la team est au complet !

Absent(s) : alan

###Tâches

Calcul du score : Corentin

Menus : Mathieu

Graphismes du jeu : Alix

Stéven supervise le tout

###Avancée des tâches

Calcul du score / combos / précision terminés.

##Programme du 13/03/2017

Présent(s) : Tout le monde

Absent(s) : 

###Tâches


###Avancée des tâches

##Programme du 20/03/2017

Présent(s) :

Absent(s) : 

###Tâches


###Avancée des tâches

##Programme du 27/03/2017

Présent(s) :

Absent(s) : 

###Tâches


###Avancée des tâches
