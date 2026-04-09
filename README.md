# 🧠 NLP Application (NER + Question Answering + Sentiment Analysis)

## 📌 Overview

This project is a Python-based **Natural Language Processing (NLP) application** built using **Object-Oriented Programming (OOP)** principles.

It provides a simple command-line interface where users can:

* Register and login
* Perform multiple NLP tasks using an external API

---

## 🚀 Features

### 🔐 User Authentication System

* Register with name, email, and password
* Login with validation
* In-memory database using Python dictionary

---

### 🧾 NLP Functionalities

#### 1️⃣ Named Entity Recognition (NER)

* Extract entities like **Person, Organization, Location**
* Example:

  ```
  Input: Virat Kohli lives in Delhi
  Output: Virat Kohli (Person), Delhi (Location)
  ```

---

#### 2️⃣ Question Answering (Q&A)

* Answer questions based on given context
* Example:

  ```
  Context: India is a country in Asia
  Question: Where is India?
  Output: Asia
  ```

---

#### 3️⃣ Sentiment Analysis

* Detect emotional tone of text
* Example:

  ```
  Input: I love this project
  Output: joy
  ```

---

## 🛠️ Tech Stack

* Python (OOP concepts)
* API: nlpcloud
* Models used:

  * gpt-oss-120b → NER & Q&A
  * gpt-oss-120b → Sentiment Analysis

---

## ▶️ How to Run

### 1. Install dependency

```
pip install nlpcloud
```

### 2. Run the program

```
python app.py
```

### 3. Follow menu options

* Register or Login
* Choose NLP feature

---

## 🧪 Sample Inputs

### 🔹 NER

```
Enter paragraph:
Elon Musk founded Tesla

Search: person
```

---

### 🔹 Question Answering

```
Context:
Python is used for AI and ML

Question:
What is Python used for?
```

---

### 🔹 Sentiment Analysis

```
I am very happy with this result
```

---

## ⚠️ Important Notes

* This project uses an external API (nlpcloud)
* API has **rate limits (429 error possible)**
* Replace API key with your own

---

## 🔐 Security Warning

Do NOT expose your API key publicly.
Use environment variables instead:

```python
import os
API_KEY = os.getenv("NLP_API_KEY")
```

---

## 💡 Future Improvements

* Add GUI (Tkinter / Web app using Flask)
* Use database instead of dictionary
* Add proper language detection feature
* Improve error handling for API failures

---

## 👨‍💻 Author

Yash Bansal
