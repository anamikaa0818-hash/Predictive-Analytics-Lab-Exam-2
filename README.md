# Binary Classification using Machine Learning

## 📌 Project Overview

This project demonstrates a **binary classification task using Machine Learning**.
The dataset is preprocessed, analyzed, and used to train classification models to predict the **target class** based on given features.

The workflow includes **data preprocessing, visualization, model training, evaluation, and decision boundary visualization**.

---

## 📂 Dataset

The dataset used in this project is:

**`Lab_Exam_binary_classification_dataset.csv`**

It contains multiple features and a **Target variable** representing the class label.

### Features

* `Feature1`
* `Feature2`
* `Feature3` (if available depending on dataset)
* `Target` – classification label

---

## ⚙️ Technologies Used

* **Python**
* **Pandas** – Data manipulation
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Visualization
* **Scikit-learn** – Machine learning models

---

## 🔎 Project Workflow

### 1️⃣ Data Loading

The dataset is loaded using **Pandas** and basic information about the dataset is explored.

```python
df = pd.read_csv("Lab_Exam_binary_classification_dataset.csv")
```

Basic analysis includes:

* Dataset shape
* Summary statistics
* Missing value detection

---

### 2️⃣ Data Visualization

Initial visualization is performed to understand the dataset.

* Histogram plots for feature distributions
* Bar chart for **Target variable distribution**

---

### 3️⃣ Data Cleaning

Missing values in the **Target variable** are handled using the **mode value**.

```python
df['Target'] = df['Target'].fillna(df['Target'].mode()[0])
```

---

### 4️⃣ Encoding

The target variable is converted into numerical form using **Label Encoding**.

```python
from sklearn.preprocessing import LabelEncoder
```

---

### 5️⃣ Outlier Removal

Outliers in **Feature1** are removed using the **IQR (Interquartile Range) method**.

Steps:

1. Calculate Q1 and Q3
2. Compute IQR
3. Remove values outside the acceptable range

---

### 6️⃣ Train-Test Split

The dataset is split into **training and testing sets**.

```python
train_test_split(test_size=0.2, random_state=42)
```

* **80% training data**
* **20% testing data**

---

### 7️⃣ Feature Scaling

Features are standardized using **StandardScaler**.

This ensures all features contribute equally to the model.

---

## 🤖 Machine Learning Models

### 1️⃣ Decision Tree Classifier

A Decision Tree model is trained to classify the target variable.

```python
from sklearn.tree import DecisionTreeClassifier
```

The model learns decision rules from the data to classify observations.

---

### 2️⃣ Logistic Regression

Logistic Regression is also used as a classification algorithm.

```python
from sklearn.linear_model import LogisticRegression
```

This model estimates probabilities and assigns classes based on a decision threshold.

---

## 📊 Model Evaluation

The model performance is evaluated using:

* **Accuracy Score**
* **Confusion Matrix**
* **Classification Report**

Example:

```python
accuracy_score(y_test, y_pred)
confusion_matrix(y_test, y_pred)
classification_report(y_test, y_pred)
```

---

## 📉 Decision Boundary Visualization

The classification boundary is visualized using **Matplotlib** to understand how the model separates different classes.

This helps interpret the model's predictions in the feature space.

---

## 📁 Repository Structure

```
Binary-Classification-Lab/
│
├── Lab_Exam_binary_classification_dataset.csv
├── code.ipynb
├── README.md
```

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

2. Navigate to the project folder

```bash
cd your-repository-name
```

3. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Run the notebook

```bash
jupyter notebook code.ipynb
```

---

## 📌 Conclusion

This project demonstrates a **complete machine learning workflow for binary classification**, including:

* Data preprocessing
* Feature scaling
* Model training
* Performance evaluation
* Decision boundary visualization

Both **Decision Tree** and **Logistic Regression** models are used to analyze and classify the dataset.

---

## 👩‍💻 Author

**Anamika A**
MSc Computer Science & Data Analytics
Digital University Kerala
