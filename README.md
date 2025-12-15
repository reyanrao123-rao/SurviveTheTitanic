# SurviveTheTitanic
# 🚢 TitanicFatePredictor  
*A Machine Learning Project using Gradio*

---

## 📘 About This Project
This project is part of my **Machine Learning course task**.  
In this project, I have built a simple **machine learning model** that predicts whether a passenger survived the Titanic disaster or not.

To make the project more interactive and easy to understand, I deployed the model using **Gradio**, which provides a clean web interface where users can enter passenger details and get instant predictions.

This project helped me understand how machine learning models work in real-life applications.

---

## 🎯 Aim of the Project
The main goal of this project is:
- To apply machine learning concepts on a real dataset
- To build a classification model
- To deploy the trained model using Gradio

---

## 📊 Dataset Information
- **Dataset Name:** Titanic Dataset  
- **Source:** Commonly used public dataset for ML learning  
- **Problem Type:** Binary Classification  
- **Target Variable:**  
  - `Survived = 1` → Passenger survived  
  - `Survived = 0` → Passenger did not survive  

---

## 🧠 Machine Learning Model
- **Algorithm Used:** Logistic Regression  
- **Why this model?**  
  Logistic Regression is simple, easy to interpret, and suitable for binary classification problems like survival prediction.

---

## 📥 Input Features
The model takes the following inputs from the user:

| Feature | Explanation |
|-------|------------|
| Pclass | Passenger class (1st, 2nd, or 3rd) |
| Sex | Gender of passenger |
| Age | Age of passenger |
| SibSp | Number of siblings/spouses onboard |
| Parch | Number of parents/children onboard |
| Fare | Ticket fare paid |

---

## 📤 Output
- **Survived** ✅  
- **Not Survived** ❌  

The output is displayed instantly on the Gradio interface.

---

## 🖥️ Gradio Web Interface
Gradio is used to convert the machine learning model into a simple web app.

The interface allows users to:
- Enter passenger details easily
- Click a button to make prediction
- See the result without any technical knowledge

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Gradio  

---

## ▶️ How to Run This Project
Follow these steps to run the project locally:

```bash
pip install gradio pandas numpy scikit-learn
python app.py
