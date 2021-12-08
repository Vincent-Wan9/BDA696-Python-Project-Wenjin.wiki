# Introduction



The baseball database has 31 tables which contain information about the 2007-2012 Major League Baseball (MLB) seasons.
 
The major tables used in this project are 
1. "game" consists of game_id, local_date, etc
2. "team_batting_counts" consists of game_id, team_id, atBat, Hit, Double_Play, Strikeout, etc. 
3. "team_pitching_counts" (similar to "team_batting_counts")


In this project, I try to predict if the home team will win a given game. So this is a binary classification problem. The predictors will be generated and extracted from baseball database using SQL. After cleaning the data, six ML models are used to 

 

# Reproducible with Docker Application

The project has been wrapped up in containers which include:

SQL script to extract needed data from "Baseball" database
several Python scripts to run necessary analysis 
requirements.txt to download necessary Python libraries




