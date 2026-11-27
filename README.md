# Credit Risk Model Validation

## 1. Project Summary
This project focuses on predicting loan defaults using machine learning and evaluating model performance. Three classification models are compared before and after applying Random Oversampling to handle class imbalance.

## 2. Business Problem
Financial institutions face the risk of borrowers failing to repay loans. Predicting potential loan defaults can help lenders assess credit risk and make better lending decisions.

## 3. Project Objectives
- Understand and analyze credit risk data.
- Clean and prepare the dataset.
- Build and evaluate multiple classification models.
- Handle class imbalance using Random Oversampling.
- Compare model performance and identify limitations.

## 4. Dataset
- Dataset: Credit Risk Dataset
- Source: [Kaggle – Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
- Target variable: `loan_status`
- 0 = Non-default
- 1 = Default

## 5. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## 6. Methodology

### Data Cleaning
- Checked missing values.
- Handled missing numerical values using median imputation.
- Checked data types and dataset structure.

### Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical features.
- Examined loan status distribution.
- Explored patterns related to loan defaults.

### Data Preprocessing
- Applied Label Encoding to categorical features.
- Separated features and target variable.
- Split the dataset into training and testing sets.
- Applied MinMaxScaler for Logistic Regression.

### Model Development
Three classification algorithms were implemented:
- Logistic Regression
- Decision Tree (Entropy)
- Random Forest

### Model Evaluation
Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

### Handling Class Imbalance
Applied Random Oversampling to the training data to balance the target classes. Evaluated all three models again using the original test data.

## 7. Model Performance

### Before Random Oversampling

| Model | Accuracy | Default Recall |
|---|---:|---:|
| Logistic Regression | 84% | 46% |
| Decision Tree | 89% | 76% |
| Random Forest | 93% | 71% |

### After Random Oversampling

| Model | Accuracy | Default Recall |
|---|---:|---:|
| Logistic Regression | 77% | 78% |
| Decision Tree | 89% | 76% |
| Random Forest | 93% | 73% |

## 8. Key Findings
- Random Forest achieved the highest accuracy of approximately 93%.
- Logistic Regression showed a significant improvement in default recall after oversampling.
- Decision Tree maintained similar performance before and after oversampling.
- Random Forest provided a strong balance between accuracy and default detection in this experiment.

## 9. Model Validation Considerations
- Accuracy alone is not sufficient for evaluating credit risk models.
- False negatives are important because they represent actual defaults predicted as non-defaults.
- Oversampling improved Logistic Regression's default recall but reduced its overall accuracy.
- Further validation is required before considering any model for real-world lending decisions.

## 10. Limitations
- The project uses a single train-test split.
- Label Encoding can introduce artificial ordering between categories.
- Missing-value imputation and encoding were performed before splitting, which may introduce data leakage.
- No independent external validation dataset was used.
- The models have not been tested in a real lending environment.

## 11. Recommendations
- Use cross-validation for more reliable performance evaluation.
- Apply preprocessing using training data only.
- Evaluate different classification thresholds.
- Monitor model performance and fairness before real-world deployment.

## 12. Conclusion
This project demonstrates a credit risk classification workflow using three machine learning algorithms. Random Forest achieved the highest accuracy, while Random Oversampling improved the default detection ability of Logistic Regression. The comparison highlights the importance of evaluating multiple performance metrics rather than relying only on accuracy.

**Note:** This is an educational model validation project and is not intended for actual loan approval decisions.
