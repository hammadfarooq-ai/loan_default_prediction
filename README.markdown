# Loan Prediction Model

## Project Overview
This project implements a machine learning model to predict loan approval status based on applicant data. The model uses a Random Forest Classifier with preprocessing, feature engineering, and hyperparameter tuning to achieve robust performance.

## Dataset
The dataset is sourced from the "Loan Prediction Problem Dataset" on Kaggle. It contains applicant details such as income, credit history, and loan status (target variable).

## Requirements
To run this project, ensure you have the following Python libraries installed:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install dependencies using:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Project Structure
- **train.csv**: Training dataset containing features and target variable (Loan_Status).
- **loan_prediction.py**: Main script containing the code for data preprocessing, exploratory data analysis (EDA), model training, and evaluation.

## Code Workflow
1. **Import Libraries**: Load necessary libraries for data manipulation, visualization, and modeling.
2. **Load Data**: Read the training dataset from the specified Kaggle path.
3. **Preprocessing**:
   - Handle missing values using median for numeric columns and most frequent value for categorical columns.
   - Encode categorical variables using LabelEncoder.
4. **Exploratory Data Analysis (EDA)**:
   - Visualize the distribution of the target variable (Loan_Status).
   - Generate a correlation heatmap for feature relationships.
5. **Train/Test Split**: Split data into training (80%) and testing (20%) sets with stratification.
6. **Feature Scaling**: Standardize numeric features using StandardScaler.
7. **Model Training**: Train a Random Forest Classifier with balanced class weights.
8. **Evaluation**: Assess model performance using classification report, confusion matrix, and ROC-AUC score.
9. **Hyperparameter Tuning**: Perform grid search to optimize Random Forest parameters (n_estimators, max_depth).

## How to Run
1. Clone the repository or download the project files.
2. Ensure the dataset (`train.csv`) is placed in the `/kaggle/input/loan-prediction-problem-dataset` directory.
3. Run the script:
   ```bash
   python loan_prediction.py
   ```
4. Review the output, including model performance metrics and visualizations.

## Results
- The model outputs a classification report, confusion matrix, and ROC-AUC score for the test set.
- Hyperparameter tuning results include the best parameters and cross-validated ROC-AUC score.

## Future Improvements
- Experiment with additional models (e.g., XGBoost, Logistic Regression).
- Incorporate feature selection techniques to reduce dimensionality.
- Explore advanced imputation methods for missing values.

## License
This project is licensed under the MIT License.