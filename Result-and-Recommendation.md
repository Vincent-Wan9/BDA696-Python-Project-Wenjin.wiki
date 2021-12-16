![](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2017.48.58.png)

Fig. Accuracy performance on test data

* Logistic regression defeats other 5 ML models
* PCA data is the best
* 60-day rolling data is better than 200-day rolling

As shown in below, I used the best model with best dataset to generate confusion matrix and classification report. 

# Confusion Matrix

![](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2017.49.21.png)

From the confusion matrix, we can notice the logistic regression model tends to predict more positive value (home team win). 2804 observations on test set are predicting that home team wins the game. In fact, the true value is just 1777 observations. It is believed that the bias result from the imbalanced dataset. 

# Classification Report

![](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2017.49.08.png)

Classification report confirms the same performance between test data and cross-validation on training data. Both produce 56% accuracy. 

# Future Work
* Might need to balance the response class before fitting the models.
* Generate a ton of features in hopes of improving accuracy performance. 
