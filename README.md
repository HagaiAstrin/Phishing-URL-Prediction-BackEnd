# 🛡️ Phishing URL Detection Using Machine Learning

## 🧩 Overview
In the modern digital landscape, **phishing attacks** remain one of the most prevalent cybersecurity threats, targeting both individuals and organizations.  
This project focuses on building and evaluating multiple **machine learning models** to automatically detect **phishing URLs** using a comprehensive set of URL- and domain-based features.

By combining advanced feature engineering, statistical analysis, and predictive modeling, the system classifies URLs as **“Phishing”** or **“Legitimate”**, aiming to strengthen web security and protect users against malicious online activities.

---

## 📊 Dataset
The dataset includes a diverse range of URL-related attributes, such as:
- **Structural features** — URL length, presence of special characters, subdomain depth.  
- **Domain features** — WHOIS metadata, DNS records, domain age, SSL certificate details.  
- **Traffic & popularity metrics** — PageRank, Alexa ranking, and web traffic scores.  
- **Heuristic & behavioral indicators** — Statistical reports and blacklisting information.

The **target variable** is binary:
- `Phishing` → Malicious URL designed to deceive users.  
- `Legitimate` → Safe and verified website.

---

## 🧠 Models Implemented
The following machine learning algorithms were trained and compared:
- **Logistic Regression**
- **Decision Tree Classifier**
- **Random Forest Classifier**
- **Support Vector Machine (SVM)**
- **Multilayer Perceptron (Neural Network)**

Each model was evaluated using key performance metrics:
- Accuracy  
- Precision  
- Recall  
- F1-Score  
- AUC-ROC Curve  

---

## ⚙️ Usage
1. **Clone the repository**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2. **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3. **Train and evaluate models**
    ```bash
    python phishing_url_model.py
    ```

---

## 📈 Results
The project outputs:
- Detailed performance reports and metrics  
- Confusion matrices for all models  
- Visual comparisons (ROC curves, feature importance plots)  

These insights help determine the most effective model for phishing URL detection and guide further optimization.

---

## 👥 Team Members
- **Hagai Astrin**  
- **Assaf Zaneu**  
- **Yehonatan Segal**  
- **Barak Tubul**  
- **Nofar Avraham**

---

## 🚀 Project Goal
Our mission is to enhance online safety by delivering a **scalable, ML-driven phishing detection framework** that can be seamlessly integrated into modern cybersecurity platforms or browser-based defense systems.

---

## 📄 License
This project is distributed under the terms of the [MIT License](LICENSE).

---

## 🤝 Contributing
We welcome community contributions!  
If you’d like to improve the model, enhance the feature set, or add visualizations, please open an **issue** or submit a **pull request**.

---

## 📬 Contact
For inquiries or collaboration opportunities, please reach out to any of the project contributors.
