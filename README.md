# Loan_Predictor
Using SVM and RandomForest Classifiers
This repository contains two versions of the loan approval dataset and outlines preprocessing steps, usage, and file descriptions.

## Files

**1. Loan_Dataset.csv**  
- Raw data exported from the lending platform.  
- 614 rows × 13 columns.  
- Contains missing values in `Gender`, `Dependents`, `LoanAmount`, `Loan_Amount_Term`, `Credit_History`, and `Self_Employed`.  
- Categorical fields as text (e.g., “Male”, “Yes”, “Graduate”).  
- Use for exploratory analysis, feature engineering, and visualizations.

**2. Cleaned_Data.csv**  
- Fully preprocessed data ready for modeling.  
- 614 rows × 17 columns.  
- Numeric encoding:  
  - `Gender`, `Married`, `Education`, `Self_Employed`, `Credit_History`, `Loan_Status` → binary.  
  - `Dependents` → four one-hot columns: `0`, `1`, `2`, `3+`.  
  - `Property_Area` → three one-hot columns: `Rural`, `Semiurban`, `Urban`.  
- Imputation:  
  - Missing numerical values (LoanAmount, Loan_Amount_Term) replaced with medians.  
  - Missing categorical values filled with the mode.  
- Standardization:  
  - `ApplicantIncome`, `CoapplicantIncome`, and `LoanAmount` scaled to zero mean and unit variance.

## Data Cleaning Pipeline

1. **Load raw data** from `Loan_Dataset.csv`.  
2. **Handle missing values**:  
   - Numerical: median imputation.  
   - Categorical: mode imputation.  
3. **Encode categorical features**:  
   - Label encode binaries; one-hot encode multi-class.  
4. **Scale numerical variables** using StandardScaler.  
5. **Save cleaned output** as `Cleaned_Data.csv`.

## Usage

- **Exploration & Visualization**: import `Loan_Dataset.csv` into notebooks for plots, correlation analysis, and reporting.  
- **Modeling**: load `Cleaned_Data.csv` directly into machine-learning workflows (e.g., scikit-learn) for train/test splits and classifier training.  
- **Reproducibility**: rerun the cleaning script in `data_preprocessing.py` to regenerate `Cleaned_Data.csv` after any updates.

