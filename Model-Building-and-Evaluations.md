# Machine Learning Models
Three versions of dataset are analyzed:

1. Raw data (all 40 features)
2. Feature Selection (remove highly correlated and less important features, it turns out 11 feature left)
3. PCA (80% explained variance)

The above data was split into 70% training and 30% testing (Before splitting, I sort data by local date, test data will be the latest).

Since the data is slightly imbalanced, I perform 10 fold cross-validation on training data (it's not necessary, mainly for experimental purpose). 

Below is the techniques I used:

1. Support Vector Machine (SVM)
2. Logistic Regression (LR)
3. Random Forest (RF)
4. Naive Bayes (NB)
5. Decision Tree (DT)
6. K-Nearest Neighbors (KNN)

# Principal Component Analysis

![PCA](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/Screenshot%202021-12-14%20at%2017.46.44.png)

* PCA reduce features from 40 to 14

# Model Performance Comparison 

![accuracy_raw_boxplot](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/accuracy_raw_boxplot)

![accuracy_fs_boxplot](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/accuracy_fs_boxplot)

![accuracy_pca_boxplot](https://github.com/Vincent-Wan9/BDA696-Python-Project-Wenjin/blob/master/Imag/accuracy_pca_boxplot)

* SVM, Logistic Regression and Naïve Bayes have similar model performance
* Logistic regression on PCA data seems to be the best among all. Because one average it achieves 56% accuracy. 
* In the next session, I use test data to fit these three dominant ML model. 
