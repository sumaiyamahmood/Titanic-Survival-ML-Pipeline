 # Titanic Survival Prediction: Automated ML Pipeline

## 🚀 Project Overview
This project implements a robust, production-ready Machine Learning pipeline to predict passenger survival. By using **Scikit-Learn Pipelines**, I ensured that data preprocessing and model training are bundled into a single, scalable object.

## 🛠️ Technical Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn (Pipelines, ColumnTransformer)
* **Model:** Decision Tree Classifier
* **Serialization:** Pickle

## 🧠 Key Features
* **Automated Preprocessing:** Handles missing values (Imputation) and categorical data (One-Hot Encoding) automatically.
* **Leakage Prevention:** Used Pipelines to ensure a clean split between training and testing data.
* **Model Persistence:** The final model is exported as a `.pkl` file, ready for deployment in a web app or API.

## 📊 Results
* **Accuracy:** 79%
* **Precision:** 0.65
