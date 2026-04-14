# 📊 Vendor Performance Analysis (SQL + Python + Power Bi)  

This is an end-to-end data analysis project covering data extraction (SQL), data processing (Python), and visualization (Power BI).

## 🔍 Objective

The objective of this project is to analyze vendor and product performance using transactional data to:
- Identify top-performing vendors and brands
- Evaluate profitability and margins
- Detect inefficiencies in inventory and pricing
- Understand impact of bulk purchasing on cost
- Provide data-driven business recommendations

---

## 🗂️ Dataset Overview

We have 6 Tables -   
1.begin_inventory - Rows(206529) Columns(9)  
2.end_inventory - Rows(224489) Columns(9)  
3.purchase_prices  - Rows(12261) Columns(9)  
4.purchases  - Rows(2372474) Columns(16)  
5.vendor_invoice  - Rows(5543) Columns(10)  
6.sales  - Rows(12825363) Columns(14)  

**Total dataset size exceeds 15+ million rows across all tables.**

---
## 🛠️ Tools & Technologies Used

- SQL Server (SSMS)
- Python
  - Pandas
  - NumPy
  - Matplotlib
  - Seaborn
  - SciPy (Hypothesis Testing)
  - SQLAlchemy + pyodbc (Database connection)
- Power BI

---

## ⚙️ Data Processing Workflow (SQL + Python)
- Raw data stored in SQL Server (SSMS)
- Data extracted into Python using SQLAlchemy + pyodbc
- Data cleaned, feature engineered in Python
  - GrossProfit
  - ProfitMargin
  - StockTurnover
  - SalesToPurchaseRatio
- A final aggregated table (vendor_sales_summary) was created using SQL CTEs to combine purchases, sales, and vendor data.
  - Avoid repeated joins on large datasets (millions of rows)
  - Improve performance for analysis and dashboarding
  - Create a reusable dataset for future reporting
- Final dataset size: 10,692 rows × 18 columns
- Final dataset saved back to SQL Server
- Analysis and visualization performed in Python

---

## Exploratory Data Analysis

**Summary Statistics Insights:**  
![](Images/1.df.describe.png)

### Negative & Zero Values:

- Gross Profit: Minimum value is -52,002.78, indicating losses. Some products or transactions may be selling at a loss due to high costs or selling at discounts
lower than the purchase price.
- Profit Margin: Has a minimum of -23730.64	, indicating cases where revenue is extremely low compared to cost.
- Total Sales Quantity & Sales Dollars: Minimum values are 0, meaning some products were purchased but never sold. These could be slow-moving or obsolete
stock.

### Outliers Indicated by High Standard Deviations:

- Purchase & Actual Prices: The max values (5,681.81 & 7,499.99) are significantly higher than the mean (24.39 & 35.64), indicating potential premium
products.
- Freight Cost: Huge variation, from 0.09 to 257,032.07, suggests logistics inefficiencies or bulk shipments.
- Stock Turnover: Ranges from 0 to 274.5, implying some products sell extremely fast while others remain in stock indefinitely. Value more than 1 indicates that
Sold quantity for that product is higher than purchased quantity due to either sales are being fulfilled from older stock.

**HeatMap**  
![](Images/2.HeatMap.png)

## Correlation Insights

- PurchasePrice has weak correlations with TotalSalesDollars (-0.012) and GrossProfit (-0.016), suggesting that price variations do not significantly impact
sales revenue or profit.
- Strong correlation between total purchase quantity and total sales quantity (0.999), confirming efficient inventory turnover.
- Negative correlation between profit margin & total sales price (-0.180) suggests that as sales price increases, margins decrease, possibly due to competitive
pricing pressures.
- StockTurnover shows a weak negative relationship with GrossProfit (-0.038), indicating minimal impact. 
- However, it has a moderate positive correlation with ProfitMargin (0.40), suggesting that faster inventory turnover is associated with improved profitability efficiency.


**Scatter Plot**  
![](Images/3.scatter_plot.png)

- The red dots represent 198 brands with low sales but high profit margins.
- These brands could benefit from targeted marketing, promotions, or pricing optimization to increase sales volume without compromising profitability.

**Bar Chart**  
![](Images/7.Bar_Chart.png)

