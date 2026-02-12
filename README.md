# Vendor Performance & Inventory Optimization Analysis

## Project Overview:
Effective inventory and vendor management are critical for maximizing profitability in the retail and wholesale industry.
This project analyzes vendor sales, purchase patterns, pricing strategies, and inventory turnover to identify profitability drivers and operational inefficiencies.

The objective is to generate actionable business insights that help optimize pricing, reduce vendor dependency, improve inventory turnover, and enhance overall profitability.

## 📄 Detailed Report: Vendor Performance Report 

Vendor Performance Report

## 🎯 Business Objectives

### This analysis aims to:
Identify underperforming brands requiring promotional or pricing adjustments

Determine top vendors contributing to total sales and gross profit

Analyze the impact of bulk purchasing on unit costs

Assess inventory turnover efficiency

Compare profitability between high-performing and low-performing vendors

Detect risks related to vendor dependency

## Tech Stack:
Python

Pandas & NumPy

Matplotlib & Seaborn

Statistical Analysis (Hypothesis Testing)

## Jupyter Notebook:

🔎 Exploratory Data Analysis (EDA)
1️⃣ Data Quality Observations

## From the summary statistics (Report Page 1–2):

Gross Profit minimum: -52,002.78 → indicates loss-making transactions

Profit Margin minimum: -∞ → due to zero or negative revenue cases

Some products had zero sales quantity → purchased but never sold

Significant outliers in:

Purchase Price

Actual Price

Freight Cost

Stock Turnover

## Data Filtering Applied

To ensure reliable analysis:

Removed rows where:

Gross Profit ≤ 0

Profit Margin ≤ 0

Total Sales Quantity = 0

This ensures analysis focuses only on profitable and active transactions.

 ## 📊 Correlation Insights

(Key insights from Report Page 4)

Purchase Price vs Sales & Profit → Weak correlation
➝ Price variation does not strongly impact revenue or gross profit.

Total Purchase Qty vs Total Sales Qty → Strong correlation (0.999)
➝ Efficient inventory flow.

Profit Margin vs Total Sales Price → Negative correlation
➝ Higher prices may reduce margins due to competitive pressures.

Stock Turnover vs Profitability → Weak correlation
➝ Faster sales do not automatically mean higher profit margins.

## 🔍 Key Business Findings
1️⃣ Brands Needing Pricing or Promotional Adjustment

198 brands show:

Low sales volume

High profit margins

## 📌 Insight:
These brands have pricing power but lack market reach.
Strategic promotions or minor price optimization can increase volume without hurting profitability.

## Vendor Dependency Risk

Top 10 vendors contribute 65.69% of total purchases

Remaining vendors contribute only 34.31%

## 📌 Risk:
Heavy dependence on a few vendors increases supply chain vulnerability.

## 📌 Recommendation:
Diversify vendor partnerships.

## Impact of Bulk Purchasing

Unit Purchase Price by Order Size:

Order Size	Avg Unit Cost
Small	$39.06
Medium	$15.49
Large	$10.78

## Large orders receive 72% lower unit cost

Bulk purchasing significantly improves cost efficiency and profitability.

## Inventory Inefficiency: 

Total Unsold Inventory Capital: $2.71M

## Slow-moving inventory:

Increases storage cost

Reduces cash flow efficiency

Impacts working capital

## Vendors with low stock turnover were identified for corrective action.

5️⃣ Profit Margin Comparison (Statistical Validation)
Vendor Group	Mean Profit Margin	95% CI
Top Vendors	31.17%	(30.74%, 31.61%)
Low Vendors	41.55%	(40.48%, 42.62%)

## 🔬 Hypothesis Testing Result:

Null Hypothesis rejected

Significant difference in profit margins confirmed

## Insight:

High-volume vendors operate on lower margins (scale strategy)

Low-performing vendors operate on higher margins but struggle with volume

## 📈 Final Recommendations:

Re-evaluate pricing for low-sales, high-margin brands

Diversify vendor partnerships to reduce dependency risk

Leverage bulk purchasing advantages

Optimize slow-moving inventory via:

Reduced purchase quantities

Clearance strategies

Better demand forecasting

Improve marketing & distribution for low-performing vendors

## 💡 Business Impact:

By implementing these insights, the organization can:

Improve cash flow efficiency

Reduce supply chain risk

Increase sales volume strategically

Maintain sustainable profitability

Optimize inventory management

## 🚀 Future Improvements:

Predictive demand forecasting model

Vendor risk scoring system

Automated pricing optimization model

Inventory aging dashboard
