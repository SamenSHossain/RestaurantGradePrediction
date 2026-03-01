# NYC Restaurant Inspection Grade Prediction

**By:** Mudit Marwaha, Kristian Prifti, Samen Hossain

---

## Problem Statement

New York City conducts hundreds of thousands of restaurant inspections annually, assigning grades (A, B, or C) that significantly influence consumer behavior, restaurant revenue, and public health.  

However:  
- Inspection failures are often preventable.  
- Grade distributions vary across boroughs and cuisine types.  

**Goal:** Predict restaurant inspection grades using historical data and engineered features, while uncovering key factors influencing outcomes.  

---

## Objectives

1. **Predict Inspection Grades**  
   Build predictive models to anticipate A, B, or C grades based on historical inspection data.  

2. **Provide Actionable Insights to Restaurant Owners**  
   Highlight critical factors that may lead to lower grades, allowing proactive corrective measures.  

3. **Enhance Public Health Awareness**  
   Enable diners to make safer, data-informed choices using historical performance trends.  

4. **Reveal Patterns Across Locations and Cuisines**  
   Identify correlations between boroughs, cuisine types, violations, and inspection outcomes.  

---

## Data Cleaning & Exploratory Data Analysis (EDA)

### Data Cleaning Steps
- Filtered to core variables: `grade`, `location`, `cuisine`, and `violations`.  
- Removed duplicates and invalid entries.  
- Standardized text formats and fixed encoding issues.  
- Cleaned ZIP codes and dates.  
- Grouped cuisine types into broader categories for consistency.  

### Key EDA Insights
- Grades are highly imbalanced; ‘A’ grades dominate.  
- The Bronx exhibits relatively lower grades compared to other boroughs.  
- Critical violations strongly correlate with B/C grades.  
- Certain cuisine types show meaningful grade differences.  

---

## Modeling Methodology

### Logistic Regression Benchmarks
- **Baseline Multinomial Logistic Regression:** F1 score = 0.73  
- **PCA:** Reduced feature collinearity.  
- **Class-weighted & Oversampled Logistic Regression:** Improved recall for B/C grades (F1 = 0.61), providing an interpretable benchmark.  

### Advanced Models & Hyperparameter Tuning
- Techniques: Randomized hyperparameter search & Bayesian optimization.  
- Performance Gains:  
  - Macro-F1 improved from 0.80 → 0.86 (+6%)  
  - Relative to baseline Linear Regression: +25% macro-F1  
- Models: Random Forest & XGBoost showed consistent improvements, emphasizing the importance of systematic tuning for imbalanced datasets.  

---

## Key Findings

### Feature Importance
Permutation importance analysis revealed actionable insights:  
1. **ZIPCODE** – Local area strongly affects grades.  
2. **INSPECTION MONTH** – Seasonal trends impact results.  
3. **CUISINE CODE** – Cuisine type influences grade likelihood.  
4. **INSPECTION DAY OF WEEK** – Day of inspection correlates with grade outcomes.  

### Hypothesis Testing
- Evaluated features against `GRADE` with a conservative significance level of 0.01.  
- **Significant features include:**  
  - Cuisine Description  
  - Violation Code  
  - Critical Flag  
  - Inspection Type  
  - Borough (`Boro`)  
  - ZIP code  

---

## Conclusion

- Systematic feature engineering and hyperparameter tuning significantly improve grade prediction accuracy.  
- Insights from feature importance and hypothesis testing can guide restaurant owners toward preventive measures.  
- Data-driven predictions empower diners and public health stakeholders to make safer choices.  

---

## Future Work

- Integrate real-time inspection scheduling data for dynamic prediction.  
- Explore deep learning models for improved pattern recognition in large, unstructured datasets.  
- Develop a dashboard for restaurant owners to monitor risk factors and actionable recommendations.  
