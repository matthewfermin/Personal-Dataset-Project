
# How accurately do expected goals (xG) predict the actual number of goals scored by Premier League forwards during the 2023-2024 Premier League season.
 ## Introduction/Motivation
As a collegiate level soccer athlete, I have always been interested in professional soccer and watched professional leagues such as La Liga (Spanish League), Premier League (English League), and the UEFA Champions League. My interest led me to investigate the accuracy of a relatively new statistic, expected goals (xG). With the rise of technology and apps created just for soccer news, stats, and quick access to results across the entire world, new statistics have been created to evaluate a team's offense and defensive success. The statistic xG only became a common stat to use in 2017, when the popular show Match of the Day began to use it regularly to evaluate a team's offensive production.

 ## Data Cleaning/Processing
In order to obtain the actual dataset I had to open the dataset in R by installing the ISAR package, and then I was able to access the original dataset. The original dataset contained 580 Premier League players from all 20 Premier League clubs during the 2023-2024 season. To process the data, I first filtered the dataset to only include forwards (players whose jobs are to score goals) and to have at least 900 minutes in Premier League play (at least 10 full games of Premier League play). After I filtered out players to just have forwards and players with at least 900 minutes, I kept the players that were the highest scorers for their team. This resulted in 20 players (one from each team). I also removed columns that I thought seemed irrelevant to the big question being asked. I only kept relevant information such as player name, team, minutes played, expected goals, and actual goals scored. Having just these variables allowed me to measure to see if expected goals over predicts actual goals or under predicts actual goals.


## Visualization
![Linear Regression Graph](Premier_League_Regression.png)
To investigate the relationship between actual goals and expected goals, I created a simple linear regression model using expected goals and the independent variable with actual goals scored being the dependent variable.

## Analysis
 The graph shows a strong linear positive correlation between actual goals scored and expected goals. Each data point represents a specific Premier League player, and the regression line showcases the overall relationship between actual goals and expected goals.

The regression model gave back an equation of ŷ = 2.28284 + 0.89386x where ŷ represents the predicted number of goals scored and x represents expected goals. The slope of the line of best fit means that for one unit increase in expected goals, a player's actual goal count is supposed to increase by 0.89386. Furthermore, the R^2 value is 0.8237 which means that the independent variable, expected goals, accounts for 82.37% of the variability for actual goals. This shows that the model is close to the data and shows a strong predictability in the sample. However, since in the game of soccer it is impossible to score 0.89386, I think it is more fitting to interpret that since this number is fractional, this value represents an average predicted change across the sample of players. The slope being close to one suggests that expected goals and actual goals increase at similar rates, although the relationship is not perfectly proportional (1 to 1).

## Residual Analysis
![Residual Plot](Residual_Plot.png)

 The residual plot shows a random scatter, supporting the appropriateness of the linear fit. More importantly though, I would like to focus on the relatively big range of residuals (-4 to 4). The residual plot shows how some players overperformed relative to the regression model they had (positive residuals) and also shows how some players underperformed relative to the regression model (negative residuals), but does this mean that the players who overperformed are better finishers than the players who underperformed?-- Not necessarily, some caveats of expected goals include are the fact that it does not account for goalkeeper quality or the quality of the finisher, misses pre-shot work (movement that led to the shot), and is skewed with penalties and rebounds. Overall, expected goals (xG) are a great way to understand the quality and quantity of a player's scoring opportunities, but they have some key caveats that can misrepresent a player.




