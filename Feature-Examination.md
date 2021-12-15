# Understanding Response and Predictors

* No NA value among predictors
* No constant variance feature
* All features are numerical data type
* Home team has 54.8% win the game
* Using Logistic regression as my baseline model, its performance accuracy on raw data: 54.65% 

![response variable](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/response%20variablepng.png)

**Fig. 1** Distribution plot for response variable

# Feature Importance
## Random Forest

![random forest importance rank](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2015.56.46.png)

**Fig. 2** Importance ranking based on random forest

* Two features (batting Triple_Play & pitching Triple_Play) at the bottom are removed because their importance score is extremely low when comparing to other features.
* Performance accuracy: 54.65% --> 54.78% 

## P-value and t-score

![p-value](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2016.22.00.png)

**Fig. 3** A table for predictors with high p-value

* Removing features based on random forest, DMR and p-value 
* performance accuracy: 55.03% (RF&DMR) --> 55.13%



## Difference with Mean of Response (DMR)

![DMR](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2015.59.30.png)

**Fig. 4** A table for the four predictors with lowest DMR

DMR (Bigger the number, better the predictor) is calculated by the following steps: 
1. Bin candidate predictor variable
2. Compute the average value of response for the predictors in each bin
3. Compare this with the population average response
4. Square the difference, sum them up and divide by number of bins

To sum up, 
* Average value of weighted difference with mean of response is 0.0405
* These four predictors have extremely low weighted difference with mean of response
* Removing features based on random forest and DMR, performance accuracy: 54.78% (RF) --> 55.03%


# Brute-force Variable Combination

![brute_force](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/brute_force.png)

**Fig. 5** An extract of brute-force table

Here, I combine features together (Continuous with continuous, Continuous with categorical, & Categorical with categorical) in hopes of coming up with new features. The plot shows the top 10 variable combinations.

* Among the 40 selected features, their average value of weighted difference with mean of response is 0.0405
* No significant variable combinations in this study (highest value is 0.004 & the plots show no patterns)

# Correlation Between Predictors

![corr table 1](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2016.28.17.png)

![corr table 2](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2016.28.24.png)


* High correlation threshold: >0.6 correlation coefficient 
* Remove all related predictors from 2nd column
* Remove features based on random forest, DMR, p-value and correlation, performance accuracy: 55.13% (RF & DMR & P-value) --> 55.54%


**It turns out only 11 features are selected after examining random forest, p-value, DMR, correlation**

