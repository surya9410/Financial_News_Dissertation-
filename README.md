# Financial_News_Dissertation-

# A Comparative Study of Machine Learning Models for Financial News Sentiment Analysis Using TF-IDF and BoW Techniques

## 1. Project Overview

This project presents a machine learning based approach for classifying the sentiment of financial news into three categories:

- Positive
- Negative
- Neutral

The dissertation investigates how different machine learning algorithms perform when financial news text is represented using Bag-of-Words (BoW) and Term Frequency-Inverse Document Frequency (TF-IDF).

The project also investigates the effect of class balancing using Synthetic Minority Over-sampling Technique (SMOTE) and hyperparameter optimisation using GridSearchCV.

The main objective is to systematically evaluate different machine learning models under consistent experimental conditions and determine which combination of text representation and classifier provides the strongest classification performance.

## 2. Dissertation Title

A Comparative Study of Machine Learning Models for Financial News Sentiment Analysis Using TF-IDF and BoW Techniques

## 3. Student Information

Student Name: Surya Teja Gowrineni

Student ID: 34039784

Programme: MSc Big Data Analytics

Supervisor: Dr. Jing Wang

Date of Submission: 08-09-2026

## 4. Project Objectives

The main objectives of the project are:

1. To preprocess financial news text and prepare it for machine learning classification.

2. To convert textual financial news into numerical representations using BoW and TF-IDF.

3. To investigate the performance of different machine learning classification algorithms.

4. To address class imbalance using SMOTE on the training data.

5. To evaluate Logistic Regression, XGBoost, LinearSVC, Random Forest and CatBoost.

6. To apply GridSearchCV for systematic hyperparameter optimisation.

7. To evaluate the models using Accuracy, Precision, Recall, F1-score and ROC-AUC.

8. To determine the most effective combination of feature representation and machine learning algorithm.

## 5. Dataset

The project uses a publicly available financial news sentiment dataset.

The original dataset contained 4,846 records. After duplicate removal, 4,840 records remained for processing and modelling.

The dataset contains financial news statements associated with three sentiment categories:

- Positive
- Negative
- Neutral

Duplicate records were removed to prevent repeated observations from having an unnecessary influence on model training and evaluation.

## 6. Methodology

The overall workflow followed the sequence below:

1. Dataset collection
2. Data inspection
3. Duplicate removal
4. Text cleaning
5. Lowercase conversion
6. URL and HTML removal
7. Punctuation and special-character removal
8. Numerical token removal
9. Stop-word removal
10. Porter stemming
11. Exploratory Data Analysis
12. Label encoding
13. Train-test splitting
14. SMOTE balancing on the training data
15. BoW feature extraction
16. TF-IDF feature extraction
17. Baseline machine learning modelling
18. Hyperparameter optimisation using GridSearchCV
19. Model evaluation
20. Comparative analysis

The dataset was divided into training and testing sets using an 80:20 ratio with stratification. A random state of 42 was used for reproducibility.

SMOTE was applied only to the training data. The independent test set was not modified using SMOTE.

## 7. Text Representation

### 7.1 Bag-of-Words

Bag-of-Words represents text using the frequency of words appearing within the documents.

It provides a simple numerical representation of financial news and was used as one of the main feature representations in the experiments.

### 7.2 TF-IDF

Term Frequency-Inverse Document Frequency represents the importance of words by considering their frequency within a document and their distribution across the dataset.

TF-IDF was used as the second major feature representation to investigate whether weighting terms differently affected sentiment classification performance.

## 8. Machine Learning Models

Five machine learning algorithms were implemented.

### Logistic Regression

Logistic Regression was used as a linear classification model and provides a baseline approach for financial text classification.

### XGBoost

XGBoost was used as a boosting-based machine learning algorithm capable of modelling relationships within the numerical text features.

### LinearSVC

LinearSVC was selected because it is suitable for high-dimensional and sparse textual feature representations.

### Random Forest

Random Forest was used as an ensemble learning approach based on multiple decision trees.

### CatBoost

CatBoost was included as another boosting-based ensemble method capable of modelling more complex relationships.

## 9. Class Balancing

The dataset contained an imbalanced distribution between sentiment classes.

SMOTE was therefore applied to the training data to increase representation of minority classes.

The test set remained independent and was not modified using SMOTE.

