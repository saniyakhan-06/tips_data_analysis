# 🧾 Tips Data Analysis Report

This project explores the **Tips dataset**, a classic dataset that contains information about restaurant bills, tips, and customer details. The goal is to perform **exploratory data analysis (EDA)** to uncover patterns, relationships, and insights.

---

## 📂 Dataset
The dataset typically includes the following columns:
- **total_bill** – Total bill amount (in USD).
- **tip** – Tip amount given by the customer.
- **sex** – Gender of the customer.
- **smoker** – Whether the customer is a smoker (`Yes`/`No`).
- **day** – Day of the week.
- **time** – Meal type (`Lunch`/`Dinner`).
- **size** – Number of people at the table.
- **tip_percentage** – *Derived column* calculated as:

\[
\text{tip_percentage} = \frac{\text{tip}}{\text{total_bill}} \times 100
\]

---

## 🔍 Analysis Performed
1. **Data Cleaning & Preparation**
   - Checked for missing values.
   - Created a new column `tip_percentage`.

2. **Univariate Analysis**
   - Distribution of `total_bill`, `tip`, and `tip_percentage`.
   - Categorical distributions (e.g., gender, smoker status, day, time).

3. **Bivariate Analysis**
   - Boxplots and barplots to analyze how tips vary with different factors.
   - Scatterplots of `total_bill` vs `tip`.

4. **Correlation Analysis**
   - Computed correlation matrix for numerical variables:
     - `total_bill`, `tip`, `size`, `tip_percentage`.
   - Visualized correlations using a **heatmap**.
   - Printed pairwise correlation values for interpretation.

---

## 📊 Key Visualizations
- Gender & Smoker Distribution (Pie Charts).
- Relationship between **total_bill** and **tip** (Scatterplot).
- Boxplots of **tip_percentage** across days and time.
- Correlation Heatmap of numerical variables.

---

## 📝 Insights
- **Tip increases with total bill**, but not in strict proportion.
- Larger table sizes tend to give higher tips, but the **tip percentage decreases**.
- Meal time (`Lunch` vs `Dinner`) shows differences in tipping patterns.
- Gender and smoker status influence tipping behavior slightly.

---

## ⚙️ Tech Stack
- **Python 3**
- **Pandas** – Data manipulation
- **NumPy** – Numerical computations
- **Matplotlib / Seaborn** – Data visualization

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/tips-analysis.git
   cd tips-analysis
