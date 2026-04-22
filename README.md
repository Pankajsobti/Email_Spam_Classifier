# 📩 SMS Spam Classifier using Machine Learning

## 📌 Overview

This project is an end-to-end Natural Language Processing (NLP) based system that classifies SMS messages as **Spam** or **Ham (Not Spam)**. It uses text preprocessing techniques and machine learning algorithms to build an accurate and efficient spam detection model.

The project demonstrates a complete ML workflow — from raw text cleaning to feature extraction and model training.

---

## 🚀 Features

* 📥 SMS text classification (Spam / Ham)
* 🧹 Text preprocessing (cleaning, stopwords removal, stemming)
* 🔤 Feature extraction using NLP techniques (Bag of Words / TF-IDF)
* 🤖 Machine learning model training
* 📊 Model evaluation and accuracy tracking
* 💾 Model saving for reuse

---

## 🧠 Tech Stack

* Python 🐍
* Pandas & NumPy
* Scikit-learn
* NLTK
* Matplotlib / Seaborn

---

## 📂 Project Structure

```
sms_spam_classifier.ipynb   # Complete ML pipeline
spam.csv                    # Dataset
model.pkl                   # Saved trained model
README.md                   # Documentation
```

---

## ⚙️ Workflow

### 1️⃣ Data Preprocessing

* Removed unnecessary columns
* Renamed columns for clarity
* Handled missing and duplicate values

### 2️⃣ Text Cleaning

* Lowercasing text
* Removing punctuation & special characters
* Tokenization
* Stopwords removal
* Stemming using Porter Stemmer

### 3️⃣ Feature Extraction

* Converted text into numerical format using:

  * Bag of Words / TF-IDF Vectorizer

### 4️⃣ Model Training

* Applied classification algorithms (e.g., Naive Bayes)
* Split dataset into training and testing sets

### 5️⃣ Model Evaluation

* Accuracy Score
* Confusion Matrix
* Precision / Recall

---

## 📊 Model Performance

| Metric    | Value     |
| --------- | ----------|
| Accuracy  | 97% – 98% |
| Precision | 98%       |
| Recall    | 96% – 97% |

---

## 💡 Key Insights

* Spam messages often contain promotional keywords
* Text preprocessing significantly improves model accuracy
* TF-IDF performs better than simple Bag of Words in many cases

---

## ▶️ How to Run

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/sms-spam-classifier.git
cd sms-spam-classifier
```

### Step 2: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run notebook

Open Jupyter Notebook and run:

```
sms_spam_classifier.ipynb
```

---

## 🔮 Future Improvements

* Deploy as a web app (Flask / Streamlit)
* Use deep learning models (LSTM / BERT)
* Improve dataset size for better accuracy

---



## 📜 License

This project is open-source and available under the MIT License.

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
