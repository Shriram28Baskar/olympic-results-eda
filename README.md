# 🏅 Olympic Results Exploratory Data Analysis (EDA)

## 📖 Project Overview

This project presents a comprehensive Exploratory Data Analysis (EDA) of historical Olympic Games results.

The analysis focuses on understanding athlete participation, medal distribution, country representation, sporting disciplines, and Olympic performance trends across more than a century of Olympic competitions.

The dataset contains over 308,000 athlete records spanning Olympic Games held between 1896 and 2022.

---

## 🎯 Objectives

The primary objectives of this project are:

- Understand the structure of the Olympic Results dataset
- Identify and handle missing values
- Remove duplicate records
- Perform statistical analysis
- Explore athlete participation trends
- Analyze medal distributions
- Study country-wise Olympic participation
- Examine discipline-wise representation
- Discover relationships between Olympic variables
- Assess dataset readiness for machine learning applications

---

## 📂 Dataset Information

**Dataset:** Olympic Results Dataset

### Dataset Characteristics

| Feature | Value |
|----------|---------|
| Records | 308,408 |
| Features | 11 |
| Olympic Period | 1896 – 2022 |
| Countries Represented | 230 |
| Sporting Disciplines | 93 |

### Key Attributes

- Olympic Year
- Olympic Type (Summer/Winter)
- Discipline
- Athlete Information
- Country (NOC)
- Ranking Position
- Medal Status
- Team Information

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📊 Analysis Workflow

### 1. Data Loading & Inspection

- Dataset exploration
- Shape analysis
- Data type inspection
- Summary statistics

### 2. Data Cleaning

- Missing value analysis
- Missing value treatment
- Duplicate record removal
- Data type optimization

### 3. Univariate Analysis

Analysis of individual variables including:

- Olympic Year Distribution
- Athlete Ranking Distribution
- Summer vs Winter Participation
- Medal Distribution
- Discipline Distribution
- Country Representation

### 4. Bivariate & Multivariate Analysis

- Correlation Analysis
- Scatter Plot Analysis
- Ranking vs Medal Relationship
- Summer vs Winter Olympic Comparisons

### 5. Model Readiness Assessment

Evaluation of additional preprocessing steps required before machine learning implementation.

---

## 📈 Key Findings

### 🥇 Olympic Participation

- The dataset contains over 308,000 athlete records.
- Most athlete records belong to Olympic Games conducted after 1950.
- Summer Olympics account for approximately 79% of all athlete records.

### 🏃 Sporting Disciplines

- Athletics is the most represented discipline.
- Artistic Gymnastics and Swimming are among the most frequently occurring sports.

### 🌍 Country Participation

- The United States (USA) has the highest athlete participation.
- France and Great Britain follow among the most represented nations.

### 🏅 Medal Analysis

- Approximately 86% of athlete records correspond to participants who did not win a medal.
- Gold, Silver, and Bronze medals are relatively balanced among medal-winning athletes.

### 📊 Performance Insights

- A strong relationship exists between athlete ranking and medal outcomes.
- Medal winners are concentrated within the highest-ranking positions.
- Athlete rankings show little relationship with Olympic year.

---

## 🔍 Data Cleaning Summary

The following preprocessing steps were performed:

- Missing values handled appropriately
- Medal null values replaced with **"No Medal"**
- Team null values replaced with **"Individual"**
- Numerical missing values imputed using median values
- Duplicate records removed
- Categorical variables optimized using category data types

---

## 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/your-username/Olympic-Results-EDA.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### Open Notebook

```bash
jupyter notebook
```

Open:

```text
Olympic_Results_EDA.ipynb
```

and run all cells.

---

## 📁 Repository Structure

```text
Olympic-Results-EDA/
│
├── Olympic_Results_EDA.ipynb
├── results.csv
└── README.md
```

---

## 🔮 Future Improvements

Potential enhancements include:

- Predictive modeling using Olympic performance data
- Medal prediction models
- Interactive dashboards using Plotly or Streamlit
- Time-series analysis of Olympic participation
- Advanced feature engineering

---

## 👨‍💻 Author

**Shriram Baskaran**

Computer Science Student | AI & Machine Learning Enthusiast

GitHub: https://github.com/Shriram28Baskar

---

## ⭐ Project Status

✅ Completed

This project successfully demonstrates a complete Exploratory Data Analysis workflow including data inspection, cleaning, visualization, statistical interpretation, and insight generation using Python.
