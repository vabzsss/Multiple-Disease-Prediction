# Multiple Disease Prediction System

## 📌 Project Overview

The **Multiple Disease Prediction System** is a Machine Learning-based web application developed using Python and Streamlit. It predicts the possibility of three different diseases: Diabetes, Heart Disease, and Parkinson's Disease based on user-provided medical information.

The system uses different Machine Learning classification algorithms for each disease. Users can select a disease from the sidebar, enter the required medical parameters, and get a prediction result through an interactive web interface.

The project combines Machine Learning, data analysis, and web application development to provide a simple and accessible disease prediction system.

## 🎯 Objectives

- Develop a system that predicts multiple diseases using Machine Learning.
- Apply different classification algorithms for different diseases.
- Analyze medical datasets and identify relevant patterns.
- Train and evaluate Machine Learning models.
- Build an interactive web application using Streamlit.
- Provide predictions based on user input.

## ✨ Key Features

### 1. Diabetes Prediction
- Predicts whether a person is diabetic or non-diabetic.
- Uses medical parameters such as glucose level, blood pressure, BMI, insulin level, age, and pregnancies.
- Implements Support Vector Machine (SVM) with a Linear Kernel.

### 2. Heart Disease Prediction
- Predicts the possibility of heart disease.
- Uses parameters such as age, sex, chest pain type, cholesterol, blood pressure, maximum heart rate, and other medical attributes.
- Implements Logistic Regression.

### 3. Parkinson's Disease Prediction
- Predicts whether a person has Parkinson's disease.
- Uses biomedical voice measurement features such as frequency, jitter, shimmer, noise-to-harmonics ratio, and other voice characteristics.
- Implements Support Vector Machine (SVM) with a Linear Kernel.

### 4. Interactive Web Application
- Developed using Streamlit.
- Separate prediction pages for each disease.
- User-friendly sidebar navigation.
- Accepts medical information through input fields.
- Displays prediction results instantly.

## 🛠️ Technologies Used

**Programming Language**
- Python

**Machine Learning Libraries**
- Scikit-learn
- NumPy
- Pandas

**Web Framework**
- Streamlit
- Streamlit Option Menu

**Machine Learning Algorithms**

| Disease | Algorithm |
|---|---|
| Diabetes | Support Vector Machine (Linear Kernel) |
| Heart Disease | Logistic Regression |
| Parkinson's | Support Vector Machine (Linear Kernel) |

**Development Tools**
- Google Colab
- Jupyter Notebook
- VS Code
- Git & GitHub

## 📊 Datasets

The project uses three different datasets for training the prediction models.

### 1. Diabetes Dataset
Contains medical information such as:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

**Target Variable:** Outcome

### 2. Heart Disease Dataset
Contains medical attributes such as:
- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- ST Depression
- Slope
- Major Vessels
- Thalassemia

**Target Variable:** Target

### 3. Parkinson's Dataset
Contains biomedical voice measurements such as:
- MDVP Frequency
- Jitter
- Shimmer
- Noise-to-Harmonics Ratio (NHR)
- Harmonics-to-Noise Ratio (HNR)
- RPDE
- DFA
- Spread
- PPE

**Target Variable:** Status

## 🔄 Project Workflow

1. Import the required Python libraries.
2. Load the three medical datasets.
3. Explore dataset structure and statistical information.
4. Analyze target variable distributions.
5. Separate independent features and target variables.
6. Split datasets into training and testing sets.
7. Train individual Machine Learning models.
8. Evaluate models using accuracy scores.
9. Save trained models using Python Pickle.
10. Load saved models into the Streamlit application.
11. Accept user input through the web interface.
12. Generate disease prediction results.

## 🤖 Machine Learning Models

### Support Vector Machine (SVM)
SVM is used for Diabetes and Parkinson's Disease prediction. The implementation uses a Linear Kernel to classify input data into the respective categories.

### Logistic Regression
Logistic Regression is used for Heart Disease prediction. It estimates the probability of a person belonging to a particular disease category.

## 📈 Model Evaluation

The project uses Accuracy Score to evaluate the performance of the trained models.

The datasets are divided into training and testing sets to evaluate model performance on unseen data.

## 📂 Project Structure

```text
Multiple-Disease-Prediction/
│
├── app.py
│
├── dataset/
│   ├── diabetes.csv
│   ├── heart.csv
│   └── parkinsons.csv
│
├── saved_models/
│   ├── diabetes_model.sav
│   ├── heart_disease_model.sav
│   └── parkinsons_model.sav
│
├── colab_files_to_train_models/
│   ├── Multiple disease prediction system - diabetes.ipynb
│   ├── Multiple disease prediction system - heart.ipynb
│   └── Multiple disease prediction system - Parkinsons.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### Prerequisites
- Python 3.9 or compatible version
- pip
- VS Code or any Python IDE

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd multiple-disease-prediction-streamlit-app-main
```

### 2. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your default web browser.

## 🚀 Future Enhancements

- Add more disease prediction modules.
- Improve the user interface and experience.
- Add user authentication.
- Provide graphical reports of prediction results.
- Deploy the application on a cloud platform.
- Add more evaluation metrics for detailed model analysis.

## ⚠️ Disclaimer

This application is developed for educational and academic purposes only. Predictions are based on Machine Learning models and should not be considered a substitute for professional medical advice, diagnosis, or treatment.

## 👨‍💻 Contributors

Developed as a Machine Learning and Web Application project.

## 📄 License

This project is intended for educational and learning purposes.
