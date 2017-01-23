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


#Voir l'avancement au 23/01/2017 sur la feuille fournie à Mme. Jezequel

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

