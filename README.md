# 🏦 Bank Marketing Data Analysis & Preprocessing

## 📌 Project Overview

This project presents an end-to-end data analysis and preprocessing pipeline using the **Bank Marketing Dataset** from the UCI Machine Learning Repository. The objective is to prepare the dataset for Machine Learning by performing comprehensive data cleaning, exploratory data analysis (EDA), feature engineering, encoding, and feature scaling.

The dataset contains information related to direct marketing campaigns of a Portuguese banking institution, where the goal is to predict whether a client will subscribe to a term deposit.

---

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA) to uncover patterns and insights.
- Engineer meaningful features to improve model performance.
- Encode categorical variables for machine learning algorithms.
- Scale numerical features for better model efficiency.
- Prepare the dataset for machine learning model development.

---

## 📂 Dataset Information

- **Dataset:** Bank Marketing Dataset
- **Source:** UCI Machine Learning Repository
- **Link:** https://archive.ics.uci.edu/dataset/222/bank+marketing

---

## 🛠️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Project Workflow

### 1️⃣ Data Collection
- Downloaded the dataset from the UCI Machine Learning Repository.
- Loaded the dataset into a Pandas DataFrame.

### 2️⃣ Data Understanding
- Examined dataset dimensions.
- Inspected data types.
- Checked summary statistics.
- Explored categorical and numerical features.

### 3️⃣ Data Preprocessing
- Checked for missing values.
- Handled inconsistent data.
- Removed duplicate records.
- Identified and treated outliers.

### 4️⃣ Exploratory Data Analysis (EDA)
- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Correlation Analysis
- Distribution Analysis

### 5️⃣ Feature Engineering
Created and transformed features to enhance predictive performance, including:

- `previously_contacted`
- `age_group`
- `high_campaign_contact`
- `long_call`
- `economic_condition`
- `has_any_loan`
- `education_level`

### 6️⃣ Feature Encoding
Applied encoding techniques such as:

- One-Hot Encoding
- Label Encoding

### 7️⃣ Feature Scaling
Implemented feature scaling techniques:

- StandardScaler
- MinMaxScaler

### 8️⃣ Data Splitting
- Split the dataset into training and testing sets.

---

## 📈 Key Insights

- Customer demographics significantly influence subscription decisions.
- Previous campaign outcomes play a crucial role in predicting customer responses.
- Economic indicators strongly impact customer behavior.
- Feature engineering improved the interpretability and predictive potential of the dataset.

---

## 📁 Repository Structure

```text
Bank-Marketing/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Bank_Marketing_Analysis.ipynb
│
├── images/
│   └── visualizations/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/m-zohaib-khan/-Bank-Marketing.git
```

### Navigate to the Project Directory

```bash
cd -Bank-Marketing
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## 📦 Required Libraries

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

## 👨‍💻 Author

**Muhammad Zohaib Khan**

- LinkedIn: www.linkedin.com/in/muhammad-zohaib-khan-8417a92a7

---

## ⭐ Support

If you found this project helpful, please consider giving it a **star ⭐** on GitHub.

---

## 📜 License

This project is licensed under the MIT License.
