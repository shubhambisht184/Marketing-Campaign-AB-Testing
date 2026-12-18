# Marketing-Campaign-Analysis

# 📊 Marketing Campaign Performance Analysis | Python

![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple)
![Project](https://img.shields.io/badge/Project-Completed-success)
![Domain](https://img.shields.io/badge/Domain-Marketing%20Analytics-blue)

## 📌 1. Project Overview

The **Marketing Campaign Performance Analysis** project compares two digital advertising campaigns — Facebook Ads and AdWords — using daily campaign data from 2019.

The objective is to evaluate campaign performance in terms of clicks, conversions, and advertising costs. Using Python, statistical analysis, and data visualization, the project explores which platform generated more conversions and how effectively clicks translated into conversions.

The analysis converts campaign data into meaningful insights that can help marketing teams evaluate channel performance and make informed advertising decisions.

> **Project scope:** This is a comparative campaign analysis using statistical testing. It is not a randomized A/B test, as the dataset does not document randomized assignment of users to control and treatment groups.

## 📊 2. Analysis & Visualization Preview

### 1. Distribution of Facebook Ad Clicks and Conversions

<p align="center">
  <img src="./Visualizations/facebook_clicks_conversions_distribution.png" width="90%" alt="Facebook ad clicks and conversions distribution"/>
</p>

### 2. Distribution of AdWords Ad Clicks and Conversions

<p align="center">
  <img src="./Visualizations/adwords_clicks_conversions_distribution.png" width="90%" alt="AdWords ad clicks and conversions distribution"/>
</p>

### 3. Daily Conversion Category Comparison

<p align="center">
  <img src="./Visualizations/conversion_category_comparison.png" width="90%" alt="Daily conversion category comparison for Facebook and AdWords"/>
</p>

### 4. Relationship Between Clicks and Conversions

<p align="center">
  <img src="./Visualizations/clicks_vs_conversions_by_platform.png" width="90%" alt="Clicks versus conversions for Facebook and AdWords"/>
</p>

### 5. Facebook Clicks vs. Predicted Conversions – Linear Regression

<p align="center">
  <img src="./Visualizations/facebook_regression_fit.png" width="90%" alt="Facebook clicks and conversions linear regression"/>
</p>

### 6. Weekly Facebook Conversions

<p align="center">
  <img src="./Visualizations/weekly_facebook_conversions.png" width="90%" alt="Weekly Facebook conversions"/>
</p>

### 7. Monthly Facebook Conversions

<p align="center">
  <img src="./Visualizations/monthly_facebook_conversions.png" width="90%" alt="Monthly Facebook conversions"/>
</p>

### 8. Monthly Cost per Facebook Conversion

<p align="center">
  <img src="./Visualizations/monthly_cost_per_facebook_conversion.png" width="90%" alt="Monthly cost per Facebook conversion"/>
</p>

## ❗ 3. Problem Statement

A marketing agency wants to maximize the return on investment (ROI) of its clients' advertising campaigns. The agency has run campaigns on Facebook and AdWords and needs to understand which platform performs better in generating clicks and conversions while managing advertising costs.

**Problem:** How can campaign data be analyzed to compare Facebook Ads and AdWords, identify the stronger conversion channel, and support more effective advertising decisions?

The analysis focuses on the following questions:

- Which advertising platform generates more conversions?
- How frequently does each platform achieve high-conversion days?
- Is there a relationship between ad clicks and conversions?
- Is the difference in average conversions statistically significant?
- Can Facebook conversions be estimated from the number of clicks?
- How do Facebook conversions and cost per conversion vary over time?

## 🎯 4. Project Objectives

The primary objectives of this project are:

1. Understand and prepare the marketing campaign dataset.
2. Compare clicks and conversions across Facebook and AdWords.
3. Analyze the distribution of daily clicks and conversions.
4. Categorize days based on conversion volumes.
5. Measure the relationship between clicks and conversions.
6. Perform statistical hypothesis testing to compare average conversions.
7. Build a linear regression model to estimate Facebook conversions.
8. Analyze weekly and monthly Facebook conversion trends.
9. Evaluate monthly Facebook cost per conversion.
10. Derive actionable insights to support campaign optimization.

## 💼 5. Business Requirements

| Business Requirement | Analytical Purpose |
|---|---|
| Campaign Performance | Compare clicks and conversions across platforms |
| Conversion Analysis | Identify the platform generating more conversions |
| Conversion Category Analysis | Compare the frequency of low- and high-conversion days |
| Click-to-Conversion Relationship | Understand how clicks relate to conversions |
| Statistical Testing | Evaluate whether the difference in average conversions is statistically significant |
| Predictive Analysis | Estimate Facebook conversions from ad clicks |
| Weekly Trend Analysis | Identify weekday conversion patterns |
| Monthly Trend Analysis | Monitor monthly conversion performance |
| Cost Efficiency | Track monthly cost per Facebook conversion |

## 📂 6. Dataset Description

The dataset contains **365 daily records** covering the period from **January 1, 2019, to December 31, 2019**. It includes campaign performance metrics for Facebook Ads and AdWords.

**Dataset Source:** `marketing_campaign.csv`

### Dataset Attributes

The notebook works with the following campaign metrics:

| Attribute | Description |
|---|---|
| Date | Date corresponding to the daily campaign record |
| Facebook Ad Views | Number of times Facebook ads were viewed |
| Facebook Ad Clicks | Number of clicks received by Facebook ads |
| Facebook Ad Conversions | Number of conversions from Facebook ads |
| Cost per Facebook Ad | Facebook advertising cost |
| Facebook Click-Through Rate | Ratio of Facebook ad clicks to views |
| Facebook Conversion Rate | Ratio of Facebook conversions to clicks |
| Facebook Cost per Click | Facebook advertising cost per click |
| AdWords Ad Views | Number of times AdWords ads were viewed |
| AdWords Ad Clicks | Number of clicks received by AdWords ads |
| AdWords Ad Conversions | Number of conversions from AdWords ads |
| Cost per AdWords Ad | AdWords advertising cost |
| AdWords Click-Through Rate | Ratio of AdWords clicks to views |
| AdWords Conversion Rate | Ratio of AdWords conversions to clicks |
| AdWords Cost per Click | AdWords advertising cost per click |

## 🛠️ 7. Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis and statistical computing |
| Pandas | Data loading, cleaning, and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts and visual exploration |
| SciPy | Statistical hypothesis testing |
| Scikit-learn | Linear regression and model evaluation |
| Statsmodels | Time-series and statistical analysis |
| Jupyter Notebook | Interactive analysis environment |

### Technical Skills

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Analysis
- Hypothesis Testing
- Correlation Analysis
- Linear Regression
- Time-Based Trend Analysis
- Business Insight Generation

## 🔄 8. Project Workflow

The project follows a structured data analytics workflow:

**Step 1: Data Collection**
- Loaded the marketing campaign dataset using Pandas.
- Reviewed the dataset structure and available campaign metrics.

**Step 2: Data Understanding**
- Inspected the first records, data types, and descriptive statistics.
- Converted the `Date` column into datetime format.

**Step 3: Exploratory Data Analysis**
- Examined the distributions of clicks and conversions.
- Compared Facebook and AdWords campaign performance.
- Grouped daily conversions into conversion categories.

**Step 4: Correlation Analysis**
- Created scatter plots to explore clicks versus conversions.
- Calculated correlation coefficients for both platforms.

**Step 5: Hypothesis Testing**
- Formulated null and alternative hypotheses.
- Compared average conversions using an independent-samples Welch t-test.
- Interpreted the test statistic and p-value.

**Step 6: Regression Analysis**
- Used Facebook ad clicks as the independent variable.
- Used Facebook ad conversions as the dependent variable.
- Trained and evaluated a linear regression model.

**Step 7: Time-Based Analysis**
- Analyzed Facebook conversions by weekday and month.
- Calculated monthly cost per Facebook conversion.
- Performed a cointegration test on Facebook advertising cost and conversions.

**Step 8: Business Insights**
- Summarized campaign performance differences.
- Identified conversion and cost trends.
- Developed recommendations based on the analysis.

## 📊 9. Statistical Analysis & Hypothesis Testing

The project investigates whether Facebook advertising generates a greater average number of conversions than AdWords.

**Null Hypothesis (H₀):** The mean number of Facebook conversions is less than or equal to the mean number of AdWords conversions.

\[
H_0: \mu_{Facebook} \leq \mu_{AdWords}
\]

**Alternative Hypothesis (H₁):** The mean number of Facebook conversions is greater than the mean number of AdWords conversions.

\[
H_1: \mu_{Facebook} > \mu_{AdWords}
\]

### Test Results

The notebook reports the following results:

| Metric | Facebook Ads | AdWords |
|---|---:|---:|
| Mean Daily Conversions | 11.74 | 5.98 |

| Statistical Measure | Result |
|---|---:|
| T-statistic | 32.88 |
| P-value | 9.35 × 10⁻¹³⁴ |
| Significance Level | 0.05 |

**Interpretation:** The reported p-value is substantially below 0.05, providing strong evidence of a difference in average conversions, with Facebook having the higher sample mean.

*Note: The notebook uses `scipy.stats.ttest_ind` with `equal_var=False`, which performs a two-sided Welch independent-samples t-test. The written alternative hypothesis is directional; a one-sided test would need to be specified explicitly if that is the intended test.*

## 📈 10. Correlation Analysis

The relationship between clicks and conversions is evaluated separately for Facebook and AdWords.

| Advertising Platform | Correlation Coefficient | Interpretation |
|---|---:|---|
| Facebook | 0.87 | Strong positive correlation |
| AdWords | 0.45 | Moderate positive correlation |

### Key Observations

- Facebook has a stronger positive relationship between clicks and conversions in this dataset.
- AdWords also shows a positive relationship, but it is weaker than Facebook's.
- Correlation indicates association and does not prove that additional clicks cause additional conversions.

## 🤖 11. Regression Analysis

A linear regression model is developed to estimate Facebook ad conversions based on Facebook ad clicks.

**Independent Variable (X):** Facebook Ad Clicks

**Dependent Variable (Y):** Facebook Ad Conversions

### Model Evaluation

| Evaluation Metric | Result |
|---|---:|
| R² Score | 76.35% |

The notebook reports an R² score of **76.35%**, meaning the fitted linear model explains approximately 76.35% of the variation in Facebook conversions in the analyzed data.

The model can be used to explore expected conversion levels for different click volumes. Its predictions should be treated as estimates, not guaranteed outcomes.

## 📅 12. Time-Based Campaign Analysis

### Weekly Conversion Analysis

- Facebook conversions are grouped by weekday.
- The notebook's observations identify Monday and Tuesday as having relatively high conversion totals.
- Weekday patterns can help guide further investigation into campaign scheduling.

### Monthly Conversion Analysis

- Facebook conversions are aggregated by month.
- The notebook describes an overall upward trajectory with fluctuations across several months.
- Monthly comparisons can help identify periods that may require additional campaign review.

### Monthly Cost per Conversion

The project calculates monthly cost per Facebook conversion as:

\[
\text{Cost per Conversion} =
\frac{\text{Total Monthly Facebook Ad Cost}}
{\text{Total Monthly Facebook Conversions}}
\]

- The notebook identifies May and November as months with comparatively lower cost per conversion.
- February is identified as having a comparatively higher cost per conversion.
- These patterns can support further budget and campaign-efficiency analysis.

## 🔍 13. Key Findings

Based on the analysis documented in the notebook:

1. Facebook recorded a higher mean daily conversion count (**11.74**) than AdWords (**5.98**).
2. The Welch independent-samples t-test reported a very small p-value (**9.35 × 10⁻¹³⁴**).
3. Facebook clicks had a stronger correlation with conversions (**0.87**) than AdWords clicks (**0.45**).
4. The Facebook linear regression model achieved an R² score of **76.35%**.
5. Monday and Tuesday were identified as relatively strong weekdays for Facebook conversions.
6. May and November showed comparatively lower monthly Facebook cost per conversion, while February showed a higher value.
7. The cointegration test in the notebook was used to investigate a possible long-term relationship between Facebook advertising cost and conversions.

## 💡 14. Business Recommendations

Based on the findings, the following actions can be considered:

1. **Review Channel Allocation:** Evaluate Facebook's higher average conversion performance when planning campaign budgets.
2. **Optimize AdWords Campaigns:** Investigate targeting, audience, and creative strategies to improve conversion performance.
3. **Monitor Click Quality:** Review the relationship between clicks and conversions rather than focusing on clicks alone.
4. **Use Conversion Forecasts Carefully:** Apply the regression model as an exploratory planning aid and validate it on unseen data before operational use.
5. **Plan Around Monthly Trends:** Investigate why cost per conversion varied across months before making seasonal budget changes.
6. **Continue Performance Monitoring:** Reassess results with new campaign data to check whether the observed patterns persist.

## 🗂️ GitHub Repository Preview

The screenshot below shows the files and visualization assets included in this GitHub repository.

<p align="center">
  <img src="./Screenshots/github_repository_structure.webp" width="100%" alt="GitHub repository file structure"/>
</p>

## 📁 15. Project Structure

```text
Marketing-Campaign-Analysis/
│
├── README.md
│
├── Dataset/
│   └── marketing_campaign.csv
│
├── Visualizations/
│   ├── facebook_clicks_conversions_distribution.png
│   ├── adwords_clicks_conversions_distribution.png
│   ├── conversion_category_comparison.png
│   ├── clicks_vs_conversions_by_platform.png
│   ├── facebook_regression_fit.png
│   ├── weekly_facebook_conversions.png
│   ├── monthly_facebook_conversions.png
│   └── monthly_cost_per_facebook_conversion.png
│
├── AB Testing (Marketing Campaigns).ipynb
│
└── requirements.txt
```

## ⚙️ 16. How to Run the Project

Follow these steps to run the analysis:

1. Clone or download this GitHub repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Place `marketing_campaign.csv` in the expected dataset location or update the CSV path in the notebook.
5. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `AB Testing (Marketing Campaigns).ipynb`.
7. Run the cells to reproduce the analysis and visualizations.

## 🚀 17. Future Enhancements

Potential improvements for future versions include:

- Add a dedicated conversion-rate comparison using clearly defined denominators.
- Validate regression performance using a train-test split or cross-validation.
- Check model assumptions and residual patterns.
- Add confidence intervals and effect-size measures to the statistical comparison.
- Explore campaign performance across additional segments and time periods.
- Build an interactive dashboard to complement the notebook analysis.

## 📚 18. Learning Outcomes

Through this project, the following practical skills are demonstrated:

- Comparing marketing campaign performance using Python.
- Performing exploratory data analysis on campaign metrics.
- Applying correlation analysis to business questions.
- Conducting statistical hypothesis testing.
- Building and evaluating a linear regression model.
- Analyzing weekly and monthly campaign trends.
- Translating analytical results into business recommendations.

## 👨‍💻 19. Author

**Shubham Bisht**

Aspiring Data Analyst | Python | SQL | Power BI | Data Analytics

## ⭐ 20. Feedback & Contributions

If you find this project useful, feel free to explore the repository, share feedback, and suggest improvements.