This approach ensured that model evaluation was performed using the original independent test data.

## 10. Hyperparameter Optimisation

GridSearchCV was used to investigate different hyperparameter configurations for the selected machine learning models.

The optimisation was performed using the training data rather than the final test set.

Parameters considered included model-specific settings such as:

- Regularisation parameters for Logistic Regression
- C parameter for LinearSVC
- Tree depth
- Learning rate
- Number of estimators or iterations
- Other model-specific configuration parameters

The purpose of optimisation was to experimentally determine suitable configurations rather than assuming that tuning would automatically improve performance.

## 11. Evaluation Metrics

The following metrics were used:

### Accuracy

Measures the percentage of correctly classified observations.

### Precision

Measures how many observations predicted as a particular class were actually members of that class.

### Recall

Measures how many observations belonging to a class were correctly identified.

### F1-score

Provides a combined measure of Precision and Recall.

F1-score was treated as an important metric because the project involves three sentiment classes and an imbalanced dataset.

### ROC-AUC

ROC-AUC was also considered as an additional performance measure for evaluating classification behaviour.

## 12. Experimental Results

### 12.1 Best Overall Result

The best overall configuration was the baseline XGBoost model using Bag-of-Words features.

The model achieved:

Accuracy: 76.34%

Precision: 75.81%

Recall: 76.34%

F1-score: 75.21%

This configuration achieved the highest overall F1-score among the experimental configurations.

### 12.2 Baseline BoW Results

The baseline BoW experiment produced the following results:

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 66.74% | Not reported separately | Not reported separately | 67.30% |
| XGBoost | 76.34% | 75.81% | 76.34% | 75.21% |
| LinearSVC | 66.12% | Not reported separately | Not reported separately | 66.70% |
| Random Forest | 65.70% | Not reported separately | Not reported separately | 65.95% |
| CatBoost | 68.90% | 70.16% | 68.90% | 69.21% |

XGBoost achieved the strongest performance using the BoW representation.

### 12.3 Baseline TF-IDF Results

CatBoost produced the strongest baseline TF-IDF performance.

CatBoost achieved:

Accuracy: 76.03%

F1-score: 75.12%

XGBoost also produced a competitive result using TF-IDF:

Accuracy: 75.52%

F1-score: 74.38%

### 12.4 Effect of Hyperparameter Optimisation

GridSearchCV was applied to the selected models using both BoW and TF-IDF representations.

The results showed that hyperparameter optimisation did not consistently improve classification performance.

For example:

BoW XGBoost F1-score:

Before tuning: 75.21%

After tuning: 74.76%

TF-IDF CatBoost F1-score:

Before tuning: 75.12%

After tuning: 74.07%

Therefore, the results demonstrate that hyperparameter optimisation should be evaluated experimentally rather than assuming that tuning will always increase model performance.

## 13. Main Findings

The main findings of the project are:

1. XGBoost using BoW achieved the strongest overall classification performance.

2. The best overall F1-score was 75.21%.

3. The best overall Accuracy was 76.34%.

4. CatBoost achieved the strongest baseline TF-IDF Accuracy of 76.03%.

5. The choice of feature representation affected model performance.

6. BoW worked particularly well with XGBoost in this dataset.

7. TF-IDF produced competitive results with CatBoost.

8. Hyperparameter optimisation did not consistently improve the F1-score.

9. Multiple evaluation metrics provided a more complete assessment than Accuracy alone.

10. SMOTE provided a method for addressing the original class imbalance in the training data.

## 14. Software and Technologies

The project was implemented using Python and Google Colab.

The main technologies and libraries used include:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- NLTK
- Scikit-learn
- Imbalanced-learn
- XGBoost
- CatBoost

The project used Scikit-learn for machine learning algorithms, feature extraction, GridSearchCV and evaluation metrics.

NLTK was used for text preprocessing, including stop-word removal and stemming.

Imbalanced-learn was used to implement SMOTE.

## 15. Reproducibility

The project uses a fixed random state of 42 where applicable.

The dataset was divided into training and testing data using an 80:20 ratio.

Stratification was used during the train-test split.

SMOTE was applied only to the training data.

The test data was kept independent from model optimisation.

The same evaluation metrics and experimental conditions were used when comparing the selected machine learning models.


|-- dissertation/
|   |-- Final_Dissertation.pdf
|
