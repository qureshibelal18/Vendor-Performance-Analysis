# 📊 Vendor Performance & Inventory Optimization Analysis

## 📌 Project Overview

Effective inventory and vendor management are critical for maximizing profitability in the retail and wholesale industry.

This project analyzes vendor sales, purchase patterns, pricing strategies, and inventory turnover to identify profitability drivers and operational inefficiencies. The goal is to generate actionable insights that improve pricing decisions, reduce vendor dependency, optimize inventory turnover, and enhance overall profitability.

---

## 🎯 Business Objectives

- Identify underperforming brands requiring promotional or pricing adjustments  
- Determine top vendors contributing to total sales and gross profit  
- Analyze the impact of bulk purchasing on unit costs  
- Assess inventory turnover efficiency  
- Compare profitability between high-performing and low-performing vendors  
- Detect risks related to vendor dependency  

---

## 🛠️ Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Statistical Analysis (Hypothesis Testing)  
- Jupyter Notebook  

---

## 🔎 Exploratory Data Analysis (EDA)

### Key Observations

- Gross Profit minimum: **-52,002.78** → Indicates loss-making transactions  
- Profit Margin minimum: **-∞** → Caused by zero or negative revenue cases  
- Some products had **zero sales quantity** → Purchased but never sold  
- Significant outliers found in:
  - Purchase Price  
  - Actual Price  
  - Freight Cost  
  - Stock Turnover  

### Data Cleaning Steps

To ensure reliable analysis:

- Removed rows where:
  - Gross Profit ≤ 0  
  - Profit Margin ≤ 0  
  - Total Sales Quantity = 0  

The analysis focuses only on profitable and active transactions.

---

## 📊 Correlation Insights

- **Purchase Price vs Sales & Profit** → Weak correlation  
  Price variation does not strongly impact revenue or gross profit.

- **Total Purchase Quantity vs Total Sales Quantity** → Strong correlation (0.999)  
  Indicates efficient inventory movement.

- **Profit Margin vs Total Sales Price** → Negative correlation  
  Increasing prices may reduce margins due to competitive pressures.

- **Stock Turnover vs Profitability** → Weak correlation  
  Faster sales do not necessarily mean higher profit margins.

---

## 🔍 Key Business Findings

### 1️⃣ Brands for Promotional or Pricing Adjustment

- **198 brands** show low sales volume but high profit margins.

**Insight:**  
These brands have strong margins but low market reach. Strategic promotions or minor pricing adjustments can increase sales volume without sacrificing profitability.

---

### 2️⃣ Vendor Dependency Risk

- Top 10 vendors contribute **65.69%** of total purchases.
- Remaining vendors contribute **34.31%**.

**Risk:**  
Heavy dependence on a few vendors increases supply chain vulnerability.

**Recommendation:**  
Diversify vendor partnerships to reduce operational risk.

---

### 3️⃣ Impact of Bulk Purchasing

| Order Size | Average Unit Cost |
|------------|------------------|
| Small      | $39.06 |
| Medium     | $15.49 |
| Large      | $10.78 |

Large orders receive approximately **72% lower unit cost**.

**Insight:**  
Bulk purchasing significantly improves cost efficiency and profitability.

---

### 4️⃣ Inventory Inefficiency

- **Total Unsold Inventory Capital: $2.71M**

Slow-moving inventory:
- Increases storage costs  
- Reduces cash flow efficiency  
- Impacts working capital  

Identifying low turnover vendors helps optimize stock management.

---

### 5️⃣ Profit Margin Comparison (Statistical Validation)

| Vendor Group | Mean Profit Margin | 95% Confidence Interval |
|--------------|-------------------|-------------------------|
| Top Vendors  | 31.17% | (30.74%, 31.61%) |
| Low Vendors  | 41.55% | (40.48%, 42.62%) |

**Hypothesis Testing Result:**  
The null hypothesis was rejected, confirming a statistically significant difference between vendor groups.

**Insight:**  
- High-volume vendors operate on lower margins (scale strategy).  
- Low-performing vendors operate on higher margins but struggle with volume.

---

## 📈 Final Recommendations

- Re-evaluate pricing for low-sales, high-margin brands  
- Diversify vendor partnerships  
- Leverage bulk purchasing advantages  
- Optimize slow-moving inventory through better demand forecasting  
- Improve marketing and distribution for low-performing vendors  

---

## 💡 Business Impact

By implementing these insights, the company can:

- Improve cash flow efficiency  
- Reduce supply chain risk  
- Increase sales strategically  
- Maintain sustainable profitability  
- Optimize inventory management  

---

## 🚀 Future Improvements

- Predictive demand forecasting model  
- Vendor risk scoring system  
- Automated pricing optimization model  
- Interactive dashboard for inventory tracking  
