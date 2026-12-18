# Marketing Campaign Performance Analysis – Facebook Ads vs. AdWords

## Project Overview

This project analyzes and compares the performance of two digital advertising campaigns — **Facebook Ads** and **Google AdWords** — using daily campaign data from 2019. The objective is to understand which platform generated more conversions, how clicks relate to conversions, and how advertising costs changed over time.

The analysis uses Python for data cleaning, exploratory data analysis, visualization, statistical hypothesis testing, and linear regression. The findings are translated into business insights to support more informed marketing budget decisions.

> **Project scope:** This is a comparative marketing campaign analysis using hypothesis testing. It is not a randomized A/B test, because the notebook does not describe randomized assignment of users into control and treatment groups.

## Business Problem

A marketing agency wants to maximize return on investment (ROI) for its clients. It has run campaigns on Facebook and AdWords and needs to compare their performance in terms of clicks, conversions, and cost-effectiveness.

The analysis addresses these questions:

- Which platform generated more conversions?
- How are clicks associated with conversions on each platform?
- Are the differences in conversions statistically significant?
- How do Facebook conversions vary by weekday and month?
- How does Facebook cost per conversion change over time?

## Dataset

The dataset contains **365 daily records covering January 1 to December 31, 2019**. It includes campaign metrics for Facebook Ads and AdWords, such as:

- Ad views / impressions
- Ad clicks
- Ad conversions
- Advertising cost
- Click-through rate (CTR)
- Conversion rate
- Cost per click (CPC)

## Tools & Technologies

- **Python**
- **Pandas** – data manipulation and analysis
- **NumPy** – numerical operations
- **Matplotlib** – data visualization
- **Seaborn** – statistical visualization
- **SciPy / statistical methods** – hypothesis testing
- **Scikit-learn** – linear regression and model evaluation
- **Jupyter Notebook** – analysis environment

## Analysis & Visualizations

All visualizations below are exported from the project notebook and displayed directly in this README.

### 1. Distribution of Clicks and Conversions

The histograms show the distribution of daily clicks and conversions for each advertising platform.

**Facebook Ads**

![Facebook clicks and conversions distribution](Visualizations/facebook_clicks_conversions_distribution.png)

**AdWords**

![AdWords clicks and conversions distribution](Visualizations/adwords_clicks_conversions_distribution.png)

### 2. Daily Conversion Category Comparison

Compares the frequency of daily conversion ranges across Facebook and AdWords campaigns.

![Conversion category comparison](Visualizations/conversion_category_comparison.png)

### 3. Relationship Between Clicks and Conversions

Scatter plots help examine whether higher ad clicks are associated with higher conversions on each platform.

![Clicks vs conversions by platform](Visualizations/clicks_vs_conversions_by_platform.png)

The notebook reports a correlation of **0.87** for Facebook and **0.45** for AdWords, indicating a stronger positive linear association between clicks and conversions in the Facebook campaign in this dataset. Correlation does not, by itself, establish causation.

### 4. Facebook Conversion Prediction – Linear Regression

A linear regression model is used to estimate Facebook conversions based on Facebook ad clicks.

![Facebook regression fit](Visualizations/facebook_regression_fit.png)

The notebook reports an **R² score of 76.35%**, suggesting that the fitted model explains a substantial proportion of the variation in Facebook conversions in the analyzed data.

### 5. Weekly Facebook Conversions

Shows the total Facebook conversions grouped by day of the week.

![Weekly Facebook conversions](Visualizations/weekly_facebook_conversions.png)

### 6. Monthly Facebook Conversions

Shows how Facebook conversions changed across the months of 2019.

![Monthly Facebook conversions](Visualizations/monthly_facebook_conversions.png)

### 7. Monthly Cost per Facebook Conversion

Tracks monthly Facebook advertising cost per conversion. In the notebook, this is calculated as monthly Facebook ad cost divided by monthly Facebook conversions.

![Monthly cost per Facebook conversion](Visualizations/monthly_cost_per_facebook_conversion.png)

## Statistical Hypothesis Testing

The notebook tests whether the average number of Facebook conversions is greater than the average number of AdWords conversions.

**Null hypothesis (H₀):** The mean Facebook conversions are less than or equal to the mean AdWords conversions.

**Alternative hypothesis (H₁):** The mean Facebook conversions are greater than the mean AdWords conversions.

The notebook reports:

| Metric | Result |
|---|---:|
| Mean Facebook conversions | 11.74 |
| Mean AdWords conversions | 5.98 |
| T-statistic | 32.88 |
| P-value | 9.35 × 10⁻¹³⁴ |

The reported p-value is far below the commonly used 0.05 significance level. Based on the test performed in the notebook, the null hypothesis is rejected in favor of the alternative hypothesis.

## Key Findings

- Facebook recorded a higher average number of daily conversions than AdWords in the analyzed dataset.
- The notebook's hypothesis test found a statistically significant difference in average conversions, favoring Facebook.
- Facebook clicks had a stronger positive correlation with conversions (**0.87**) than AdWords clicks (**0.45**).
- The Facebook linear regression model achieved an **R² score of 76.35%**.
- The weekday analysis indicates that Monday and Tuesday had relatively high Facebook conversion totals.
- The monthly analysis shows variation in Facebook conversions and cost per conversion throughout 2019.
- May and November were identified in the notebook as months with comparatively lower Facebook cost per conversion, while February had a higher value.

## Business Recommendations

- Use the campaign results as evidence when reviewing the relative performance of Facebook and AdWords.
- Investigate the Facebook campaign characteristics associated with higher conversions before changing budget allocation.
- Review AdWords targeting, creative, and audience strategy to identify opportunities for improvement.
- Use monthly conversion and cost-per-conversion trends to inform campaign planning.
- Continue monitoring campaign performance; results from one year of historical data should not be treated as a guarantee of future performance.

## Project Structure

```text
Marketing-Campaign-Performance-Analysis/
│
├── Dataset/
│   └── marketing_campaign_data.csv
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
├── requirements.txt
└── README.md
```

*Note: Update the dataset filename and notebook filename above if your repository uses different names.*

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/Marketing-Campaign-Performance-Analysis.git
   ```

2. Move into the project directory:

   ```bash
   cd Marketing-Campaign-Performance-Analysis
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the notebook and run the cells to reproduce the analysis.

## Author

**Shubham Bisht**

Aspiring Data Analyst | Python | SQL | Power BI | Data Analytics
