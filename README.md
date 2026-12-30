# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

House Price Prediction is a Machine Learning project that predicts the estimated price of a house based on its features, such as area, number of bedrooms, bathrooms, stories, parking facilities, and furnishing status.

This project uses regression algorithms to analyze housing data and estimate property prices. A Streamlit web application provides an interactive interface for real-time predictions.

## 🎯 Objectives

- Analyze housing data using Python.
- Perform data preprocessing and feature engineering.
- Train and evaluate multiple Machine Learning regression algorithms.
- Compare model performance.
- Build a real-time house price prediction web application.

## 📊 Dataset Information

- Dataset: Housing Dataset
- Total Records: 545
- Total Columns: 13
- Target Variable: `price`

### Features

- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road
- Guest Room
- Basement
- Hot Water Heating
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status

## 🤖 Machine Learning Algorithms

The following algorithms were implemented:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

## 📈 Model Performance

| Algorithm | R² Score | MAE |
|---|---:|---:|
| Linear Regression | 65.29% | 970,043.40 |
| Decision Tree | 48.27% | 1,207,530.67 |
| Random Forest | 61.00% | 1,028,100.43 |

**Best Performing Model:** Linear Regression based on the current test-set evaluation.

Note: R² represents the proportion of variance explained by the model. These results are from one train-test split and may vary with different data splits.

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Streamlit

## 🌐 Web Application

The project includes a Streamlit web application where users can:

- Enter house details.
- Select house features.
- Get an estimated house price.
- Interact with the trained Machine Learning model.

## 🚀 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/GOKUL-S404/House-Price-Prediction-ML.git
```

### 2. Navigate to the project folder

```bash
cd House-Price-Prediction-ML
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment

Windows:

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Streamlit application

```bash
streamlit run app.py
```

## 📁 Project Structure

```text
House-Price-Prediction-ML/
│
├── app.py
├── house_price_model.pkl
├── requirements.txt
├── README.md
└── House_Price.ipynb
```

## 🔮 Future Improvements

- Improve model performance through hyperparameter tuning.
- Perform cross-validation.
- Add more housing features.
- Deploy the application online.
- Improve the user interface.

## 👨‍💻 Author

**Gokul S**

B.E. Artificial Intelligence and Machine Learning

GitHub: https://github.com/GOKUL-S404

## ⭐ Acknowledgement

This project was developed as a practical application of Machine Learning concepts, regression algorithms, and Python-based web development.