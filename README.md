# 💼 Employee Salary Prediction

A Machine Learning project that predicts whether an employee earns **>50K or ≤50K** per year based on demographic and employment features. Built using Python, Scikit-learn, and deployed with a Streamlit web application.

---

## 📌 Project Overview

This project uses the **UCI Adult Census Income dataset** to classify employee salary ranges. It covers the complete ML pipeline — from data cleaning and preprocessing to model training, evaluation, and deployment.

---

## 🎯 Objective

> Predict whether an individual's annual income exceeds $50,000 based on features like age, education, occupation, hours worked per week, and more.

---

## 🗂️ Dataset

- **Source:** UCI Adult Census Income Dataset (`adult.csv`)
- **Records:** ~48,000 entries
- **Target Variable:** `income` → `>50K` or `≤50K`

### Features Used:
| Feature | Description |
|---|---|
| `age` | Age of the individual |
| `workclass` | Employment type (Private, Govt, etc.) |
| `educational-num` | Years of education |
| `marital-status` | Marital status |
| `occupation` | Type of job |
| `relationship` | Relationship status |
| `race` | Race of the individual |
| `gender` | Gender |
| `capital-gain` | Capital gains |
| `hours-per-week` | Weekly working hours |

---

## 🔧 Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation |
| Matplotlib | Data visualization |
| Scikit-learn | ML model building |
| Joblib | Model saving/loading |
| Streamlit | Web app deployment |

---

## 🚀 ML Pipeline

### 1. 🧹 Data Cleaning
- Handled missing values (replaced `?` with `Others`)
- Removed irrelevant categories (`Without-pay`, `Never-worked`)
- Dropped redundant features (`education` column)

### 2. 📊 Exploratory Data Analysis (EDA)
- Visualized outliers using **Boxplots**
- Removed outliers in `age` (kept 17–75), `educational-num` (kept 5–16)

### 3. ⚙️ Data Preprocessing
- Applied **Label Encoding** on categorical features
- Applied **Standard Scaling** for numerical features

### 4. 🤖 Models Trained & Compared

| Model | Description |
|---|---|
| Logistic Regression | Baseline linear classifier |
| Random Forest | Ensemble tree-based model |
| Gradient Boosting | Boosting-based ensemble model |
| K-Nearest Neighbors | Distance-based classifier |
| Support Vector Machine | Margin-based classifier |

- Best model saved using `joblib` as `best_model.pkl`

### 5. 📈 Model Evaluation
- Metrics: **Accuracy Score**, **Classification Report**
- Compared all models using a bar chart visualization

### 6. 🌐 Streamlit Web App
- Interactive UI to input employee details
- Predicts salary class in real time

---

## 📁 Project Structure
---

## ▶️ How to Run

### 1. Clone the repository
### 2. Install dependencies
### 3. Run the Jupyter Notebook
### 4. Launch the Streamlit App
---

## 📊 Results

- Multiple ML models trained and evaluated
- Best model selected based on highest accuracy
- Deployed as an interactive **Streamlit web application**

---

## 🙋‍♀️ Author

**Shruthi Thammi**
- 🐙 GitHub: [Shruthi-1005](https://github.com/Shruthi-1005)
- 💼 Open to full-time opportunities in Data Science / Machine Learning

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
