# 🔥 Forest Fire Prediction Using Machine Learning

## 📌 Project Overview

This project aims to predict the **Fire Weather Index (FWI)** using Machine Learning techniques based on meteorological and environmental parameters.

The project uses the Algerian Forest Fires Dataset and implements a Ridge Regression model to predict FWI values.

A Flask-based web application is developed to allow users to enter environmental parameters and get predictions through a simple web interface.

## 🎯 Objectives

- Analyze the Algerian Forest Fires dataset.
- Perform data cleaning and preprocessing.
- Explore relationships between different environmental features.
- Train a Machine Learning regression model.
- Predict Fire Weather Index (FWI).
- Deploy the trained model using Flask.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Flask
- HTML/CSS
- Jupyter Notebook

## 🤖 Machine Learning Model

**Algorithm:** Ridge Regression

**Preprocessing:** StandardScaler

The model uses the following nine input features:

1. Temperature
2. Relative Humidity (RH)
3. Wind Speed (Ws)
4. Rain
5. Fine Fuel Moisture Code (FFMC)
6. Duff Moisture Code (DMC)
7. Initial Spread Index (ISI)
8. Classes
9. Region

The trained model and scaler are saved using Pickle.

## 📂 Project Structure

```text
PROJECT forestfire/
│
├── models/
│   ├── ridge.pkl
│   └── scaler.pkl
│
├── notebooks/
│   ├── Model_training.ipynb
│   ├── Multiple_linear_regression.ipynb
│   ├── Simple_linear_regressionProject.ipynb
│   └── Dataset files
│
├── templates/
│   ├── home.html
│   └── index.html
│
├── application.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Forest-Fire-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Forest-Fire-Prediction
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Flask application

```bash
python application.py
```

### 7. Open in browser

Visit:

```text
http://127.0.0.1:5000/
```

Enter the required environmental parameters and click Predict to obtain the FWI prediction.

## 📊 Project Workflow

1. Dataset Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Data Preprocessing
6. Feature Scaling using StandardScaler
7. Model Training using Ridge Regression
8. Model Serialization using Pickle
9. Flask Web Application Development
10. FWI Prediction

## 🚀 Future Improvements

- Experiment with additional regression algorithms.
- Improve prediction accuracy through hyperparameter tuning.
- Develop a more interactive user interface.
- Deploy the application on a cloud platform.
- Add model evaluation visualizations and performance metrics.

## 👨‍💻 Author

**Nitin**

B.Tech – Artificial Intelligence and Machine Learning

---

⭐ If you find this project useful, consider giving the repository a star!