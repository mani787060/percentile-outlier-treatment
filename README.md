# Percentile Outlier Treatment in Machine Learning

## 📌 Project Overview

This project demonstrates how to detect and handle outliers using the **Percentile-Based Method**. Instead of relying on statistical measures like standard deviation or IQR, this approach identifies extreme values by defining lower and upper percentile thresholds (such as the 1st and 99th percentiles).

By applying trimming or capping techniques, we can reduce the influence of extreme observations and improve the overall quality of the dataset.

---

## 🎯 Objectives

* Understand percentile-based outlier detection
* Identify extreme values using percentile thresholds
* Apply trimming and capping techniques
* Compare data distributions before and after treatment
* Improve data quality for machine learning models

---

## 📂 Dataset

**Dataset Used:** `weight-height.csv`

The dataset contains height and weight measurements that are used to demonstrate percentile-based outlier detection and treatment techniques.

---

## 📖 Concepts Covered

* Outlier Detection
* Percentile Method
* Trimming
* Capping
* Data Cleaning
* Distribution Analysis

---

## 🛠️ Libraries Used

* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## ⚙️ Implementation Steps

### Data Exploration

* Load and inspect the dataset
* Analyze feature distributions
* Identify potential outliers

### Percentile Calculation

* Calculate lower percentile boundary
* Calculate upper percentile boundary
* Define acceptable value ranges

### Outlier Detection

* Identify observations outside percentile thresholds
* Analyze extreme values

### Outlier Treatment

* Apply Trimming to remove outliers
* Apply Capping to replace extreme values with boundary values

### Result Analysis

* Compare distributions before and after treatment
* Evaluate the impact of outlier handling

---

## 🔍 Key Observations

* Percentile-based detection is simple and intuitive.
* It works well when the acceptable range of data is known.
* Trimming removes extreme observations completely.
* Capping retains all records while limiting the impact of outliers.

---

## ✅ Advantages

* Easy to implement
* Flexible threshold selection
* Suitable for large datasets
* Reduces the influence of extreme values

---


## 💻 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 🏁 Conclusion

Percentile-based outlier treatment is an effective method for identifying and handling extreme observations. By defining percentile thresholds and applying trimming or capping strategies, we can create cleaner datasets that are more suitable for data analysis and machine learning applications.
