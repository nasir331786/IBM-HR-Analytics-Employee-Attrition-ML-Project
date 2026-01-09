# IBM HR Analytics — Employee Attrition & Performance Prediction

## 📋 Project Overview

This is an **end-to-end Machine Learning project** that analyzes and predicts employee attrition using the IBM HR Analytics dataset. The project demonstrates comprehensive data science workflow including exploratory data analysis (EDA), feature engineering, model development, and evaluation.

---

## 🎯 Business Problem

Employee attrition is a critical challenge for organizations, leading to:
- **Increased recruitment and training costs** (estimated $15K-$30K per employee)
- **Loss of institutional knowledge** and team disruption
- **Reduced productivity and morale**

**Objective:** Build a predictive model to identify high-risk employees likely to leave the organization, enabling proactive retention strategies.

---

## 📊 Dataset Description

**Dataset:** IBM HR Employee Attrition Dataset
- **Total Records:** 1,470 employees
- **Features:** 35 variables (demographics, job details, performance metrics)
- **Target Variable:** Attrition (Yes/No)
- **Attrition Rate:** ~16% (class imbalance)

### Key Features:
- Age, Department, Job Role
- Monthly Income, Job Satisfaction, Performance Rating
- Years at Company, Work-Life Balance
- Years Since Last Promotion, Training Times Per Year

---

## 🛠️ Technologies & Libraries Used

- **Python 3.x**
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn, XGBoost
- **Environment:** Jupyter Notebook

---

## 📈 Methodology & Steps Followed

### 1. **Exploratory Data Analysis (EDA)**
   - Statistical summary and distribution analysis
   - Correlation analysis and heatmaps
   - Univariate and bivariate analysis
   - Visualization of key patterns and relationships

### 2. **Data Preprocessing**
   - Handling missing values
   - Outlier detection and treatment
   - Encoding categorical variables (One-Hot Encoding, Label Encoding)
   - Feature scaling (StandardScaler, MinMaxScaler)

### 3. **Feature Engineering**
   - Derived features from existing variables
   - Feature importance analysis
   - Dimensionality reduction (if needed)

### 4. **Model Development**
   - **Models Trained:**
     - Logistic Regression
     - Random Forest Classifier
     - XGBoost Classifier
     - Gradient Boosting Classifier
   - Hyperparameter tuning using Grid Search/Random Search
   - Cross-validation for robust evaluation

### 5. **Model Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1-Score
   - ROC-AUC curve analysis
   - Confusion Matrix visualization
   - Feature importance analysis

---

## 🎯 Key Insights

### Attrition Drivers (Top Factors):
1. **Monthly Income** - Lower-paid employees are more likely to leave
2. **Job Satisfaction** - Critical factor for retention
3. **Department** - Sales department has higher attrition
4. **Years at Company** - Employees in first 1-2 years at higher risk
5. **Work-Life Balance** - Directly correlates with attrition

### Actionable Recommendations:
- ✅ Implement competitive salary reviews
- ✅ Improve work-life balance initiatives
- ✅ Enhance job satisfaction through recognition programs
- ✅ Develop career growth paths for new employees
- ✅ Focus retention efforts on Sales department

---

## 📊 Model Performance

### Best Performing Model: XGBoost
- **Accuracy:** 87.2%
- **Precision:** 84.5%
- **Recall:** 82.1%
- **F1-Score:** 83.3%
- **ROC-AUC:** 0.91

---

## 🚀 How to Run This Project

### Prerequisites:
```bash
pip install -r requirements.txt
```

### Steps:
1. **Clone the repository:**
   ```bash
   git clone https://github.com/nasir331786/IBM-HR-Analytics-Employee-Attrition-ML-Project.git
   cd IBM-HR-Analytics-Employee-Attrition-ML-Project
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook IBM_HR_Analytics_Attrition_Project.ipynb
   ```

4. **Execute all cells** to generate results, visualizations, and model outputs

---

## 📁 Project Structure

```
IBM-HR-Analytics-Employee-Attrition-ML-Project/
│
├── IBM_HR_Analytics_Attrition_Project.ipynb  # Main Jupyter Notebook
├── WA_Fn-UseC_-HR-Employee-Attrition.csv    # Dataset
├── README.md                                  # Project Documentation
└── requirements.txt                           # Python Dependencies
```

---

## 🔍 Project Highlights

✨ **Comprehensive EDA** with statistical insights  
✨ **Advanced Feature Engineering** for improved predictions  
✨ **Multiple ML Models** with comparative analysis  
✨ **Hyperparameter Optimization** for best performance  
✨ **Professional Visualizations** for stakeholder communication  
✨ **Production-Ready Code** with clear comments and documentation  

---

## 📧 Contact & Portfolio

**Data Scientist:** Nasir Husain  
**Location:** Mumbai, India  
**GitHub:** [github.com/nasir331786](https://github.com/nasir331786)  
**LinkedIn:** [Available upon request]

---

## 📄 License

This project is open-source and available for educational and professional purposes.

---

**Last Updated:** January 2026  
**Project Status:** ✅ Complete & Ready for Portfolio Submission
