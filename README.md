# Percentile-Based Outlier Treatment in Machine Learning

A practical Python project demonstrating how to identify and handle outliers using percentile-based statistical techniques, with trimming and capping methods.

## 📌 Project Overview

Outliers are observations that differ significantly from the majority of values in a dataset. They can affect statistical analysis, distort feature distributions, and influence the performance of certain machine learning algorithms.

This project demonstrates **Percentile-Based Outlier Treatment**, a simple statistical approach that identifies extreme observations using selected lower and upper percentile boundaries.

For example, the 1st and 99th percentiles can be used to define an acceptable range for a numerical feature. Values outside this range can then be handled using two common techniques:

- **Trimming:** Removes observations that fall outside the selected percentile boundaries.
- **Capping:** Replaces extreme values with the corresponding lower or upper percentile boundary.

The project uses the `weight-height.csv` dataset to demonstrate the concepts and examine how outlier treatment affects data distributions.

## 🎯 Project Objectives

- Understand the concept of outliers and their impact on datasets.
- Learn percentile-based outlier detection.
- Calculate lower and upper percentile thresholds.
- Identify observations outside the defined boundaries.
- Implement trimming and capping techniques.
- Compare data distributions before and after treatment.
- Understand when percentile-based treatment can be useful in data preprocessing.

## 📂 Dataset

**Dataset:** `weight-height.csv`

The dataset contains height and weight measurements and is used to demonstrate outlier detection and treatment on numerical features.

Before applying any treatment, it is important to explore the dataset, understand its feature distributions, and identify potentially extreme observations.

## 📖 Concepts Covered

### 1. Outlier Detection

Outliers are unusually high or low observations compared with the general distribution of a feature.

They may occur because of:
- Measurement errors.
- Data entry mistakes.
- Natural variations.
- Rare but valid observations.

### 2. Percentile-Based Detection

A percentile represents the value below which a specified percentage of observations falls.

For example:
- 1st percentile: Approximately 1% of observations fall below this value.
- 99th percentile: Approximately 99% of observations fall below this value.

The lower and upper percentile values can be used as boundaries for identifying extreme observations.

### 3. Trimming

Trimming removes observations that fall outside the selected percentile boundaries.

**Advantages:**
- Removes extreme observations.
- Can reduce the influence of unusually large or small values.

**Limitation:**
- Reduces the number of available observations and may remove valid data.

### 4. Capping

Capping replaces values outside the selected boundaries with the corresponding percentile threshold.

**Advantages:**
- Retains the original number of observations.
- Limits the influence of extreme values.

**Limitation:**
- Multiple observations may receive the same boundary value, changing the feature distribution.

## ⚙️ Project Workflow

### Step 1: Data Loading and Exploration
- Import the required Python libraries.
- Load the `weight-height.csv` dataset.
- Inspect the dataset structure and numerical features.
- Explore feature distributions.

### Step 2: Visualize Feature Distributions
- Use histograms to understand the distribution of numerical features.
- Use boxplots to visually inspect potential outliers.
- Identify features that may require treatment.

### Step 3: Calculate Percentile Boundaries

Calculate the selected lower and upper percentile values for the numerical feature.

For example, using the 1st and 99th percentiles:

\[
L = P_1(X)
\]

\[
U = P_{99}(X)
\]

Where:
- \(L\) represents the lower boundary.
- \(U\) represents the upper boundary.
- \(P_1\) and \(P_{99}\) represent the 1st and 99th percentiles.

The selected percentile levels should depend on the dataset and the problem being addressed.

### Step 4: Identify Outliers

Values outside the calculated boundaries are considered potential outliers:

\[
X < L \quad \text{or} \quad X > U
\]

These observations are selected for further treatment.

### Step 5: Apply Trimming

Remove observations that fall below the lower boundary or above the upper boundary.

This approach excludes extreme observations from the resulting dataset.

### Step 6: Apply Capping

Replace values outside the boundaries with the nearest threshold:

\[
X_{\text{capped}} =
\begin{cases}
L, & X < L \\
U, & X > U \\
X, & L \leq X \leq U
\end{cases}
\]

This retains all observations while limiting extreme values.

### Step 7: Compare Results

Compare the original and treated data to understand the effect of each method.

Possible comparisons include:
- Feature distributions.
- Boxplots before and after treatment.
- Number of observations retained after trimming.
- Changes in minimum and maximum values.

## 📊 Techniques Compared

| Aspect | Trimming | Capping |
|---|---|---|
| Outlier handling | Removes extreme observations | Replaces extreme values |
| Number of records | May decrease | Remains unchanged |
| Data retention | Lower | Higher |
| Extreme values | Excluded | Limited to boundaries |
| Main consideration | Potential information loss | Changes to the distribution |

## 🔍 Key Learnings

- Percentiles provide a straightforward way to define acceptable numerical ranges.
- Percentile-based detection is flexible because the threshold levels can be selected according to the dataset.
- Trimming removes extreme observations but can lead to information loss.
- Capping preserves records while restricting extreme values.
- The impact of outlier treatment should be evaluated through statistical summaries and visualizations.
- Not every extreme observation is an error; domain knowledge is important before removing or modifying data.

## ⚖️ Advantages and Limitations

### Advantages
- Simple and easy to understand.
- Straightforward implementation using NumPy and Pandas.
- Flexible percentile threshold selection.
- Can be applied to different numerical features.
- Supports both trimming and capping strategies.

### Limitations
- Selecting percentile thresholds requires judgment.
- Trimming can remove useful information.
- Capping can alter the original distribution.
- Extreme but valid observations may be incorrectly treated as outliers.
- Percentile-based treatment may not be suitable for every dataset or feature distribution.

## 🛠️ Technologies and Libraries

- **Python** – Core programming language.
- **Pandas** – Data loading and manipulation.
- **NumPy** – Numerical operations and percentile calculations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.

## 🚀 Getting Started

### Prerequisites

Install Python and the required libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

### Clone the Repository

```bash
git clone https://github.com/mani787060/percentile-outlier-treatment.git
```

### Navigate to the Project

```bash
cd percentile-outlier-treatment
```

### Run the Notebook

Open the project notebook or Python file in Jupyter Notebook, JupyterLab, or an appropriate Python environment.

Ensure that `weight-height.csv` is available at the dataset path expected by the code.

## 📁 Project Structure

```text
percentile-outlier-treatment/
│
├── weight-height.csv
├── percentile-outlier-treatment.py
└── README.md
```

*Note: Update the notebook filename and project structure above to match the actual files in the repository.*

## 🏁 Conclusion

This project demonstrates how percentile-based methods can be used to detect and handle extreme observations during data preprocessing.

By calculating percentile boundaries and applying trimming or capping, we can explore different ways of managing outliers while understanding their effects on the dataset.

The project provides practical exposure to an important data preprocessing concept used in exploratory data analysis and machine learning workflows.

---

**Author:** Mani Ratan

**GitHub:** [mani787060](https://github.com/mani787060)
