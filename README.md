# Cancer Survival Prediction using Gene Expression Data

## Project Overview
This project (May–June 2025) focuses on predicting cancer patient survival using gene expression data. By applying exploratory data analysis (EDA), dimensionality reduction, and machine learning techniques, the project develops a robust model to predict survival outcomes, aiding in personalized cancer prognosis and treatment planning.

## Objectives
- Perform exploratory data analysis to understand gene expression data characteristics.  
- Reduce high-dimensional gene expression data to relevant features while addressing class imbalance.  
- Train and evaluate machine learning models to achieve high predictive performance for survival outcomes.  

## Dataset
The dataset consists of gene expression data, likely sourced from repositories such as **TCGA** or the **UCI Machine Learning Repository**, with:

- **Gene Expression Matrix**: 24,711 genes (features) representing expression levels.  
- **Target Variable**: Binary survival outcome (e.g., Alive/Dead) or survival time.  
- **Characteristics**: High feature variance, skewness in gene expression values, and class imbalance in survival outcomes.  

> **Note:** Update this section with the specific dataset source (e.g., file name or URL) used in the project.

## Methodology

### Exploratory Data Analysis (EDA)
- Identified skewness in gene expression distributions, indicating non-normal data.  
- Detected class imbalance in survival outcomes, necessitating balancing techniques.  
- Observed high feature variance, confirming the need for dimensionality reduction.  

### Data Preprocessing
- **Log1p Transformation**: Reduced skewness in gene expression data.  
- **Z-score Scaling**: Standardized features to ensure consistent scale across genes.  
- **SMOTE**: Balanced the dataset to address class imbalance in survival outcomes.  
- **PCA**: Reduced 24,711 genes to 220 principal components, retaining significant variance for model training.  

### Model Training and Evaluation
Trained the following models on SMOTE-balanced data:
- Logistic Regression (LR)  
- Random Forest  
- XGBoost  

**Metrics Achieved**:  
- **F1 Score**: 0.94 (excellent balance between precision and recall)  
- **AUC**: 0.97 (strong discriminative ability)  

**Model Optimization**:  
- Hyperparameter tuning (grid search / random search) applied to optimize model performance.  
- PCA ensured efficient handling of high-dimensional data while preserving predictive power.  


## Results
- **EDA Insights**: Confirmed skewness, class imbalance, and high variance, guiding preprocessing steps.  
- **Feature Reduction**: PCA reduced 24,711 genes to 220 components, improving computational efficiency and model performance.  
- **Model Performance**: Best model (likely XGBoost or Random Forest) achieved **F1 = 0.94** and **AUC = 0.97**.  
- **Impact**: The model can help identify genetic biomarkers and predict cancer survival, aiding clinical decision-making.  

## Requirements
Install the following dependencies:
```bash
pip install pandas numpy scikit-learn xgboost imbalanced-learn scipy matplotlib seaborn

