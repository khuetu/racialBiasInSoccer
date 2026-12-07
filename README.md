# Generalized Linear Model
Referees' racial bias towards players has been a pressing challenge in every sport, with multiple studies relating skin tone to the number of sanctions and fouls given. <span style="color: blue; ">This study explores the relationship between players' skin tone and the number of yellow cards and ejections received</span>, using data from the Many Analysts, One Data Set project. The data consist of **2053** players and **3147** referees in total, and the data set was made available as a list of **146028** rows, each representing a unique pair of players and referees.

## Variable descriptions
| Variable | Description |
|---|---|
| `playerShort` | Unique player identifier |
| `player` | Player's full name |
| `club` | Player's club/team |
| `leagueCountry` | Country of the league the player belongs to |
| `birthday` | Player's birth date (DD.MM.YYYY) |
| `height` | Player's height in centimeters |
| `weight` | Player's weight in kilograms |
| `position` | Player's position on the team (e.g. Goalkeeper, Defensive Midfielder, etc.) |
| `games` | Number of games played by this player with this referee |
| `victories` | Of those games, the number won by the player's team |
| `ties` | Of those games, the number tied by the player's team |
| `defeats` | Of those games, the number lost by the player's team |
| `goals` | Number of goals scored by this player |
| `yellowCards` | Number of yellow cards received by this player from this referee |
| `yellowReds` | Number of double yellow cards received by this player from this referee |
| `redCards` | Number of red cards received by this player from this referee |
| `photoID` | ID of the player's photo |
| `rater1` | Rating of player's perceived skin tone by the first rater (1 to 5 scale, where 1 is "very light skin" and 5 is "very dark skin") |
| `rater2` | Rating of player's perceived skin tone by the second rater (1 to 5 scale) |
| `refNum` | Referee's identification number |
| `refCountry` | Referee's country identification number |
| `Alpha_3` | Referee's country three-letter code |
| `meanIAT` | Mean implicit bias score (from the Implicit Association Test) for the referee's country; larger values indicate higher implicit bias |
| `nIAT` | Sample size for the IAT score in the referee's country |
| `seIAT` | Standard error for the IAT score |
| `meanExp` | Mean explicit bias score for the referee's country; higher feelings indicate higher explicit bias |
| `nExp` | Sample size for the explicit bias score in that country |
| `seExp` | Standard error for the explicit bias score |

## References
Silberzahn, R., Uhlmann, E. L., Martin, D. P., Anselmi, P., Aust, F., Awtrey, E., … Nosek, B. A. (2018). Many analysts, one data set: Making transparent how variations in analytic choices affect results. *Advances in Methods and Practices in Psychological Science, 1*(3), 337–356. https://doi.org/10.1177/2515245917747646
Wu, S., & Reinhart, A. (2024, June 25). *Bias in soccer refereeing*. CMU S&DS Data Repository. https://cmustatistics.github.io/data-repository/psychology/many-analysts.html 

This analysis is submitted as the final project for Generalized Linear Models (Fall 2026-2027) at Wake Forest University. 
