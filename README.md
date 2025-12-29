# 🧠 Research Topic Prediction (Multi-Label Classification)

## Problem Statement
Researchers now have access to massive online archives of scientific articles. As a result, finding relevant papers has become harder. **Topic tagging / topic prediction** helps by assigning one or more subject labels to each article, improving search, filtering, and recommendation.


![Research Topic Prediction](./Image.png)

This project builds a model that takes a paper’s **title + abstract** and predicts its topic(s).  
✅ **Note:** An article can belong to **more than one** topic (**multi-label classification**).

---

## 🏷️ Target Topics
The dataset covers 6 research domains:

1. Computer Science  
2. Physics  
3. Mathematics  
4. Statistics  
5. Quantitative Biology  
6. Quantitative Finance  

---

## 🔍 What This Project Does
Given a dataset of scientific article **titles and abstracts**, the pipeline:

1. Cleans and prepares text data  
2. Encodes labels for **multi-label** learning  
3. Converts text into numeric features (e.g., TF-IDF / embeddings)  
4. Trains one or more classifiers for topic prediction  
5. Evaluates performance using multi-label metrics  
6. Generates predicted topics for the test set

---

## 🧠 Approach (Typical Pipeline)
### 1) Data Preprocessing
- Combine **title + abstract**
- Text normalization (lowercasing, punctuation removal)
- Optional lemmatization / stopword handling

### 2) Label Preparation (Multi-Label)
- Convert topic labels into a multi-hot vector (e.g., `MultiLabelBinarizer`)

### 3) Feature Engineering
- TF-IDF (baseline)  
- OR sentence embeddings (advanced)

### 4) Modeling Options
- Logistic Regression (One-vs-Rest)
- Linear SVM (One-vs-Rest)
- Random Forest (baseline)
- Neural models (optional upgrade)

### 5) Evaluation
Recommended multi-label metrics:
- **Micro / Macro F1-score**
- Precision / Recall
- Hamming Loss
- Subset Accuracy (strict)

---

## 📈 Why This Matters
Accurate topic prediction helps:
- Faster paper discovery & search
- Better recommender systems
- Automatic tagging for digital libraries
- Trend and research landscape analysis

---

## 🛠️ Tech Stack
- Python
- Pandas / NumPy
- Scikit-learn
- NLTK / spaCy (optional)
- Matplotlib / Seaborn (optional)
