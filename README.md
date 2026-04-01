# 🦠 Antibiotic Resistance Prediction using Machine Learning

## 📌 Problem Statement
Antibiotic resistance is a major global health challenge. Predicting whether a bacteria is resistant or susceptible to an antibiotic can help doctors choose effective treatments.

## 💡 Solution
We developed a machine learning model to predict resistance for Ciprofloxacin (CIP) using patient and bacterial data.

## ⚙️ Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 📊 Dataset
Antibiotic Resistance Dataset obtained from Kaggle.

## 🔄 Workflow
1. Data cleaning and preprocessing  
2. Removing unnecessary columns (ID, Name, Email, etc.)  
3. Encoding categorical variables using LabelEncoder  
4. Selecting CIP as target variable  
5. Splitting data into training and testing sets  
6. Training model using Random Forest Classifier  
7. Evaluating model using accuracy score  
8. Analyzing feature importance  

## 📈 Results
- Model Accuracy: 86%  
- Successfully predicts antibiotic resistance (Resistant / Susceptible)  

## 🔍 Key Insights
- Patient conditions like diabetes and infection frequency influence resistance  
- Previous hospital visits may impact antibiotic effectiveness  
- Certain antibiotics show higher resistance patterns  

## 🚀 Features
- Predicts antibiotic resistance  
- Handles categorical and numerical data  
- Provides feature importance analysis  

## 🛠 Installation
Install required libraries using:
pip install -r requirements.txt

## ▶️ How to Run
1. Open the Jupyter Notebook:
   model_training.ipynb  
2. Run all cells step-by-step  

## 🔮 Future Scope
- Extend model to predict multiple antibiotics  
- Improve accuracy using advanced models  
- Integrate with real-time healthcare systems  
