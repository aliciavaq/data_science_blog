---
layout: post
title: Milestone 2
---

## Question 1


## Question 2


## Question 3 



## Question 4 - Ingénierie des caractéristiques II
Voici une liste des caractéristiques créées pour cette question. 
game_seconds : Les secondes écoulées depuis le début du match où une période est 1200 secondes. 
period : Le numéro de la période
x, y : Ce sont les coordonnées du tir sur la patinoire
distance : La distance entre le tir et le filet attaqué
angle : L'angle du tir par rapport au filet 
shot_type : Le type de tir, comme wrist, slap, snap, etc.
last_event_type : Le type de l'évènement avant le tir comme une faceoff, hit, giveaway, etc.
last_x, last_y : Les coordonnées de l'évènement précèdent
time_since_last : Les secondes écoulées depuis l'évènement précèdent 
dist_from_last : La distance entre cet évènement précèdent et le tir 
rebound : Vrai si l'évènement précèdent est un tir au but (shot-on-goal), faux sinon 
angle_change : C'est l'écart entre l'angle du tir et celui du tir précèdent lors d'un rebound, mesurés vers le même filet. Il est à 0 si ce n'est pas un rebound. 
speed : La vitesse le jeu s'est déplacé avant le tir. Calculer par dist_from_last / time_since_last (pied/s)
Bonus avantage numérique : 
pp_elapsed : Secondes écoulées depuis le début de l'avantage numérique en cours (0 si forces égales)
shooter_skaters_pen : Nombre de patineurs (sans le gardien) de l'équipe qui tire 
opponent_skaters_pen : Nombre de patineurs (sans le gardien) de l'équipe adverse 


