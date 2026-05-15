# SN Corp Sales Dashboard — Power BI

Hi! I'm a fresher data analyst and this is one of my Power BI projects. I built this dashboard to analyze sales data for a fictional company called SN Corp. The goal was to practice building interactive reports, connecting visuals to data, and presenting business insights in a clean and simple way.

---

## 📌 About This Project

I created this dashboard to answer some basic but important business questions like:
- How much total sales, cost, and profit did the company make?
- Which products, categories, and sub-categories are performing well?
- Which regions are contributing the most to sales?
- How are orders distributed over time?
- How do different shipping modes and customer segments look?

The report is fully interactive — you can filter everything by ship mode and order date using the slicers.

---

## 🗂️ Data Used

I used a single table for this project:

**Table: `List of Orders`**

| Column | Type | Description |
|---|---|---|
| Order ID | Number | Unique ID for each order |
| Order Date | Date | When the order was placed |
| Customer Name | Text | Name of the customer |
| City | Text | Customer's city |
| Country | Text | Customer's country |
| State | Text | Customer's state |
| Region | Text | Sales region |
| Segment | Text | Customer segment (Consumer, Corporate, etc.) |
| Ship Mode | Text | How the order was shipped |
| Category | Text | Product category |
| Sub-Category | Text | Product sub-category |
| Product Name | Text | Name of the product |
| Cost | Number | Cost of the product |
| Sales | Number | Revenue from the sale |
| Profit | Number | Profit earned |
| Quantity | Number | Units sold |

---

## 📊 What's on the Dashboard

I built a single-page report with **11 visuals**:

**Cards (KPI summary at the top)**
- Total Sales
- Total Cost
- Total Profit

**Charts**
- Column chart — Sales, Profit, and Quantity by Sub-Category
- Line chart — Number of Orders over time (by Year and Quarter)
- Pie chart — Quantity sold by Region
- Map — Sales by Country (geographic view)

**Table**
- Customer-level breakdown showing Sales, Profit, and Cost for each customer

**Slicers (Filters)**
- Ship Mode — filter by how orders were shipped
- Order Date — filter by date range

---

## 🚀 How to Use This

1. Download the `BI_Project_SN_Corp_Dashboard_.pbit` file
2. Open it in **Power BI Desktop** (free to download from Microsoft)
3. Connect it to your own dataset that matches the column structure above
4. Click refresh — the dashboard will populate with your data!

> **Note:** This is a `.pbit` template file — it contains no actual data. You will need to connect your own data source to see the visuals populate.

---

## 🛠️ Tools I Used

- **Power BI Desktop** — for building the report and visuals
- **Power Query** — for loading and shaping the data
- **DAX** — for the aggregations used in cards and charts (SUM, COUNT, etc.)

---

## 🌱 What I Learned from This Project

- How to connect a flat data table to Power BI and build a report from scratch
- How to use different visual types — cards, column charts, line charts, pie charts, maps, and tables
- How to add slicers so users can filter the entire report interactively
- How to think about what questions a business dashboard should answer

---

## 📁 Files in This Repo

```
├── BI_Project_SN_Corp_Dashboard_.pbit    # Power BI template file
└── README.md                             # This file
```

## 📁 Dashboard Snap / Demo
-(https://github.com/animeshdas-data/SN-Corp-Sales-Dashboard/blob/main/SN%20Corp%20Sales%20Dashboard%20Snap.png)
---

*This is part of my learning journey in data analytics. I'm open to feedback and suggestions — feel free to raise an issue or drop a comment! 😊*
