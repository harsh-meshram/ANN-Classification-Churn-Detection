# ANN Classification - Customer Churn Detection

A deep learning-based web application that predicts customer churn using an Artificial Neural Network (ANN) built with TensorFlow/Keras and deployed via Streamlit.

## 🚀 Live Demo

Run locally with:
```bash
streamlit run app.py
```

## 📋 Overview

This project uses a trained ANN model to predict whether a bank customer is likely to churn (leave the bank) based on various features like credit score, geography, gender, age, balance, and more.

## 🏗️ Project Structure

```
├── app.py                    # Streamlit web application
├── experiments.ipynb         # Model training & experimentation notebook
├── prediction.ipynb          # Prediction & inference notebook
├── model.h5                  # Trained ANN model
├── ohe_geo.pkl               # OneHotEncoder for Geography
├── label_encode_gender.pkl   # LabelEncoder for Gender
├── scaler.pkl                # StandardScaler for feature scaling
├── Churn_Modelling.csv       # Dataset
├── requirements.txt          # Python dependencies
└── README.md
```

## 🔧 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/harsh-meshram/ANN-Classification-Churn-Detection.git
   cd ANN-Classification-Churn-Detection
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the app:**
   ```bash
   streamlit run app.py
   ```

## 📊 Features

The model uses the following input features to predict churn:

| Feature | Description |
|---------|-------------|
| Credit Score | Customer's credit score |
| Geography | Customer's country (France, Spain, Germany) |
| Gender | Male / Female |
| Age | Customer's age |
| Tenure | Number of years as a bank customer |
| Balance | Account balance |
| Number of Products | Number of bank products used |
| Has Credit Card | Whether the customer has a credit card |
| Is Active Member | Whether the customer is an active member |
| Estimated Salary | Customer's estimated salary |

## 🧠 Model Architecture

- **Type:** Artificial Neural Network (ANN)
- **Framework:** TensorFlow / Keras
- **Input:** 12 features (after encoding)
- **Output:** Churn probability (0-1)

## 🛠️ Tech Stack

- **Python** - Core programming language
- **TensorFlow/Keras** - Deep learning framework
- **Streamlit** - Web application framework
- **Scikit-learn** - Data preprocessing
- **Pandas & NumPy** - Data manipulation

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
