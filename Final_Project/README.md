# NBA Finals MVPs: Individual Performance and Team Success

## Project Overview

Although basketball is a team sport, much of the discussion surrounding the NBA focuses on individual players. Fans and the media frequently debate which team will win the championship, who the best player in the world is, and which young players will become the next stars of the league. At the center of these discussions is a larger question: how does an individual player's performance contribute to their team's success?

Determining a player's value is complicated by differences in playing positions, team roles, playing styles, and the evolution of NBA rules across eras. Points, rebounds, assists, steals, and blocks are among the most commonly used statistics to evaluate individual performance and provide a starting point for understanding offensive and defensive contributions. While these traditional box score statistics do not capture every aspect of a player's impact, they offer a useful foundation for statistical analysis.

This project narrows the scope of that broader question by examining the playoff performances of NBA Finals MVPs during the seasons in which they earned the award. The goal is to explore which traditional box score statistics are most strongly associated with their teams winning individual playoff games.

## Research Question

**Which traditional box score statistic recorded by an NBA Finals MVP during their award-winning postseason is most strongly associated with the probability of their team winning a playoff game?**

The analysis also examines whether those relationships remain significant when accounting for other box score statistics and, if available, minutes played.

## Variables

The intended unit of observation is an individual Finals MVP's performance in a single playoff game during their award-winning postseason.

| Variable | Description | Role |
| --- | --- | --- |
| Win/Loss (W/L) | Outcome of the player's team: win = 1, loss = 0 | Response |
| Points (PTS) | Total points scored | Predictor |
| Rebounds (REB) | Total rebounds recorded | Predictor |
| Assists (AST) | Total assists recorded | Predictor |
| Steals (STL) | Total steals recorded | Predictor |
| Blocks (BLK) | Total blocks recorded | Predictor |
| Minutes (MIN) | Minutes played, if available | Potential control |

## Methodology

Because the response variable is binary, logistic regression will be used to examine the relationship between individual performance and team success.

1. **Data acquisition and preparation:** Identify Finals MVPs and obtain their game-level playoff box scores and team outcomes for their award-winning seasons. Clean the data and examine missing values and duplicate observations.
2. **Exploratory data analysis:** Examine the distributions of each statistic, compare performances in wins and losses, and investigate correlations among predictors.
3. **Simple logistic regression:** Fit a separate model for each of the five box score statistics to examine its unadjusted association with winning.
4. **Multiple logistic regression:** Include all five statistics in one model to examine each association while holding the other predictors constant. Consider minutes played as an additional control.
5. **Standardized logistic regression:** Standardize the predictors to compare associations on a common, one-standard-deviation scale. Examine odds ratios, confidence intervals, and p-values.
6. **Dependence and model evaluation:** Assess repeated observations of players and postseason-level clustering when selecting an inference method. If the sample permits, evaluate classification performance on held-out games using accuracy, a confusion matrix, and ROC-AUC. Keep all observations from the same game together; consider holding out entire postseasons to evaluate generalization across seasons.

## Tools and Technologies

- R for data preparation, visualization, and statistical modeling
- `tidyverse` and `ggplot2` for data manipulation and exploratory analysis
- `stats::glm()` for logistic regression
- `pROC` for ROC curves and AUC, if model evaluation is performed
- GitHub for version control and project documentation

## Limitations

- Traditional box score statistics do not fully capture individual impact, including off-ball movement, defensive positioning, spacing, efficiency, and team chemistry.
- Finals MVPs represent a selected group of players on championship-winning teams; findings may not generalize to other NBA players or non-championship teams.
- Differences in eras, pace, rules, playing time, opponents, and team quality may influence observed relationships.
- Steals and blocks were not officially recorded by the NBA until the 1973–74 season, which may limit historical coverage. Missing historical statistics should not be treated as zero.
- Repeated observations of the same players and postseason runs may violate the independence assumptions of ordinary logistic regression.
- Completed-game box scores describe performance during a game. Associations with winning do not establish causation or demonstrate the ability to forecast games before they begin.

## Data Sources

Dataset sources, coverage years, and acquisition details will be documented once finalized.

## Project Status

Research design and proposed methodology. Empirical findings and conclusions will be added after data collection and analysis are completed.

## Academic Context

DATA 607 — Data Acquisition
