# 🌊 AI-Powered Urban Flood Risk Prediction Using Machine Learning

## 📌 Project Overview

Urban flooding has become a major challenge due to rapid urbanization, climate change, and inadequate drainage systems. This project develops a machine learning-based framework to predict urban flood risk using geographical, environmental, drainage, and rainfall-related features.

The objective is to classify urban locations into **Low Risk** and **High Risk** categories, enabling data-driven decision-making for urban planning, flood mitigation, and disaster management.

---

## 🎯 Project Objectives

- Predict urban flood risk using machine learning techniques.
- Classify locations into Low Risk and High Risk.
- Compare multiple machine learning models.
- Perform hyperparameter tuning to improve model performance.
- Identify the most important factors influencing flood risk.

---

## 📊 Dataset Information

- Total Records: **2,963**
- Input Features: **14**
- Target Variable:
  - Low Risk (0)
  - High Risk (1)

### Key Features

- Elevation
- Historical Rainfall Intensity
- Drainage Density
- Storm Drain Proximity
- Land Use
- Soil Group
- Latitude
- Longitude

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

## 🔄 Project Workflow

1. Data Loading
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Feature Encoding
6. Train-Test Split
7. Feature Scaling
8. Model Development
9. Hyperparameter Tuning
10. Feature Importance Analysis
11. Final Model Selection

---

## 🤖 Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Tuned Random Forest ✅ (Final Model)
- Tuned XGBoost

---

## 📈 Model Performance

### Final Selected Model: Tuned Random Forest

| Metric | Score |
|---------|-------|
| Accuracy | **99.49%** |
| Precision | **98.98%** |
| Recall | **99.49%** |
| F1-Score | **99.23%** |
| ROC-AUC | **99.84%** |

---

## 🔍 Key Findings

Feature importance analysis identified the following as the most influential factors for urban flood risk prediction:

- Elevation
- Historical Rainfall Intensity
- Drainage Density
- Longitude
- Latitude
- Storm Drain Proximity

These findings indicate that topography, rainfall intensity, and drainage infrastructure play a significant role in urban flood risk assessment.

---

## 📂 Repository Contents

- AI_Powered_Urban_Flood_Risk_Prediction.ipynb
- Urban_Flood_Dataset.csv
- Project_Presentation.pptx
- Project_Presentation.pdf

---

## 🚀 Future Scope

- Integrate real-time weather and rainfall data.
- Validate the model using data from more cities and regions.
- Incorporate satellite imagery and IoT sensor data.
- Develop a web or mobile application for real-time flood risk monitoring.

---

## 👩‍💻 Author

**Shilpita Kuila**

---

## ⭐ Acknowledgement

This project was developed as part of a Machine Learning project to demonstrate the application of classification algorithms in urban flood risk prediction using real-world geographical and environmental data.
