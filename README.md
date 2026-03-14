# 🛒 E-Commerce Sales Performance Dashboard

> **Which products, regions, and customer segments are actually driving revenue?**  
> This Power BI dashboard breaks down e-commerce sales performance to surface the patterns behind $2.26M in total sales — and identify where growth opportunities lie.

---

## 🧩 Problem Statement

E-commerce businesses generate enormous amounts of transactional data, but without proper analysis, key performance gaps go unnoticed. This project answers critical business questions:

- Which regions and product categories are the strongest revenue drivers?
- Who are the top customers and best-selling products?
- Is the business growing or declining over time — and why?

---

## 📊 Dashboard Overview

Built in **Power BI**, the dashboard provides a clean, interactive single-page view of sales performance with filters across Region, Segment, and Category.

![Dashboard Preview](dashboard.png)

---

## 📈 Key Metrics at a Glance

| Metric | Value |
|---|---|
| **Total Sales** | $2.26M |
| **Top Region** | West |
| **Top Category** | Technology — $827K (36.59%) |
| **Largest Customer Segment** | Consumer — 50.76% of total sales |

---

## 🔑 Key Findings

| Insight | Detail |
|---|---|
| **West dominates regionally** | West region leads all four regions by a significant margin in total sales |
| **Technology leads but narrowly** | Technology (36.59%), Furniture (36.59%), and Office Supplies (32.22%) are surprisingly close — no single category dominates |
| **Consumer segment is king** | At 50.76% of sales ($1.15M), Consumer buyers far outpace Corporate (30.44%) and Home Office (18.79%) |
| **Canon imageCLA is #1 product** | Top-selling product by a wide margin, followed by Fellowes PB500 and Cisco TelePresence |
| **Declining sales trend** | The Sales Trend Over Time chart shows a sharp early peak followed by a consistent downward slope — a retention or demand issue worth investigating |
| **South region underperforms** | South shows the lowest regional sales, presenting an untapped growth opportunity |

---

## 💡 Business Recommendations

1. **Investigate the sales decline** — The trend line drops sharply after an early peak. This is the most critical finding. Possible causes: seasonality, increased competition, or customer churn. A cohort retention analysis should be the next step.

2. **Expand focus on the West region** — It's already the top performer. Doubling marketing investment here could yield higher returns than trying to fix underperforming regions first.

3. **Grow the Corporate segment** — Consumer is dominant at 50.76%, but Corporate accounts ($30.44%) typically have higher average order values and longer relationships. A B2B outreach strategy could meaningfully shift the revenue mix.

4. **Promote Canon and Fellowes products** — The top 5 products are clear winners. Bundle deals, featured placements, or targeted ads around these products can drive quick revenue gains.

5. **Develop a South region strategy** — South is the lowest performing region. Investigating whether this is a brand awareness, logistics, or pricing issue could unlock new growth.

---

## 🛠️ Tools & Technologies

- **Power BI** — Interactive dashboard design and visualizations
- **DAX** — Custom measures and KPI calculations
- **Power Query** — Data transformation and cleaning
- **Dataset** — E-Commerce Sales Dataset (Kaggle / train.csv)

---

## 📁 Project Structure

```
ecommerce-sales-dashboard/
│
├── EcommerceSales.pbix         # Power BI dashboard file
├── dashboard.png               # Dashboard screenshot
├── train.csv                   # Raw dataset
└── README.md                   # Project documentation
```

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open in **Power BI Desktop** (free to download)
3. Use the Region filter on the right to explore performance by geography
4. Hover over the donut chart to see exact segment and category breakdowns

---

## 🔮 Future Improvements

- Add a **Month-over-Month (MoM) growth rate** metric to better quantify the sales decline
- Build a **customer lifetime value (CLV) analysis** to identify the most valuable long-term buyers
- Incorporate **profit margin data** alongside sales to distinguish high-revenue from high-profit products
- Add a **geographic map visual** to show regional performance more intuitively

---

## 👤 Author

**Madhusmita Jena** — MCA Student | Aspiring Data Analyst  
📧 madhusmitajena2501@gmail.com | 🐙 [GitHub Profile](https://github.com/Madhu-j25)
