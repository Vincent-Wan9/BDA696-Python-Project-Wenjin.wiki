To make a predictive model for my response variable (home_team_win), I generate a ton of features which might be able to help determine the value of the response variable. The features are generally baseball statistics which play an important role in evaluating the progress of a team. In this study, I select and calculate the features based on the info from Wikipedia (Baseball Statistics). 

# Basic Baseball Statistics

Some features can be directly extracted from the baseball database such as Plate Appearance, atBat, Hit, and Walk. They require minimal efforts when coming up with my feature list as they are already available. 

# Advanced Baseball Statistics

Due to the limited number of features existed in the database, I calculate some new features in hopes of enhancing the predictive power of my ML model. (e.g. Batting average, slugging percentage, and home runs per hit)

# Data Conversions

* Data length: 16188 observations from 2007-02-26 to 2012-06-28 
* Take difference between home team and away team
* Rolling over last 60 days and 200 days separately (so two versions of dataset to try)
* Any missing value?
  * “Home_Run” and “Strikeout” (replace it with the mean)
* Lose some observations during table joining
  * 10913 observations from 200-day
  * 10852 observations from 60-day
  * 16188 observations from original

