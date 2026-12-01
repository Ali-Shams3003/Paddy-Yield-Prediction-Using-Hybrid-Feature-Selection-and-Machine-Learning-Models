# Paddy-Yield-Prediction-Using-Hybrid-Feature-Selection-and-Machine-Learning-Models

# Paddy Yield Prediction Using Hybrid Feature Selection and Machine Learning Models

## Overview

This project presents a machine learning-based approach for classifying paddy cultivation records into **High Yield** and **Normal Yield** categories using agricultural, environmental, soil, crop-management, and weather-related features.

The study applies a hybrid feature selection strategy combining five different techniques to identify relevant features and evaluates seven machine learning models to determine their effectiveness in predicting paddy yield categories.

The primary objective is to explore how machine learning and feature selection techniques can support more informed agricultural decision-making.

## Dataset

The dataset was collected from the **UCI Machine Learning Repository**.

- Original records: Approximately 2,790
- Total features: 45
- Duplicate records identified: 451
- Records after duplicate removal: 2,339

The dataset contains agricultural inputs, soil characteristics, crop-management information, and environmental variables.

## Methodology

The project follows several stages:

### 1. Data Preprocessing
- Removed duplicate records.
- Handled missing values using imputation.
- Standardized numerical features.
- Encoded categorical variables using one-hot encoding.
- Applied an 80:20 train-test split.
- Used SMOTE to address class imbalance.
- Calculated yield per hectare.

### 2. Target Variable Creation

A new feature, **Yield per Hectare**, was created by dividing total paddy yield by cultivated land area.

The prediction problem was formulated as a binary classification task using the 75th percentile of yield per hectare:

- **High Yield:** Records at or above the 75th percentile.
- **Normal Yield:** Records below the 75th percentile.

### 3. Hybrid Feature Selection

Five feature selection techniques were combined:

- ANOVA F-test
- Mutual Information
- Recursive Feature Elimination (RFE)
- Gradient Boosting Feature Importance
- Random Forest Feature Importance

### 4. Machine Learning Models

Seven machine learning algorithms were implemented and evaluated:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. K-Nearest Neighbors (KNN)
4. Gaussian Naive Bayes
5. Random Forest
6. CatBoost
7. XGBoost

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- SMOTE (Imbalanced-learn)
- CatBoost
- XGBoost

## Results and Evaluation

The models were evaluated using Accuracy, Precision, Recall, F1-score, ROC-AUC, and PR-AUC.

### Model Performance

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| SVM | 69.69% | 45.85% | 95.87% | 62.03% | 77.56% |
| Gaussian Naive Bayes | 68.16% | 44.74% | 98.35% | 61.50% | 81.46% |
| Logistic Regression | 72.01% | 47.45% | 76.86% | 58.68% | 79.89% |
| CatBoost | 66.45% | 40.32% | 61.98% | 48.86% | 76.32% |
| XGBoost | 66.24% | 39.66% | 58.68% | 47.33% | 76.36% |
| Random Forest | 66.03% | 37.66% | 47.93% | 42.18% | 75.32% |
| KNN | 69.44% | 40.18% | 37.19% | 38.63% | 74.76% |

### Key Findings

- Logistic Regression achieved the highest accuracy of **72.01%**.
- SVM achieved the highest baseline F1-score of **62.03%**.
- Gaussian Naive Bayes achieved the highest ROC-AUC of **81.46%** and the highest high-yield recall.
- After threshold optimization, CatBoost achieved an F1-score of **63.16%**.

The results demonstrate that no single model performs best across all evaluation metrics.

## Limitations

The study has several limitations:

- Extremely high correlations exist between some features.
- A single train-test split was used.
- The system classifies yield categories rather than predicting exact paddy yield values.

## Future Improvements

Potential directions for further development include:

- Applying cross-validation for more reliable model evaluation.
- Investigating highly correlated features.
- Exploring additional feature selection techniques.
- Experimenting with ensemble learning approaches.
- Improving model generalization and high-yield classification performance.
- Developing a system capable of predicting exact paddy yield.

## Project Authors

**Shaikh Mohammad Ali Shams**  
BRAC University

**Minhaz Uddin**  
BRAC University

## Acknowledgment

We acknowledge BRAC University, the UCI Machine Learning Repository, and the researchers whose work contributed to the development of this study.

## License

This project is intended for academic and research purposes.