## Top Vendors by Sales

### Insight:

- Diageo North America Inc is the highest contributor with $67.99M, significantly ahead of others
- Top 3 vendors contribute approximately $139M+, showing strong revenue concentration
- There is a sharp drop after top vendors, indicating dependency on a few key suppliers

## Top Brands by Sales

### Insight:

- Jack Daniel's leads with $7.96M in sales
- Vodka brands like Tito's Handmade Vodka and Grey Goose dominate the top positions
- Sales are concentrated among a few premium brands, suggesting strong brand-driven demand

**Pie Chart**  

![](Images/4.Pie_Chart.png)

- The top 10 vendors contribute 65.69% of total purchases, while the
remaining vendors contribute only 34.31%.
- This over-reliance on a few
vendors may introduce risks such as supply chain disruptions, indicating a
need for diversification.

**Box Plot**  

![](Images/5.Boxplot.png)

- Vendors buying in bulk (Large Order Size) get the lowest unit price ($10.78 per unit), meaning higher margins if they can manage inventory efficiently.
- The price difference between Small and Large orders is substantial (~72% reduction in unit cost)
- This suggests that bulk pricing strategies successfully encourage vendors to purchase in larger volumes, leading to higher overall sales despite lower per-unit
revenue.

**Hist Plot**  
![](Images/6.Hist_Plot.png)

- The confidence interval for low-performing vendors (40.50% to 42.64%) is significantly higher than that of top-performing vendors (30.74% to 31.61%).
- This suggests that vendors with lower sales tend to maintain higher profit margins, potentially due to premium pricing or lower operational costs.
- For High-Performing Vendors: If they aim to improve profitability, they could explore selective price adjustments, cost optimization, or bundling strategies.
- For Low-Performing Vendors: Despite higher margins, their low sales volume might indicate a need for better marketing, competitive pricing, or improved
distribution strategies.

---
## 📊 Hypothesis Testing

Objective:  
Is there a significant difference in profit margins between top-performing and low-performing vendors?
Hypothesis:

- Ho (Null Hypothesis): There is no significant difference in the mean profit margins of top-performing and low-performing vendors.

- H1 (Alternative Hypothesis): The mean profit margins of top-performing and low-performing vendors are significantly different.

Result: The null hypothesis is rejected, confirming that the two groups
operate under distinctly different profitability models.

Implication: High-margin vendors may benefit from better pricing
strategies, while top-selling vendors could focus on cost efficiency.

---
## 📊 Power BI Dashboard

**A comprehensive analysis of vendor performance using SQL, Python, and Power BI to uncover insights in sales, profitability, and inventory management.**  

![](Images/8.PowerBI_Dashboard.png)

- Connected directly to SQL Server (SSMS) and imported the `vendor_sales_summary` table
- Applied Power Query filters replicating Python cleaning steps (Sales Qty, Gross Profit, 
  and Profit Margin > 0)
- Created a DAX calculated column for Unsold Capital: 
- Created 3 new DAX tables to power the Donut Chart, Funnel Chart, and Scatter Plot visuals
---
## 📊 Key Insights

- Total Vendors Analyzed: 10,692
- Total Unsold Inventory Value: $2.71M
- Top Vendor Contribution: 16.3% (DIAGEO)
- Top 10 Vendor Contribution: 65.69%
- Max Profit Margin: 99.72%
- Min Profit: -$52,002
- Bulk Purchase Cost Reduction: ~72%

---

## 🚀 Conclusion

- Re-evaluate pricing for low-sales, high-margin brands to boost sales
volume without sacrificing profitability.
- Diversify vendor partnerships to reduce dependency on a few
suppliers and mitigate supply chain risks.
- Leverage bulk purchasing advantages to maintain competitive pricing
while optimizing inventory management.
- Optimize slow-moving inventory by adjusting purchase quantities,
launching clearance sales, or revising storage strategies.
- Enhance marketing and distribution strategies for low-performing
vendors to drive higher sales volumes without compromising profit
margins.
- By implementing these recommendations, the company can achieve
sustainable profitability, mitigate risks, and enhance overall
operational efficiency.

---

Author
Faisal Khan  
Gmail: Faisalkhan2287@gmail.com  