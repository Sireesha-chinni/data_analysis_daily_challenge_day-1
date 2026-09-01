# Day 1 – Excel Data Analyst Challenge: Regional Sales Analysis

Part of a 50-Day Data Analyst Coding Challenge. This project simulates a real-world
business request: a retail company's sales team hands over raw order data and asks
a junior analyst to turn it into regional performance insights.

## 📁 Files

| File | Description |
|---|---|
| `day1_excel_data_analyst_challenge.xlsx` | Full workbook: instructions, raw data, pivot summaries, chart, and final analysis |

The workbook contains three sheets:
- **Challenge_Instructions** – the original task brief
- **Sales Data** – 200 raw order records
- **Final Alalysis** – written takeaways from the analysis

## 🧩 Dataset

200 orders (Jan 1 – Mar 2, 2025) with the following columns:

`Order_ID`, `Order_Date`, `Region`, `Product`, `Category`, `Quantity`, `Unit_Price`, `Total Revenue`

- 4 regions: North, South, East, West
- 3 categories: Electronics, Furniture, Stationery
- 7 products: Notebook, Desk Chair, Laptop, Pen Pack, Keyboard, Mouse, Monitor
- No missing values or duplicate rows

## 🛠️ Tasks Performed

1. **Data cleaning** – checked for and confirmed no nulls or duplicate records
2. **Total Revenue calculation** – `Quantity * Unit_Price` for every order
3. **Pivot tables**
   - Total Revenue by Region
   - Total Revenue by Product Category
4. **Top 5 products by revenue**
5. **Chart** – bar chart visualizing Revenue by Region

## 📊 Key Results

**Revenue by Region**

| Region | Revenue |
|---|---|
| West | 117,043 |
| East | 116,463 |
| South | 108,472 |
| North | 104,808 |

**Revenue by Category**

| Category | Revenue |
|---|---|
| Electronics | 227,030 |
| Stationery | 129,121 |
| Furniture | 90,635 |

**Top 5 Products by Revenue**

| Rank | Product | Revenue |
|---|---|---|
| 1 | Desk Chair | 90,635 |
| 2 | Notebook | 78,975 |
| 3 | Mouse | 66,018 |
| 4 | Keyboard | 64,187 |
| 5 | Laptop | 53,108 |

## 💡 Insights

- **West** is the top-performing region overall, narrowly ahead of East.
- **Electronics** is the strongest category by total revenue, driven largely by
  West region sales.
- **Desk Chair** (Furniture) is the single highest-revenue *product*, even though
  Electronics leads at the *category* level — the two rankings answer different
  questions (best category vs. best individual product).
- **Stationery** underperforms relative to the other categories and is a candidate
  for a pricing or promotion review.
- **North** trails all other regions in revenue and stands out as the area most in
  need of attention (e.g., marketing push, product mix review, or discounting
  strategy).

## 🧠 Skills Demonstrated

- Excel formulas (`Quantity * Unit_Price`)
- Pivot tables
- Sorting & filtering (Top 5 by revenue)
- Data visualization (chart of Revenue by Region)
- Business-insight writing from summarized data

## 📌 About This Series

This is Day 1 of a 50-day self-directed challenge to build practical data
analyst skills, one small end-to-end project at a time — starting with Excel
fundamentals and moving toward SQL, Python, and BI tools in later days.
