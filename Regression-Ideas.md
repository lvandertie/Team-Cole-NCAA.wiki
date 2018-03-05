Team1PPG,    Team1NumWins,    Team2PPG,    Team2NumWins,    Winner

63           25               57           23               1


In R:
lm(Winner ~ Team1PPG + Team1NumWins + Team2PPG + Team2NumWins)


Output of regression (dependent variable):
* Win/lose (which means regression would output prob(winning)