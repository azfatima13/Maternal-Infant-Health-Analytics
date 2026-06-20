# Maternal & Infant Health Analytics

## Project Overview

This project analyzes over **3.5 million U.S. birth records** from the CDC National Vital Statistics System (Natality Data) to explore how maternal health factors influence infant birth outcomes.

The goal is to identify patterns between maternal factors such as gestational diabetes, prenatal care, and smoking behaviors and infant birth weight.

---

## Dataset

**Source:** CDC National Center for Health Statistics (NCHS) - Natality Data

Dataset includes birth records from the United States with information about:

* Maternal age
* Prenatal visits
* Smoking before pregnancy
* Gestational diabetes
* Pregnancy length
* Infant birth weight

---

## Tools & Technologies

* Python
* Pandas
* Jupyter Notebook
* Matplotlib
* Data Cleaning
* Exploratory Data Analysis

---

## Data Cleaning Process

The raw CDC dataset required preprocessing because it was provided in a fixed-width text format.

Steps performed:

* Extracted relevant maternal and infant health variables
* Converted raw fields into readable columns
* Removed unknown and missing CDC-coded values
* Converted numeric variables into correct data types
* Created a cleaned dataset containing 3.5M+ usable birth records

---

## Analysis Questions

### 1. Does gestational diabetes affect infant birth weight?

Compared average birth weight between mothers with and without gestational diabetes.

Finding:

* Mothers with and without gestational diabetes showed differences in average infant birth weight.

---

### 2. Does prenatal care relate to infant birth outcomes?

Analyzed the relationship between number of prenatal visits and average birth weight.

Finding:

* Higher prenatal visit counts were associated with higher average birth weight.

---

### 3. Does smoking before pregnancy impact infant birth weight?

Analyzed cigarette use before pregnancy and compared infant birth outcomes.

Finding:

* Smoking behavior showed differences in infant birth weight outcomes.

---

## Visualizations

Created visualizations showing:

* Prenatal visits vs infant birth weight
* Gestational diabetes vs infant birth weight
* Smoking behavior vs infant birth weight

---

## Key Findings

1. Gestational diabetes showed differences in average infant birth weight.
2. Higher prenatal visit counts were associated with higher average birth weight.
3. Smoking before pregnancy showed differences in infant birth outcomes.

---

## Project Structure

```
Maternal-Infant-Health-Analytics

├── data
│   ├── clean_birth_data.csv
│   ├── prenatal_birthweight.png
│   ├── diabetes_birthweight.png
│   └── smoking_birthweight.png
│
├── notebooks
│   └── 01_data_cleaning.ipynb
│
└── README.md
```

---

## Future Improvements

* Build an interactive healthcare dashboard using Power BI/Tableau
* Add demographic and geographic analysis
* Explore additional maternal health risk factors
