# 📧 Email Spam Detection using Machine Learning

## 📌 Project Overview

Email Spam Detection is a Machine Learning project that classifies emails as **Spam** or **Ham (Not Spam)**. This project uses a preprocessed email dataset containing word-frequency features and applies the **Multinomial Naive Bayes** algorithm to accurately detect spam emails.

This project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and prediction.

---

## 🚀 Features

- Load and analyze email dataset
- Perform Exploratory Data Analysis (EDA)
- Visualize spam vs ham email distribution
- Train a Multinomial Naive Bayes classifier
- Evaluate model performance
- Predict whether an email is spam or ham
- Save the trained model for future use

---

## 📂 Project Structure

```
Email-Spam-Detection/
│
├── Dataset/
│   └── emails.csv
│
├── Models/
│   └── spam_model.pkl
│
├── Spam_Email_Detection.ipynb
├── requirements.txt
├── README.md
└── app.py (Optional)
```

---

## 📊 Dataset

- **Dataset Name:** Email Spam Classification Dataset
- **Source:** Kaggle
- **Features:** 3000+ word frequency columns
- **Target Column:** `Prediction`

### Target Values

| Value | Meaning |
|-------|---------|
| 0 | Ham (Not Spam) |
| 1 | Spam |

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📈 Exploratory Data Analysis (EDA)

The project includes:

- Dataset information
- Missing value analysis
- Duplicate record detection
- Spam vs Ham distribution
- Pie chart visualization
- Bar chart visualization
- Top 20 most frequent words
- Top spam words
- Top ham words
- Correlation heatmap

---

## 🤖 Machine Learning Algorithm

**Multinomial Naive Bayes**

Why Naive Bayes?

- Fast and efficient
- Well suited for text classification
- High accuracy for spam detection
- Handles high-dimensional data effectively

---

## 📊 Model Workflow

```
Dataset
   │
   ▼
Data Exploration
   │
   ▼
EDA & Visualization
   │
   ▼
Feature Selection
   │
   ▼
Train-Test Split
   │
   ▼
Model Training
   │
   ▼
Prediction
   │
   ▼
Model Evaluation
```

---

## 📌 Performance Metrics

The model is evaluated using:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/TirupathiHemavathi/-spam-mail-detection.git
```

### 2. Navigate to the Project Folder

```bash
cd -spam-mail-detection
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Spam_Email_Detection.ipynb
```

Run all the cells sequentially.

---

## 📷 Visualizations

The project generates:

- Spam vs Ham Pie Chart
- Spam vs Ham Count Plot
- Top 20 Frequent Words
- Top Spam Words
- Top Ham Words
- Correlation Heatmap

---

## 📌 Future Improvements

- Add Logistic Regression and SVM models for comparison
- Hyperparameter tuning
- Deploy the model using Flask
- Build a responsive web interface
- Deploy the application on Render or Streamlit Cloud

---

GitHub:
https://github.com/TirupathiHemavathi

---

## ⭐ Repository

If you found this project useful, consider giving it a ⭐ on GitHub.
