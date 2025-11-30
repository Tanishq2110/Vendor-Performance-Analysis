# 📊 Vendor Performance Report

## 🛠️ Business Problem
Effective inventory and sales management are critical for profitability in the retail and wholesale industry. Key challenges include:
- Inefficient pricing strategies
- Poor inventory turnover
- Over-reliance on limited vendors
- Variability in freight and bulk purchasing costs

**Goals of this analysis:**
- Identify underperforming brands needing promotional or pricing adjustments  
- Determine top vendors driving sales and gross profit  
- Analyze bulk purchasing effects on unit costs  
- Assess inventory turnover to minimize holding costs  
- Investigate profit differences between high- and low-performing vendors  

---

## 🔎 Exploratory Data Analysis Insights

### Negative & Zero Values
- **Gross Profit**: Minimum of **-52,002.78**, indicating potential losses (e.g., heavy discounts or selling below cost).  
- **Profit Margin**: Instances of `-∞` (zero or negative revenue vs. cost).  
- **Sales Quantity & Dollars**: Zero sales for some products → obsolete or slow-moving stock.  

### Outliers
- **Purchase Price**: Up to **7,499.99**, mean only **35.64** → premium product outliers.  
- **Freight Costs**: Ranging **0.09 – 257,032.07**, suggesting inefficiencies in logistics/shipping.  
- **Stock Turnover**: **0 – 274.5** → mix of stagnant vs. fast-moving items.  

### Data Filtering
Filtered out:
- Gross Profit ≤ 0  
- Profit Margin ≤ 0  
- Sales Quantity = 0  

---

## 📈 Correlation Insights
- **Purchase Price vs. Sales/Profit**: Very weak correlation → price variations don’t strongly impact revenue.  
- **Purchase Quantity vs. Sales Quantity**: **Strong (0.999)** → efficient turnover for most stock.  
- **Profit Margin vs. Sales Price**: Negative correlation (-0.179) → competitive pricing pressures.  
- **Stock Turnover vs. Profit**: Weak negative correlation → faster selling ≠ higher profitability.  

---

## ❓ Research Questions & Key Findings

1. **Brands for Adjustment**  
   - 198 brands have **low sales but high profit margins** → candidates for promotions or pricing optimization.

2. **Top Vendors Contribution**  
   - Top 10 vendors = **65.69% of purchases**  
   - Others = **34.31%** → over-reliance on few vendors = supply chain risk.

3. **Bulk Purchasing Impact**  
   - Large orders = **72% lower unit cost** ($10.78 per unit).  
   - Bulk pricing boosts both sales and profitability.

4. **Low Inventory Turnover Vendors**  
   - Unsold inventory capital = **$2.71M**.  
   - Increases storage cost, lowers cash flow efficiency.

5. **Profit Margin Comparison**  
   - **Top Vendors**: ~31.17% margin  
   - **Low Vendors**: ~41.55% margin  
   - High-margin vendors = pricing inefficiency or limited market reach.  

6. **Statistical Validation**  
   - Hypothesis testing confirms **significant margin differences**.  
   - Top sellers → focus on cost efficiency.  
   - High-margin vendors → optimize pricing.  

---

## ✅ Final Recommendations
- **Re-evaluate pricing** for low-sales, high-margin brands.  
- **Diversify vendor partnerships** to reduce supply chain risk.  
- **Leverage bulk purchasing** to optimize unit costs.  
- **Address slow-moving inventory** via clearance sales, adjusted purchase quantities, or revised storage.  
- **Enhance marketing & distribution** for low-performing vendors to grow sales.  

---

## 📌 Conclusion
By implementing these recommendations, the company can:  
- Improve **sustainable profitability**  
- Mitigate **vendor dependency risks**  
- Enhance **operational efficiency**  
- Optimize **inventory management**
---

