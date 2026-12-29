📊 HR Analytics: Employee Attrition & Forward Performance Modelling

An end-to-end Machine Learning project focused on predicting employee attrition and forecasting future employee performance using HR data.

Developed as part of an advanced Machine Learning capstone project in the HCLTech People Analytics scenario.

## 📌 Project Overview

Employee attrition is a major challenge for organizations. Identifying employees who are likely to leave and understanding their future performance can help organizations make better workforce and retention decisions.

This project develops two Machine Learning models using the same HR dataset:

1. **Employee Attrition Prediction:** A classification model that predicts whether an employee is likely to leave the organization.
2. **Future Performance Prediction:** A regression model that forecasts an employee's performance score for the next year.

By combining both predictions, the project aims to identify employees who are simultaneously at high risk of leaving and have high performance potential.

## 🎯 Project Objectives

- Perform comprehensive HR dataset analysis and data-quality auditing.
- Clean and preprocess missing, inconsistent and duplicated data.
- Perform Exploratory Data Analysis (EDA).
- Apply feature engineering and categorical encoding.
- Build and evaluate multiple classification and regression models.
- Address class imbalance in employee attrition prediction.
- Perform hyperparameter tuning using GridSearchCV.
- Identify important factors influencing employee attrition.
- Generate actionable insights for HR decision-making.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development and experimentation |
| Joblib | Model persistence |

## 📂 Project Structure

```text
hcl-tech-project/
│
├── hr_ML_Project_SOLUTIONS.ipynb
│
├── hr_attrition_performance.csv
├── hr_cleaned.csv
├── high_potential_flight_risks.csv
├── cleaning_log.csv
│
└── README.md
```

## 📊 Dataset Description

The project uses an HR dataset containing approximately 5,500 employee records and 27 columns.

The dataset includes information about:

- Employee demographics
- Department and job roles
- Monthly income and compensation
- Job and environmental satisfaction
- Employee engagement
- Work experience and tenure
- Overtime and business travel
- Employee attrition
- Future performance scores

**Target Variables:**

| Variable | Type | Description |
|---|---|---|
| `attrition` | Classification | Predicts whether an employee leaves (Yes/No) |
| `performance_score_next_year` | Regression | Predicts the employee's next-year performance score (0–100) |

## ⚙️ Project Workflow

The project follows an eight-phase Machine Learning workflow.

### 1. Data Understanding & Quality Audit
- Dataset inspection and statistical analysis.
- Identification of missing values and duplicates.
- Detection of inconsistent categories and invalid values.
- Identification of formatting issues in numerical and date columns.

### 2. Data Cleaning & Preprocessing
- Handling missing values.
- Removing duplicate records.
- Correcting currency-formatted numerical values.
- Standardizing categorical variables.
- Processing mixed-format dates.
- Handling invalid and extreme values.

### 3. Exploratory Data Analysis (EDA)
- Univariate and multivariate analysis.
- Correlation analysis.
- Attrition distribution analysis.
- Employee satisfaction and compensation analysis.
- Visualization of important HR patterns.

### 4. Feature Engineering
Additional features were created to capture relationships not directly represented by the original dataset.

Examples include:
- `role_stagnation`
- `satisfaction_index`
- `overtime_x_mgr_changes`

Categorical variables were encoded, and numerical features were prepared for model training.

### 5. Classification Models

The following algorithms were implemented to predict employee attrition:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbours (KNN)
- Gaussian Naive Bayes

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### 6. Regression Models

The following algorithms were implemented to forecast future employee performance:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- K-Nearest Neighbours Regressor

**Evaluation Metrics:**
- R² Score
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

### 7. Hyperparameter Tuning & Model Optimization
- GridSearchCV for hyperparameter optimization.
- Cross-validation for model evaluation.
- Class-weight balancing for handling imbalanced data.
- Decision-threshold analysis.
- Feature importance and permutation importance analysis.

### 8. Business Insights & Recommendations
The final models are used to understand employee attrition risks and future performance potential.

The analysis also identifies important factors that HR teams can investigate to improve employee retention.

## 📈 Model Performance & Results

### Classification Results

The default Logistic Regression model achieved:

| Metric | Score |
|---|---:|
| Accuracy | 88.4% |
| Precision | 73.1% |
| Recall | 59.8% |
| F1-Score | 65.8% |
| ROC-AUC | 89.9% |

After applying class balancing:

| Metric | Score |
|---|---:|
| Accuracy | 83.6% |
| Precision | 54.0% |
| Recall | 82.4% |
| F1-Score | 65.2% |
| ROC-AUC | 89.7% |

**Selected Model: Balanced Logistic Regression**

Class balancing significantly improved recall, allowing the model to identify more employees at risk of leaving.

### Regression Results

The Linear Regression model achieved approximately:

| Metric | Score |
|---|---:|
| R² Score | 0.394 |
| RMSE | 8.075 |
| MAE | 6.411 |

**Selected Model: Linear Regression**

The model achieved an RMSE below the project's target of 10.5, although its R² score did not reach the target of 0.68.

## 🔍 Key Insights

- Employee monthly income emerged as a major predictor of attrition.
- Overtime and role stagnation were also important factors.
- Years spent in the current role provided additional information about attrition risk.
- Class balancing improved attrition recall from approximately 59.8% to 82.4%.
- Employee satisfaction and training-related variables contributed to future performance prediction.
- The regression model achieved a reasonable prediction error but did not meet the desired R² target.

### Important Data Quality Observation

The analysis identified 193 records with monthly income exactly equal to 12,000. These records showed an unusually high attrition rate compared with other employees.

This pattern requires further investigation because it may indicate a data-quality issue or potential target leakage.

## 🚀 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/r-ishabhdev/hcl-tech-project.git
```

### Step 2: Navigate to the Project Directory

```bash
cd hcl-tech-project
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open:

`hr_ML_Project_SOLUTIONS.ipynb`

Execute the notebook cells sequentially to perform data preprocessing, visualization, model training, evaluation and analysis.

Ensure that the original dataset is available in the expected project directory before running the notebook.

## 🎓 Learning Outcomes

Through this project, the following concepts were explored:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Feature engineering.
- Classification and regression.
- Model evaluation and comparison.
- Handling imbalanced datasets.
- Cross-validation and hyperparameter tuning.
- Feature importance and model interpretation.
- Translating Machine Learning results into business insights.

## ⚠️ Limitations & Future Improvements

- Improve regression performance to achieve a higher R² score.
- Investigate suspicious income records and possible data leakage.
- Perform additional fairness and bias evaluations.
- Validate model performance on newer employee data.
- Explore advanced ensemble and boosting algorithms.
- Develop an interactive dashboard for HR professionals.

The models are intended to support HR analysis and should not independently determine employment-related decisions.

## 👨‍💻 Author

**Rishabh**

B.Tech Computer Science & Engineering

GitHub: [@r-ishabhdev](https://github.com/r-ishabhdev)

**Project Repository:** [HCL Tech Project](https://github.com/r-ishabhdev/hcl-tech-project)

---
