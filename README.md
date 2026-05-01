# 🛡️ Online Payments Fraud Detection using Machine Learning

## 📌 Overview

With the rapid growth of digital transactions, fraudulent activities have become a major concern.
This project builds a **machine learning-based fraud detection system** that identifies suspicious transactions in real-time using a **Random Forest Classifier**.

---

## 🎯 Key Features

* 🔍 Detects fraudulent transactions with high accuracy
* ⚡ Real-time prediction via web interface
* 🧠 Machine Learning model trained on transaction data
* 🌐 Flask-based web application
* 💾 Model persistence using `joblib`

---

## 🧠 Problem Statement

Traditional fraud detection systems are:

* Manual
* Time-consuming
* Difficult to scale

This project provides an **automated and scalable solution** capable of handling large transaction volumes efficiently.

---

## 📊 Dataset Information

The dataset contains transaction-level details:

| Feature          | Description                   |
| ---------------- | ----------------------------- |
| `step`           | Time step (1 step = 1 hour)   |
| `type`           | Transaction type              |
| `amount`         | Transaction amount            |
| `oldbalanceOrg`  | Sender balance before         |
| `newbalanceOrig` | Sender balance after          |
| `oldbalanceDest` | Receiver balance before       |
| `newbalanceDest` | Receiver balance after        |
| `isFraud`        | Target (0 = Legit, 1 = Fraud) |

---

## ⚙️ Tech Stack

* **Frontend:** HTML, CSS
* **Backend:** Flask (Python)
* **ML Model:** Random Forest Classifier
* **Libraries:** Pandas, NumPy, Scikit-learn, Joblib

---

## 🔄 System Architecture

```
User Input → Web Interface → Flask API → ML Model → Prediction Output
```

---

## 🧪 Model Development

* Data Cleaning & Preprocessing
* Encoding categorical variables
* Train-Test Split (80/20)
* Model Comparison (Decision Tree, SVM, Random Forest)
* Final Model: **Random Forest (best performance)**

---

## 📈 Performance Metrics

* Accuracy
* Precision
* Recall

### Sample Predictions

* Small transaction (₹500) → ✅ Not Fraud
* High-risk transaction (₹100,000) → 🚨 Fraud

---

## 🌐 Web Application

### 🏠 Home Page

<img width="960" height="451" src="https://github.com/user-attachments/assets/24ead299-ec88-43d1-89e9-059eb29676c3" />

### 🔍 Prediction Page

<img width="960" height="446" src="https://github.com/user-attachments/assets/27e7d44a-e803-4d2f-9b2b-5d33dbfe9d0a" />

### 📊 Result Page

<img width="960" height="440" src="https://github.com/user-attachments/assets/a772e49f-0a2d-4d99-91a8-20c2c457887b" />

---

## 🎥 Demo

👉 https://drive.google.com/file/d/1jmKk_sRL-CMdaDDxAIpWMHPKDc0F30Jf/view?usp=drive_link

---

## 🚀 How to Run Locally

```bash
# Clone repository
git clone https://github.com/Digvijay1009/Online-Payments-Fraud-Detection.git

# Navigate to project
cd Online-Payments-Fraud-Detection

# Install dependencies
pip install -r requirements.txt

# Run Flask app
python app.py
```

---

## ⚠️ Limitations

* Dependent on dataset quality
* May produce false positives in rare cases

---

## 🔮 Future Improvements

* Integration with real-time banking APIs
* Deep Learning models for enhanced detection
* Mobile application deployment

---

## 🏁 Conclusion

This project demonstrates how machine learning can enhance **financial security** by detecting fraudulent transactions efficiently and in real time.

---

## 👨‍💻 Author

**Digvijay**
GitHub: https://github.com/Digvijay1009
