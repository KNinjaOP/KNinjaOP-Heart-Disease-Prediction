# ❤️ Heart Disease Prediction System

A Machine Learning-powered web application that predicts the likelihood of heart disease based on various patient health parameters. The application is built using Python, Scikit-learn, and Streamlit, providing an interactive and user-friendly interface for real-time predictions.

## 🚀 Features

- Predict heart disease risk instantly
- Interactive and responsive Streamlit interface
- K-Nearest Neighbors (KNN) Machine Learning model
- Data preprocessing and feature scaling
- One-hot encoding for categorical variables
- Real-time prediction results
- Simple and easy-to-use design

## 🛠️ Tech Stack

- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Joblib

## 📊 Input Parameters

The model predicts heart disease risk using the following inputs:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol Level
- Fasting Blood Sugar
- Resting ECG Results
- Maximum Heart Rate
- Exercise-Induced Angina
- Oldpeak (ST Depression)
- ST Slope

## 🎯 Prediction Output

The application provides one of the following results:

- **High Risk of Heart Disease**
- **Low Risk of Heart Disease**

## 📂 Project Structure

```text
Heart-Disease-Prediction/
│
├── app.py
├── KNN_heart.pkl
├── scaler.pkl
├── columns.pkl
├── heart.csv
├── requirements.txt
└── README.md
```

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/heart-disease-prediction.git
cd heart-disease-prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

## 🌐 Deployment

This project can be deployed easily using:

- Streamlit Community Cloud
- Hugging Face Spaces
- Render

## 📈 Machine Learning Workflow

1. Data Collection
2. Data Preprocessing
3. Feature Encoding
4. Feature Scaling
5. Model Training (KNN)
6. Model Evaluation
7. Deployment with Streamlit

## 📸 Application Preview

Users can enter their medical details and receive an instant prediction about their heart disease risk.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork the repository and submit a pull request.

## 👨‍💻 Author

**Krishna Verma**

B.Tech Computer Science Engineering  
Galgotias University

---

⭐ If you found this project useful, consider giving it a star on GitHub.