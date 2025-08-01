# 🧠 Breast Cancer Prediction with ML | Flask App

A machine learning-based diagnostic system for **early detection of breast cancer** using clinical features. This project classifies tumors as **benign or malignant** with **95%+ accuracy**, and includes a user-friendly **Flask web app** for real-time predictions.

![Breast Cancer Prediction Screenshot](https://github.com/user-attachments/assets/9989ffc4-b4a8-4e69-b0b3-c6441316572f)

🔗 **Live Demo**: [breast-cancer-prediction.onrender.com](https://breast-cancer-prediction-3-jy7d.onrender.com/)

---

## 🚀 Project Overview

Early detection significantly improves breast cancer survival rates. This project applies **machine learning** to patient diagnostic data and simulates a **real-time prediction interface** for healthcare professionals. The goal is to support better triaging and screening decisions using automated, data-driven insights.

---

## 📊 Problem Statement

> Predict whether a tumor is **benign** or **malignant** based on clinical features such as mean radius, texture, concavity, symmetry, and more.

### 🎯 Objectives:
- Build a robust ML model that generalizes well on unseen data
- Maintain interpretability for healthcare relevance
- Provide predictions through an accessible and intuitive UI

---

## 🧠 Technologies & Tools

| Category              | Tools & Technologies                                   |
|----------------------|--------------------------------------------------------|
| Programming Language | Python                                                 |
| Data Processing      | Pandas, NumPy                                          |
| Modeling             | scikit-learn (Logistic Regression, SVM, Random Forest) |
| Evaluation           | Accuracy, ROC-AUC, Confusion Matrix                    |
| Deployment           | Flask (Web Framework)                                  |
| Visualization        | Seaborn, Matplotlib                                    |
| Development Tools    | Git, Jupyter Notebook                                  |

---

## 🛠️ Key Features

- ✅ Clean and scalable preprocessing pipeline
- ✅ Evaluation with cross-validation and ROC-AUC
- ✅ Multiple ML models tested and compared
- ✅ Web-based real-time prediction using Flask
- ✅ Lightweight, modular, and production-ready

---

## 🗂️ Project Structure

```bash
breast-cancer-prediction/
│
├── static/                 # CSS files (if applicable)
├── templates/              # HTML templates for Flask
│   └── index.html
├── model/                  # Serialized ML model
│   └── model.pkl
├── app.py                  # Flask backend script
├── data.csv                # Dataset (optional: or link to source)
├── preprocess.ipynb        # Data cleaning and EDA
├── model_training.ipynb    # Model development and evaluation
├── requirements.txt        # Python dependencies
└── README.md               # Project overview (you're here!)
