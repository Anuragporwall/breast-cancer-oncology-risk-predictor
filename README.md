# Breast Cancer Prediction System (Oncology Risk Predictor)

## Project Overview

This project is a Machine Learning based system that predicts the risk of breast cancer using genomic mutation data from the METABRIC dataset.

The model analyzes RNA mutation features and predicts whether a patient is at risk using a trained machine learning model.

This project demonstrates the complete Machine Learning workflow:
- Data preprocessing
- Feature selection
- Model training
- Model evaluation
- Web deployment

---

## Live Web Application

The project is deployed and accessible here:

https://breast-cancer-prediction-system-zc36.onrender.com

The web app allows users to input patient-related features and receive a prediction from the trained model.

Deployment platform: Render

---

## Dataset

The project uses the METABRIC (Molecular Taxonomy of Breast Cancer International Consortium) dataset.

Files used in this project:

METABRIC_RNA_Mutation.csv  
modified_dataset.csv

These datasets contain genomic mutation data used for training and testing the machine learning model.

---

## Machine Learning Model

Algorithm Used:
Random Forest Classifier

Model Accuracy:
88%

Why Random Forest?

Random Forest is a powerful ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## Project Structure

breast-cancer-oncology-risk-predictor/

data/
    METABRIC_RNA_Mutation.csv
    modified_dataset.csv

notebooks/
    BreastCancerPrediction.ipynb

requirements.txt
README.md

---

## Technologies Used

Python  
Pandas  
NumPy  
Scikit-learn  
Matplotlib  
Seaborn  
Flask  
Jupyter Notebook  

---

## Machine Learning Pipeline

1 Data Collection  
2 Data Cleaning and Preprocessing  
3 Feature Engineering  
4 Model Training (Random Forest)  
5 Model Evaluation  
6 Prediction System Development  
7 Web Deployment  

---

## Notebook

The full ML pipeline is available in the Jupyter Notebook:

BreastCancerPrediction.ipynb

The notebook includes:
- Data exploration
- Feature processing
- Model training
- Model evaluation
- Prediction generation

---

## Future Improvements

Improve model accuracy with advanced models  
Add deep learning models  
Create a better visualization dashboard  
Add more clinical features  

---

## Author

Anurag Porwal
AI / Machine Learning Developer