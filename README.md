# decision-tree-classifier-to-predict-whether-a-customer-will-purchase-a-product-or-service
a decision tree classifier to predict whether a customer will purchase a product or service based on their demographic and behavioral data. Use a dataset such as the Bank Marketing dataset from the UCI Machine Learning Repository.
# Data Science Pipeline
The following steps are crucial in this project
  1. Problem statement / Project objective
  2. Data extraction
  3. Exploratory Data Analysis
  4. Data cleaning
  5. Data preprocessing
  6. Model implementation
  7. Model evaluation
# Problem statement / Objective 
  The objective of this project is Build a decision tree classifier to predict whether a customer will purchase a product or service based on their demographic and behavioral data. Use a dataset such as the Bank Marketing dataset from the UCI Machine Learning Repository.
# Data Extraction
  Loaded the data to Google colab, using Pandas library.
# Exploratory Data Analysis
  In Exploratory data analysis, analyzes data set, and summrizes hidden statistics.
  - column values
  - data types
  - null values
  - duplicated records
  - statistical summary (mean,mode, median, count, max, min)
  - correlation
  - univariate analysis
  - bivariate analysis
  - box plot
  - data distribution using histplot
# Data preprocessing
  in data preprocessing, i did missing null values, dupliates removal, encoding categorical values into numericla ones, outlier treatment using IQR method.
# Model implementation
  1. Seperated input features and output feature for model building
  2. splitted data into training set and testing set
  3. initialized the DecisioinTreeClassifier model
  4. fitted the model to training set
  5. making predictions on traning set and testig set
# Model Evaluation
  1. Evaluated the model on both training set and testing set using confusion matrix, classification report, accuracy score.
  2. In training set got 88% accuracy and testing set got 99% accuracy.

# suggetions for improvements
  1. perform cross validatin score on training set
  2. Do hyper tuning for parameters in decision tree classifier using GridSearchCV, i trained model using default hyper parameters
  3. apply ensemble method for best accuracy / performance.

  4. 
