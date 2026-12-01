
# How accurately do expected goals (xG) predict the actual number of goals scored by Premier League forwards during the 2023-2024 Premier League season. 
## Introduction/Motivation
As a collegiate level soccer athlete, I have always been interested in professional soccer and watched professional leagues such as La Liga (Spanish League), Premier League (English League), and the UEFA Champions League. My interest led me to investigate the accuracy of a relatively new statistic, expected goals (xG). With the rise of technology and apps created just for soccer news, stats, and quick access to results across the entire world, new statistics have been created to evaluate a team's offense and defensive success. The statistic xG only became a common stat to use in 2017, when the popular show Match of the Day began to use it regularly to evaluate a team's offensive production. 

## Data Cleaning/Processing
In order to obtain the actual dataset I had to open the dataset in R through by installing the ISAR package, and then I was able to access the original dataset. The original dataset contained 580 Premier League players from all 20 Premier League clubs during the 2023-2024 season. To process the data, I first filtered the dataset to only include forwards (players whose jobs are to score goals) and to have at least 900 minutes in Premier League play (at least 10 full games of Premier League play). After I filtered out players to just have forwards and players with at least 900 minutes, I kept the players that were the highest scorer for their team. This resulted in 20 players (one from each team). I also removed columns that I thought seemed irrelevant to the big question being asked. I only relevant information such as player name, team, minutes played, expected goals, and actual goals scored. Having just these variables allows me to measure to see if expected goals over predicts actual goals or under predicts actual goals.


## Visualization
