# Predicting NBA Player Plus-Minus from Box Score Statistics

Short machine learning project on whether player box score data can classify if a player's plus-minus ends positive or non-positive in the same game.

## What is in the project

- dataset: 2023-2024 NBA box scores
- unit of analysis: one player in one game
- target: sign of `PLUS_MINUS`
- models: Logistic Regression, Random Forest, SVM
- evaluation: grouped train/test split by `GAME_ID`

## Main result

- best model in the compact notebook: Logistic Regression
- best test ROC AUC: about `0.69`
- SVM finished close behind
- Random Forest was weaker predictively, but useful for feature interpretation

## Main takeaway

Box score variables contain real signal, but plus-minus is still a noisy target shaped by lineup context, team effects, and game flow.

The most informative variables were mainly shooting efficiency, points, rebounds, assists, and minutes played.

## Files

- `nba-plus-minus-classification.ipynb` - concise modeling notebook
- `UM_Projekt_Filas_Lubonski.ipynb` - original full notebook
- `NBA-BoxScores-2023-2024.csv` - dataset
- `requirements.txt` - Python dependencies

## Run

Install dependencies from `requirements.txt` and open `nba-plus-minus-classification.ipynb`.