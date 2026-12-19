# 🚖 Cab Industry Investment Analysis

## 📌 Project Overview

This project analyzes the performance of two major cab companies, **Pink Cab and Yellow Cab**, to identify which company offers a better investment opportunity.

Using Python-based data analysis, exploratory data analysis (EDA), data visualization, and statistical hypothesis testing, this project evaluates business performance through revenue, profit, customer trips, and profitability metrics.

The primary objective is to provide data-driven insights that can help investors make informed investment decisions.

## 🎯 Business Problem

A company is planning to invest in the cab industry but needs to determine which cab company offers better financial performance and investment potential.

The analysis focuses on answering the following questions:

- Which company generates higher revenue?
- Which company has higher profitability?
- Which company has better profit margins?
- Which company generates higher average profit per trip?
- Is the difference in profitability statistically significant?
- Which company should be recommended for investment?

## 🛠️ Technologies & Tools Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical computations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- SciPy – Statistical hypothesis testing
- Jupyter Notebook – Development environment

## 📊 Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Data Integration and Merging
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Revenue and Profitability Analysis
7. Comparative Analysis of Cab Companies
8. Data Visualization
9. Statistical Hypothesis Testing
10. Business Insights and Investment Recommendation

## 🔍 Exploratory Data Analysis

The analysis explores different business performance indicators:

- Customer trip distribution
- Revenue comparison
- Profit comparison
- Profit margin analysis
- Average profit per trip
- Company-wise performance comparison

## 📈 Key Business Findings

The analysis produced the following results:

| Performance Metric | Pink Cab | Yellow Cab |
|---|---:|---:|
| Total Trips | 454 | 1,544 |
| Revenue | $155,500.91 | $847,382.31 |
| Total Profit | $43,626.50 | $378,956.37 |
| Profit Margin | 28.06% | 44.72% |
| Average Profit per Trip | $96.09 | $245.44 |

### Major Insights

**1. Revenue Performance**

Yellow Cab generated significantly higher revenue compared to Pink Cab.

**2. Profitability**

Yellow Cab demonstrated stronger overall profitability, generating substantially more profit.

**3. Profit Margin**

Yellow Cab achieved a profit margin of 44.72%, compared to 28.06% for Pink Cab.

**4. Average Profit per Trip**

Yellow Cab generated approximately $245.44 profit per trip, while Pink Cab generated $96.09.

**5. Overall Business Performance**

Based on the analyzed metrics, Yellow Cab demonstrated stronger financial performance.

## 🧪 Statistical Hypothesis Testing

A Welch's Independent Two-Sample T-Test was performed to evaluate whether the difference in average profitability between the two companies was statistically significant.

### Hypotheses

- **Null Hypothesis (H₀):** There is no significant difference in the average profitability of Pink Cab and Yellow Cab.
- **Alternative Hypothesis (H₁):** There is a significant difference in the average profitability of Pink Cab and Yellow Cab.

### Test Results

- T-Statistic: -20.96336
- P-Value: 3.70694e-83
- Significance Level: 0.05

### Conclusion

Since the p-value is significantly smaller than 0.05, the null hypothesis is rejected.

The results provide strong statistical evidence of a difference in average profitability between the two companies.

## 💡 Investment Recommendation

Based on the financial performance indicators and statistical analysis, **Yellow Cab emerges as the stronger investment candidate** in this dataset.

It demonstrates:

- Higher revenue generation
- Higher total profit
- Better profit margins
- Higher average profit per trip

Therefore, Yellow Cab is recommended as the preferred investment opportunity based on the analyzed data.

However, investment decisions should also consider market conditions, operational costs, customer retention, competition, and long-term business sustainability.

## ⚙️ Installation and Setup

Clone the repository:

```bash
git clone https://github.com/Sahithi136/Cab-Industry-Investment-Analysis.git
```

Navigate to the project directory:

```bash
cd Cab-Industry-Investment-Analysis
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## 📁 Project Structure

The repository contains:

- Jupyter Notebook – Complete data analysis and statistical testing.
- CSV Datasets – Data used for the analysis.
- Visualizations – Graphical representations of business insights.
- README.md – Project documentation.

## ⚠️ Data Limitations

The available dataset contains incomplete information for 440 Yellow Cab transactions.

This limitation should be considered when interpreting the results and making investment decisions.

The findings represent the analyzed dataset and should not be treated as a guarantee of future business performance.

## 👩‍💻 Author

**Sahithi Nancharla**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: [Sahithi136](https://github.com/Sahithi136)

---

⭐ If you find this project interesting, consider giving the repository a star!