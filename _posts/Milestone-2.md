---
layout: post
title: Milestone 2
---

## Question 1


## Question 2


## Question 3 



## Question 4 - Ingénierie des caractéristiques II
Voici une liste des caractéristiques créées pour cette question. 
| Colonne | Description |
|---|---|
| `game_seconds` | Secondes écoulées depuis le début du match (une période dure 1200 secondes) |
| `period` | Numéro de la période |
| `x`, `y` | Coordonnées du tir sur la patinoire |
| `distance` | Distance entre le tir et le filet attaqué |
| `angle` | Angle du tir par rapport au filet, en degrés où 0 degré est face au filet |
| `shot_type` | Type de tir (wrist, slap, snap, etc.) |
| `last_event_type` | Type de l'événement juste avant le tir (faceoff, hit, giveaway, etc.) |
| `last_x`, `last_y` | Coordonnées de l'événement précédent |
| `time_since_last` | Secondes écoulées depuis l'événement précédent |
| `dist_from_last` | Distance entre l'événement précédent et le tir |
| `rebound` | Vrai si l'événement précédent est un tir au but (shot-on-goal), faux sinon |
| `angle_change` | Lors d'un rebond, écart entre l'angle du tir et celui du tir précédent, mesurés vers le même filet. Vaut 0 si ce n'est pas un rebond |
| `speed` | Vitesse à laquelle le jeu s'est déplacé avant le tir, calculée par `dist_from_last / time_since_last` (pieds/s) |

### Bonus : avantage numérique

| Colonne | Description |
|---|---|
| `pp_elapsed` | Secondes écoulées depuis le début de l'avantage numérique en cours (0 à forces égales) |
| `shooter_skaters_pen` | Nombre de patineurs (sans le gardien) de l'équipe qui tire |
| `opponent_skaters_pen` | Nombre de patineurs (sans le gardien) de l'équipe adverse |

### Comparaison avec le situationCode 
Nous avons identifié que notre suivi des pénalités concorde avec celui du situationCode pour 96,53% des tirs. Les désaccords, environ 3,3% des tirs) proviennent de différentes sources. La principale est le fait que lorsqu'une équipe retire son gardien pour un attaquant supplémentaire, le situationCode compte 6 patineurs, alors que notre suivi, basé uniquement sur les pénalités, en compte 5 (6v5 contre 5v5). Il ne s'agit pas d'une erreur de notre suivi des pénalités, car cette information ne peut pas être déduite des pénalités. Si on exclut ces cas, la concordance monte à environ 99%. 


### Lien vers l'artéfact Wandb : https://forge.coreweave.com/wandb/IFT6758-2026-B07/Milestone2_Q4/runs/t5qki4af/artifacts?nw=nwuserarianechampagne2

## Question 5 

## Question 6 

## Question 7 

## Question 8 





