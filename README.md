# 📧 Spam Mail Prediction using Machine Learning

A Machine Learning project that classifies emails as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques and a supervised learning model.

This project helps automate email filtering by analyzing the content of messages and predicting whether an email is legitimate or spam.

---

## 📌 Project Overview

Email spam is one of the most common problems in digital communication. Spam messages often contain advertisements, phishing attempts, scams, or malicious links.

This project uses Natural Language Processing (NLP) and Machine Learning to build a classifier capable of detecting spam emails based on the text content of messages.

The model learns patterns from historical email data and predicts whether a new email is spam or not.

---

## 🚀 Features

* Spam vs Ham Email Classification
* Data Cleaning and Preprocessing
* Text Vectorization using TF-IDF
* Machine Learning-Based Prediction
* High-Speed Email Classification
* Interactive User Input Testing
* Binary Classification Problem

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Scikit-Learn

### Machine Learning Concepts

* Natural Language Processing (NLP)
* Text Preprocessing
* TF-IDF Vectorization
* Supervised Learning
* Classification

---

## 📂 Dataset Information

The dataset contains email messages labeled as:

| Label | Meaning                |
| ----- | ---------------------- |
| 0     | Ham (Legitimate Email) |
| 1     | Spam Email             |

### Example

| Email Message                           | Label |
| --------------------------------------- | ----- |
| Congratulations! You won a free iPhone. | Spam  |
| Meeting scheduled at 2 PM tomorrow.     | Ham   |

---

## ⚙️ Project Workflow

### 1. Data Collection

Load the email dataset containing message text and corresponding labels.

### 2. Data Preprocessing

* Handle missing values
* Clean text data
* Convert labels into numerical format

### 3. Feature Extraction

Convert text messages into numerical vectors using TF-IDF.

```python
feature_extraction = TfidfVectorizer(min_df=1, stop_words='english', lowercase=True)
```

### 4. Train-Test Split

Split the dataset into training and testing sets.

```python
X_train, X_test, Y_train, Y_test = train_test_split(
    X, Y, test_size=0.2, random_state=3
)
```

### 5. Model Training

Train the Machine Learning model using the training data.

```python
model.fit(X_train, Y_train)
```

### 6. Prediction

Predict whether a new email is Spam or Ham.

```python
prediction = model.predict(input_data_features)
```

---

## 🔄 Machine Learning Pipeline

```text
Email Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Label Encoding
      │
      ▼
TF-IDF Vectorization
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
Spam / Ham Classification
```

---

## 💻 Example Usage

### Input Email

```text
Congratulations!
You have won a free lottery worth $10,000.
Click here to claim your prize.
```

### Prediction

```text
Spam Mail
```

---

### Input Email

```text
Hello Team,

The meeting is scheduled for tomorrow at 11 AM.

Regards
```

### Prediction

```text
Ham Mail
```

---

## 📊 Model Evaluation

The model is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix

Example:

```text
Training Accuracy : 96%
Testing Accuracy  : 95%
```

---

## 🎯 Learning Outcomes

Through this project I learned:

* Natural Language Processing (NLP)
* Text Vectorization Techniques
* TF-IDF Implementation
* Data Preprocessing
* Classification Algorithms
* Model Evaluation
* Real-World Spam Detection Systems

---

## 🔐 Real-World Applications

* Gmail Spam Detection
* Email Security Systems
* Fraud Detection
* Phishing Prevention
* Enterprise Email Filtering

---

## 📁 Project Structure

```text
Spam-mail-Prediction/
│
├── Spam_Mail_Prediction.ipynb
├── mail_data.csv
├── README.md
└── requirements.txt
```

---

## 🔮 Future Improvements

* Deploy using Streamlit
* Email Inbox Integration
* Deep Learning Models
* Real-Time Email Classification
* Web Application Interface
* Multi-Language Spam Detection

---

## 👨‍💻 Author

**Anshul Nangru**

BCA Student | Machine Learning Enthusiast

GitHub: https://github.com/anshulnangru

---

## ⭐ Support

If you found this project useful, consider giving this repository a star ⭐.
