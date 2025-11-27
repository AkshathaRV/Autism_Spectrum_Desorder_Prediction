# Autism Prediction — README

## Project Overview
This project focuses on predicting Autism Spectrum Disorder (ASD) using machine learning techniques. The workflow includes Exploratory Data Analysis (EDA), data preprocessing, feature engineering, building classification models, and evaluating their performance. The complete implementation is provided in the notebook `Autism_Prediction.ipynb`.

## Objectives
- Understand the dataset structure and characteristics
- Perform exploratory data analysis
- Clean and preprocess the dataset
- Train and evaluate ML classification models
- Identify the best-performing model for ASD prediction

## Dataset Description
The dataset typically includes:

### Personal Information
- Age
- Gender
- Ethnicity
- Education level

### Screening and Behavioral Features
- Autism screening questions (yes/no)
- Social behavior indicators
- Communication-related indicators

### Medical and Family Information
- Jaundice history (yes/no)
- Family ASD history (yes/no)

### Target Variable
- ASD Screening Result (Yes/No)

## Technologies Used
- Python 3
- Jupyter Notebook
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn

## Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Converting yes/no fields to binary
- Scaling numerical features (if needed)
- Splitting data into training and test sets

## Exploratory Data Analysis (EDA)
Includes:
- Distribution plots for ASD vs non-ASD individuals
- Gender and age trends
- Correlation heatmap
- Behavioral pattern analysis
- Countplots and boxplots

## Modeling
Classification models used:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gradient Boosting (optional)

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC

## Project Structure
```
Autism-Prediction/
│── Autism_Prediction.ipynb
│── README.md
└── data/
```

## How to Run

### Install dependencies:
```
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the notebook:
```
jupyter notebook Autism_Prediction.ipynb
```

## Outputs
- Preprocessed dataset
- EDA visualizations
- Model performance metrics
- Best ML model for prediction

## Future Enhancements
- Hyperparameter tuning with GridSearchCV
- Training advanced models (XGBoost, LightGBM)
- SHAP-based model interpretation
- Deployment using Flask, FastAPI, or Streamlit
- Building an interactive ASD screening application

## Author
Akshatha R V
M.Sc. Data Science, Chanakya University
