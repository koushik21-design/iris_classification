# 🌸 Iris Flower Classification using Machine Learning

This is a beginner-friendly Machine Learning project that predicts the **species of an Iris flower** based on four measurable features — sepal length, sepal width, petal length, and petal width — using the classic **Iris dataset** from Scikit-learn.

---

## 🧠 Project Overview

The goal of this project is to build a simple **classification model** that can identify the Iris flower species:
- **Iris Setosa**
- **Iris Versicolor**
- **Iris Virginica**

We use **Logistic Regression** — a basic yet powerful algorithm for multi-class classification.

---

## 📊 Dataset Information

- **Dataset Source:** Built into Scikit-learn (`load_iris()`)
- **Samples:** 150
- **Features:** 4 numerical values per flower
- **Classes:** 3 species of Iris
| Feature | Description | Unit |
|----------|--------------|------|
| Sepal Length | Length of the outer part of the flower | cm |
| Sepal Width | Width of the outer part | cm |
| Petal Length | Length of the inner petal | cm |
| Petal Width | Width of the inner petal | cm |
---
## ⚙️ Tech Stack
- **Language:** Python 🐍  
- **Libraries:**
  - `numpy` – numerical computation
  - `pandas` – data handling
  - `matplotlib` – visualization
  - `scikit-learn` – machine learning
---
## 🚀 How to Run the Project
### Step 1: Clone or Download the Repository
```bash
git clone https://github.com/koushik21-design/iris_classification.git
cd iris_classification
### Step 2: Create Virtual Environment
```bash
python -m venv venv
### Step 3: Activate the Environment
```bash
venv\Scripts\activate
### Step 4: Install Dependencies
```bash
pip install -r requirements.txt
### Step 5: Run the Notebook
```bash
jupyter notebook
### Then open iris_classification.ipynb and run all cells.



##🔍 Model Workflow
a.	Load Dataset — from sklearn.datasets.load_iris
b.	Explore & Visualize Data — using Pandas & Matplotlib
c.	Split Data — into training and testing sets (80/20)
d.	Train Model — using Logistic Regression
e.	Evaluate Accuracy — print classification report & confusion matrix
f.	Predict New Samples — test with custom inputs

##📈 Sample Output
Example Prediction:
Input: [5.1, 3.5, 1.4, 0.2]
Predicted species: Iris-setosa
Model Accuracy: ~96–100%

##📚 Learning Outcomes
By completing this project, you’ll learn:
•	How to load and explore real datasets in Python
•	The basic ML workflow (train/test split, model training, evaluation)
•	How to use Logistic Regression for classification
•	How to visualize feature relationships in data

👨‍💻 Author
YERUVA KOUSHIK REDDY
B.Tech CSE (AI & ML) | R.V.R & J.C College of Engineering, Guntur
📧 [koushikreddyyeruva21@gmail.com]

