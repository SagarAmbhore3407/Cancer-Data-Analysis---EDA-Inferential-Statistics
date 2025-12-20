# Comprehensive Cancer Data Analysis (EDA & Inferential Statistics)

## 📌 Project Overview
This project performs an end-to-end Exploratory Data Analysis (EDA) and inferential statistical analysis on a global cancer patient dataset spanning from 2015 to 2024. The objective is to uncover patterns, risk factors, and statistical relationships influencing cancer severity and patient survival outcomes.

The project also includes machine learning models to predict:
- Cancer Severity Score
- Survival Years

---

## 📊 Dataset Information
- **Source**: Kaggle – Global Cancer Patients Dataset
- **Time Period**: 2015–2024
- **Total Records**: 50,000
- **Total Features**: 15
- **Dataset Download Link**: - https://www.kaggle.com/datasets/zahidmughal2343/global-cancer-patients-2015-2024/data

### Key Features
- Demographics: Age, Gender, Country/Region, Year
- Risk Factors: Genetic Risk, Air Pollution, Alcohol Use, Smoking, Obesity Level
- Clinical Data: Cancer Type, Cancer Stage
- Targets:
  - `Target_Severity_Score`
  - `Survival_Years`
- Financial Feature: Treatment Cost (USD)

---

## 🛠️ Tools & Technologies Used
- **Programming Language**: Python
- **Libraries**:
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - SciPy
  - Scikit-learn

---

## 🔍 Analysis Performed

### 1️⃣ Data Preprocessing
- Handling categorical variables using Label Encoding
- Feature selection for modeling
- Removal of non-informative identifiers
- Data consistency and validation

### 2️⃣ Exploratory Data Analysis (EDA)
- Univariate analysis (distributions, counts)
- Bivariate analysis (risk factors vs targets)
- Correlation analysis
- Visualization of:
  - Cancer stages
  - Cancer types
  - Survival trends
  - Risk factor impact

### 3️⃣ Inferential Statistical Analysis
- Hypothesis testing using:
  - Pearson correlation
  - Statistical significance testing
- Analysis of relationships between:
  - Risk factors and severity
  - Cancer stage and survival years

### 4️⃣ Machine Learning Modeling
Two Random Forest Regression models were built:

#### 🔹 Model 1: Target Severity Score Prediction
- Algorithm: Random Forest Regressor
- Evaluation Metric: R² Score
- Feature Importance Analysis

#### 🔹 Model 2: Survival Years Prediction
- Algorithm: Random Forest Regressor
- Hyperparameter tuning using GridSearchCV
- Evaluation Metric: R² Score

---

## 📈 Key Insights
- Cancer stage is the strongest predictor of severity and survival.
- Higher genetic risk, smoking, and obesity significantly increase severity.
- Early-stage cancer patients show notably higher survival years.
- Treatment cost alone does not strongly predict survival outcomes.
- Random Forest models capture non-linear relationships effectively.

---

## ▶️ How to Run the Project
1. Clone the repository  
   `git clone 'https://github.com/SagarAmbhore3407/Cancer-Data-Analysis---EDA-Inferential-Statistics'`
   
   - **Note:** If dataset csv file is empty. You can refer given below dataset link:
      'https://www.kaggle.com/datasets/zahidmughal2343/global-cancer-patients-2015-2024/data'

3. Install dependencies  
   `pip install -r requirements.txt`

4. Open the notebook  
   `jupyter notebook Cancer_Data_Analysis.ipynb`

---

## 📎 Project File
- `Cancer_Data_Analysis.ipynb` – Complete EDA, inferential analysis, and modeling


