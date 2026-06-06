# Confidence Interval Analysis using Python

## 📖 Overview

This project demonstrates the calculation and interpretation of **Confidence Intervals** using Python. Confidence intervals are an essential statistical tool used to estimate population parameters based on sample data and quantify uncertainty in estimates.

The notebook applies the **Student's t-distribution** to construct confidence intervals when the population standard deviation is unknown. Several practical examples are included to illustrate real-world applications of statistical inference.

---

## 🎯 Objectives

- Understand the concept of confidence intervals.
- Calculate sample mean and sample standard deviation.
- Determine critical values using the Student's t-distribution.
- Compute margin of error.
- Construct confidence intervals for various datasets.
- Apply statistical techniques to real-world problems.

---

## 🛠️ Technologies Used

- Python
- NumPy
- SciPy
- Jupyter Notebook

```

## 📊 Statistical Methodology

For each dataset, the following steps are performed:

### 1. Calculate Sample Mean

\[
\bar{x} = \frac{\sum x_i}{n}
\]

### 2. Calculate Sample Standard Deviation

\[
s = \sqrt{\frac{\sum (x_i - \bar{x})^2}{n-1}}
\]

### 3. Determine Degrees of Freedom

\[
df = n - 1
\]

### 4. Obtain Critical t-Score

The critical value is obtained from the Student's t-distribution based on the selected confidence level and degrees of freedom.

### 5. Calculate Margin of Error

\[
ME = t \times \frac{s}{\sqrt{n}}
\]

### 6. Construct Confidence Interval

\[
CI = \bar{x} \pm ME
\]

---

## 📚 Datasets Included

### 🔋 Battery Life Evaluation
Estimate the average battery life of a product using sample observations.

### ⚙️ Machine Downtime Analysis
Analyze machine downtime data to estimate the true average downtime.

### 📏 Quality Control Measurements
Evaluate manufacturing quality through confidence interval estimation.

### 🎓 Student Exam Scores
Estimate the average student performance from sampled scores.

### 🚚 Delivery Time Analysis
Analyze delivery durations and estimate expected delivery time ranges.

---

## 💡 Example Output

```text
Mean = 11.985
Margin of Error = 0.1367

95% Confidence Interval:
(11.8483, 12.1217)
```

This result indicates that we are 95% confident that the true population mean lies within the calculated interval.

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/shreya975/Confidence-Interval.git
cd Confidence-Interval
```

Install the required libraries:

```bash
pip install numpy scipy jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
CI.ipynb
```

---

## 📈 Learning Outcomes

By completing this project, you will gain an understanding of:

- Inferential Statistics
- Confidence Intervals
- Student's t-Distribution
- Margin of Error
- Statistical Decision Making
- Data Analysis using Python

---

## 🔮 Future Enhancements

- Add confidence interval visualizations using Matplotlib.
- Compare t-distribution and z-distribution approaches.
- Support customizable confidence levels.
- Create an interactive confidence interval calculator.
- Develop a Streamlit web application for statistical analysis.

---

## 👩‍💻 Author

**Shreya Mahajan**

---
