# 👕 Fashion Item Classification using Machine Learning

## 📖 Project Overview

This project focuses on classifying fashion items using Machine Learning techniques applied to the **Fashion MNIST dataset**.

Two different learning approaches were implemented and compared:

- ✅ Logistic Regression (Supervised Learning)
- ✅ K-Means Clustering (Unsupervised Learning)

The dataset was reduced to 5 fashion categories to simplify classification and improve interpretability.

---

## 📊 Dataset Information

- **Dataset:** Fashion MNIST
- **Source:** TensorFlow Keras Datasets
- **Image Size:** 28 × 28 grayscale images
- **Selected Classes (0–4):**
  - T-shirt/top
  - Trouser
  - Pullover
  - Dress
  - Coat

The dataset was filtered to include only the first 5 classes for focused classification analysis.

---

# 🧠 1️⃣ Logistic Regression (Supervised Learning)

## 🔹 Approach

- Loaded Fashion MNIST dataset
- Filtered to 5 classes
- Flattened 28x28 images into 784 features
- Applied feature scaling using StandardScaler
- Trained Logistic Regression model
- Evaluated using multiple classification metrics

## 🔹 Evaluation Metrics

- Accuracy Score
- Confusion Matrix
- Classification Report
- ROC Curve (One-vs-Rest)
- AUC Score for each class

This model predicts the actual category label of each fashion item.

---

# 🔵 2️⃣ K-Means Clustering (Unsupervised Learning)

## 🔹 Approach

- Loaded Fashion MNIST dataset
- Filtered to 5 classes
- Flattened image data
- Applied K-Means clustering
- Assigned cluster labels
- Compared clusters with true labels

## 🔹 Evaluation Metrics

- Confusion Matrix
- Classification Report
- Adjusted Rand Index (ARI)

K-Means groups similar fashion items without using labels during training.

---

## 📈 Model Comparison

| Model               | Type            | Uses Labels | Purpose                  |
|--------------------|----------------|-------------|--------------------------|
| Logistic Regression | Supervised     | Yes         | Classification           |
| K-Means            | Unsupervised   | No          | Clustering & Pattern Discovery |

This comparison demonstrates the difference between supervised and unsupervised learning approaches.

---

## 🛠 Technologies Used

- Python
- TensorFlow (Keras Datasets)
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Project Structure

```
Fashion-Item-Classification/
│
├── Logistic Regression.ipynb
├── K-Means Clustering.ipynb
└── README.md
```

---

## ▶ How to Run the Project

### 1️⃣ Install Required Libraries

```
pip install tensorflow numpy scikit-learn matplotlib seaborn
```

### 2️⃣ Open Jupyter Notebook

```
jupyter notebook
```

### 3️⃣ Run the Notebooks

- First run all cells in `Logistic Regression.ipynb`
- Then run all cells in `K-Means Clustering.ipynb`

---

## 🎯 Key Learning Outcomes

This project demonstrates:

- Image preprocessing and reshaping
- Feature scaling
- Supervised vs Unsupervised learning
- Multi-class classification
- ROC Curve and AUC analysis
- Clustering evaluation using Adjusted Rand Index
- Confusion matrix visualization

---

## 🚀 Future Improvements

- Use more advanced classifiers (SVM, Random Forest, Neural Networks)
- Train on all 10 Fashion MNIST classes
- Implement Convolutional Neural Networks (CNN)
- Perform hyperparameter tuning
- Deploy as a web application

---

## 👨‍💻 Author

Machine Learning Engineer passionate about:

- Computer Vision
- Classification Models
- Pattern Recognition
- Real-world ML applications

---

If you found this project useful, feel free to ⭐ the repository.