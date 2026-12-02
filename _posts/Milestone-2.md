---
layout: post
title: Milestone 2
---

## Question 1


## Question 2


## Question 3 



## Question 4 - Ingénierie des caractéristiques II
Here is a list of the features created for this question.

| Column | Description |
|---|---|
| `game_seconds` | Seconds elapsed since the start of the game (one period lasts 1200 seconds) |
| `period` | Period number |
| `x`, `y` | Coordinates of the shot on the rink |
| `distance` | Distance between the shot and the net being attacked |
| `angle` | Angle of the shot relative to the net, in degrees, where 0 degrees is facing the net |
| `shot_type` | Type of shot (wrist, slap, snap, etc.) |
| `last_event_type` | Type of the event just before the shot (faceoff, hit, giveaway, etc.) |
| `last_x`, `last_y` | Coordinates of the previous event |
| `time_since_last` | Seconds elapsed since the previous event |
| `dist_from_last` | Distance between the previous event and the shot |
| `rebound` | True if the previous event is a shot on goal, false otherwise |
| `angle_change` | On a rebound, the difference between the angle of the shot and the angle of the previous shot, both measured toward the same net. Equals 0 if it is not a rebound |
| `speed` | Speed at which play moved before the shot, calculated as `dist_from_last / time_since_last` (feet/s) |

### Bonus: Power play

| Column | Description |
|---|---|
| `pp_elapsed` | Seconds elapsed since the start of the current power play (0 at even strength) |
| `shooter_skaters_pen` | Number of skaters (excluding the goalie) on the shooting team |
| `opponent_skaters_pen` | Number of skaters (excluding the goalie) on the opposing team |

### Comparison with the situationCode

Our penalty tracking matches the situationCode for 96.53% of shots. The disagreements, about 3.3% of shots, have several sources. The main one is when a team pulls its goalie for an extra attacker. The situationCode then counts 6 skaters, but our tracking only uses penalties, so it counts 5 (6v5 instead of 5v5). This isn't an error in our penalty tracking, because the penalties alone don't contain this information. If we exclude these cases, the match rate rises to about 99%.

### Link to the Wandb artifact: https://forge.coreweave.com/wandb/IFT6758-2026-B07/Milestone2_Q4/runs/t5qki4af/artifacts?nw=nwuserarianechampagne2

## Question 5 

## Question 6 

## Question 7 
Here is a summary of the models : 
| Model | Validation AUC | Test AUC (regular season) | Test AUC (playoffs) |
|---|---|---|---|
| LR distance | 0.69 | 0.69 | 0.67 |
| LR angle | 0.56 | 0.56 | 0.58 |
| LR distance + angle | 0.71 | 0.72 | 0.69 |
| Tuned XGBoost | 0.76 | 0.75 | 0.75 |
| Neural network | 0,76 | 0.75 | 0.75 |

### 7.1 Regular season 2023/24
<img width="640" height="480" alt="q7_regular_cumulative_goals" src="https://github.com/user-attachments/assets/d2d88655-7a9e-4112-ae3f-02e7740e5aa1" />

*Figure 7.1a – Cumulative proportion of goals as a function of the shot probability percentile (2023/24 regular season).*

<img width="640" height="480" alt="q7_regular_goal_rate" src="https://github.com/user-attachments/assets/474366b6-d60e-4c13-900e-0bb0eb768c7a" />

*Figure 7.1b – Goal rate as a function of the shot probability percentile (2023/24 regular season).*

<img width="640" height="480" alt="q7_regular_reliability" src="https://github.com/user-attachments/assets/0e28c0bc-1034-482e-9830-bc37887300c1" />

*Figure 7.1c – Reliability diagram (2023/24 regular season).*

<img width="640" height="480" alt="q7_regular_roc" src="https://github.com/user-attachments/assets/790460e4-0334-46db-a80f-a185f13946d7" />

*Figure 7.1d – ROC curves of the 5 models on the 2023/24 regular season test set.*

The goal rate and cumulative goal plots show the same ranking. When we sort shots from most to least dangerous according to XGBoost or the neural network we see that the top 20% of shots contain about 45% of all goals. The angle-only model does much worse because its cumulative curve is almost a straight diagonal line so it barely does better than picking shots at random. The reliability diagram shows whether the predicted probabilities are realistic. We observe that XGBoost is quite well calibrated up to about 0.75. The neural network is a little too confident at around x = 0.55, it predict that there's about a 55% chance of a goal but in reality, only about 29% of them went in. Also, the neural network did not beat XGBoost, they both have the same AUC. 


### 7.2 Playoffs 2023/24
<img width="640" height="480" alt="q7_playoffs_cumulative_goals" src="https://github.com/user-attachments/assets/5f895aae-00af-4795-8783-817829bcc24b" />

*Figure 7.2a – Cumulative proportion of goals as a function of the shot probability percentile (2023/24 playoffs).*

<img width="640" height="480" alt="q7_playoffs_goal_rate" src="https://github.com/user-attachments/assets/222a295d-0688-4a5a-b072-3926a3a013ae" />

*Figure 7.2b – Goal rate as a function of the shot probability percentile (2023/24 playoffs).*

<img width="640" height="480" alt="q7_playoffs_reliability" src="https://github.com/user-attachments/assets/a6ddc34d-cf71-4115-aed4-64a86842006c" />

*Figure 7.2c – Reliability diagram (2023/24 playoffs).*

<img width="640" height="480" alt="q7_playoffs_roc" src="https://github.com/user-attachments/assets/9ce1a627-ee29-4c69-ad5b-3ac061d1e65e" />

*Figure 7.2d – ROC curves of the 5 models on the 2023/24 playoffs test set.*

All curves are noticeably noisier than in the regular season because the playoff set contains far fewer shots, fewer games. This shows up mainly in the goal rate per percentile and in the reliability curves. In particular, the neural network is very overconfident at high probabilities, for exemple, it says a shot has more than an 80% chance of being a goal, but only about 25–40% of those shots actually go in. While XGBoost stays better calibrated. Overall, the ranking of the models and their ability to order shots are similar to the regular season, but calibration is less stable.

## Question 8 





