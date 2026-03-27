# Retail Price Benchmarking & Competitive Analysis – Jayanagar (Bangalore)

**Type:** Portfolio Project | Data Analytics  
**Tools:** Microsoft Excel, Power BI  
**Location Scope:** Jayanagar, Bangalore  

---

## 1. Business Context

Grocery pricing varies significantly across platforms even within the same 
neighbourhood. Customers often have no easy way to compare prices, and 
businesses lack visibility into how competitors price their products at a 
local level.

This project performs a localized competitive pricing analysis across three 
major grocery platforms — BigBasket, DMart, and JioMart — for the Jayanagar 
area of Bangalore.

---

## 2. Objective

- Compare SKU-level pricing across BigBasket, DMart, and JioMart
- Identify the most affordable platform overall
- Analyze pricing differences across product categories
- Provide actionable business recommendations based on findings

---

## 3. Dataset Scope

| Attribute   | Details                          |
|-------------|----------------------------------|
| Location    | Jayanagar, Bangalore             |
| Platforms   | BigBasket, DMart, JioMart        |
| Categories  | Fruits, Vegetables, Flowers      |
| Granularity | SKU-level pricing data           |
| Key Metric  | Price per 100g (₹)               |

> Note: SQL was not used in this project. Data was collected and 
> structured directly in Excel format.

---

## 4. Data Preparation (Excel)

- Standardized all prices to **₹ per 100g** for fair cross-platform comparison
- Applied a `valid_row` flag to remove inconsistent and invalid unit entries
- Handled null values and unit inconsistencies across platforms
- Ensured consistent product naming and category labels
- Organized work across: Raw Data sheet → Cleaned Data sheet → Pivot Analysis sheet

---

## 5. Tools Used

| Tool       | Purpose                                    |
|------------|--------------------------------------------|
| Excel      | Data cleaning, standardization, pivot analysis |
| Power BI   | Interactive dashboard & visualization      |

---

## 6. Analysis Performed

- Platform-wise average price comparison (₹/100g)
- Category-wise price comparison — Fruits vs Vegetables
- Top 10 cheapest vegetable SKUs identification
- Price variation analysis by platform and SKU mix

---

## 7. Dashboard Overview

![Dashboard Preview](../images/dashboard_final.png)

**Dashboard components:**
- **KPI Card** — Overall market average price (₹14/100g)
- **Platform Comparison Bar Chart** — JioMart vs DMart vs BigBasket
- **Category Comparison Chart** — Fruits vs Vegetables price gap
- **Top 10 Cheapest Vegetable SKUs** — Horizontal bar chart
- **Business Insights Panel** — 4 key findings highlighted
- **Business Recommendations Panel** — 3 actionable points
- **Interactive Slicers** — Filter by Platform and Category

---

## 8. Key Insights

1. **JioMart is the price leader** — averaging ~₹10–11/100g
2. **BigBasket follows a premium pricing strategy** — averaging ~₹17/100g
3. **DMart is most competitive in the vegetables category** — ~₹13/100g
4. **Fruits are 2–3x more expensive than vegetables** — ₹27 vs ₹9 per 100g
5. **Price variation is driven by SKU mix** — organic vs basic product assortment

---

## 9. Business Recommendations

- **Prioritize JioMart** for price-sensitive customer segments
- **Target the vegetable category** to compete directly with DMart
- **Avoid direct price war with BigBasket** — they serve a premium segment
- **Optimize SKU mix** toward basic products to lower average price point

---

## 10. Limitations

- Analysis covers a **single location only** — Jayanagar, Bangalore
- **Point-in-time data** — no time-series or trend analysis included
- **No promotional or discount pricing** was factored in
- Flower category has limited SKU coverage compared to Fruits and Vegetables

---

## 11. Conclusion

This project demonstrates how localized retail price benchmarking — even with 
a focused single-location scope — can uncover meaningful competitive pricing 
patterns. Using Excel for data preparation and Power BI for visualization, 
the analysis provides clear, actionable insights for pricing strategy decisions 
in the grocery retail market.

---

*Project by: Sampath Busha | Data Analytics Intern(Yuga Yatra Retail (OPC) Private Limited)*  
*Tools: Excel, Power BI | Scope: Jayanagar, Bangalore*