# 🔐 Phishing Detection using TinyBERT

A deep learning-based phishing detection system that classifies URLs and messages as **Phishing or Legitimate** using a lightweight **TinyBERT model**.

---

## 📌 Overview

This project leverages **Natural Language Processing (NLP)** and **Transformer models** to detect phishing attempts from:

* URLs
* Email-like text content

It uses **TinyBERT**, a compressed version of BERT, for efficient and fast predictions.

---

## ⚙️ Features

* 🔍 URL & text-based phishing detection
* 🧠 Transformer-based model (TinyBERT)
* 📊 Multi-dataset training
* ⚡ Lightweight and fast inference
* 📈 Performance evaluation with classification metrics

---

## 🏗️ Architecture

```
Input (URL / Email Text)
        ↓
Text Cleaning & Preprocessing
        ↓
Tokenization (BERT Tokenizer)
        ↓
TinyBERT Model
        ↓
Classification (Phishing / Legitimate)
```

---

## 📂 Project Structure

```
├── phishing_project.py      # Main training & inference script
├── Phishing UI.ipynb       # Notebook UI (optional)
├── tinybert_model.pth      # Saved trained model
├── datasets/               # CSV datasets
└── requirements.txt
```

---

## 🧪 Installation

### 1. Clone Repository

```
git clone <your-repo-url>
cd phishing-detection
```

### 2. Install Dependencies

```
pip install torch transformers pandas scikit-learn matplotlib tqdm opencv-python flask tldextract
```

---

## 📊 Dataset

The model is trained on multiple datasets:

* dataset_phishing.csv
* Phishing_Legitimate_full.csv
* PhiUSIIL_Phishing_URL_Dataset.csv

These datasets include:

* URLs
* Labels (Phishing / Legitimate)

---

## 🧠 Model Details

* Model: **TinyBERT (prajjwal1/bert-tiny)**
* Task: Binary Classification
* Framework: PyTorch
* Loss Function: CrossEntropyLoss
* Optimizer: AdamW

---

## 🏋️ Training

The model is trained using:

* Tokenized input sequences
* Train-test split (80/20)
* Batch training with DataLoader

Training loop:

```
for epoch in range(epochs):
    forward pass
    compute loss
    backward propagation
    optimizer step
```

---

## 📈 Evaluation

* Accuracy calculation
* Classification report:

  * Precision
  * Recall
  * F1-score

---

## 🔮 Inference

Use the function:

```python
predict_phishing(text, threshold=0.2)
```

Example:

```python
text = "Click here to verify your account immediately"
result = predict_phishing(text)
print(result)
```

Output:

* **Phishing**
* **Legitimate**

---

## 📊 Output

* Model file: `tinybert_model.pth`
* Accuracy score
* Classification report

---

## ⚠️ Notes

* Requires GPU for faster training (optional)
* Threshold can be tuned for better precision/recall trade-off
* Dataset quality heavily impacts performance

---

## 🚧 Future Improvements

* Real-time browser extension
* API deployment using Flask
* Integration with email clients
* Advanced feature engineering (URL structure, domain analysis)

---

## 👨‍💻 Author

Hemanth Koutharapu
Cybersecurity Enthusiast

---

## 📜 License

Refer to LICENSE file.

---

## ⭐ Final Note

This project demonstrates how **Transformer models + Cybersecurity** can be combined to build intelligent phishing detection systems suitable for:

* Email security
* Web filtering
* SOC automation
* AI-based threat detection

---
