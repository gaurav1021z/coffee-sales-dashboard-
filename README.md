# ☕ Coffee Sales Dashboard (Excel)

An interactive Excel dashboard that turns raw coffee order data into business insights. It covers sales from 2019 to 2022 and was built from scratch with Pivot Tables, Slicers and a Timeline.

![Coffee Sales Dashboard](dashboard.png)

## 📌 Key Metrics

| Total Sales | Quantity Sold | Average Order Value | Loyalty Card Share |
|:---:|:---:|:---:|:---:|
| $45,134.26 | 3,551 | $45.13 | 46.35% |

## 💡 Key Business Insights

- **Overall Performance:** $45,134.26 total revenue across 3,551 units sold, with an Average Order Value (AOV) of $45.13.
- **Loyalty Card Impact:** Loyalty members drive 46.35% ($20.92K) of total sales. Non-loyalty orders contribute $24.22K, which shows strong repeat engagement.
- **Balanced Product Mix:** Excelsa (27%), Liberica (27%) and Arabica (26%) lead demand almost equally, followed by Robusta (20%).
- **Geographic Dominance:** The United States accounts for ~79% ($35.64K) of revenue, followed by Ireland ($6.70K) and the United Kingdom ($2.80K).
- **Seasonality:** Monthly sales peak in February, July and September, which gives clear signals for inventory and promotional planning.

## 📊 Dashboard Components

- **KPI Cards:** Total Sales, Quantity Sold, Average Order Value, Loyalty Card Share
- **Sales Trend Over Time:** Line chart with trendline (2019–2022)
- **Sales by Country:** Map chart
- **Sales by Coffee Type:** Donut chart
- **Top 5 Customers:** Bar chart

## 🎛 Interactivity

Slicers and a Timeline are connected to all Pivot Tables through Report Connections:

- Order Date (Timeline)
- Size
- Roast Type
- Coffee Type
- Loyalty Card

## 🛠 Technical Highlights

- **Data Modeling:** Integrated 3 relational tables (`orders`, `customers`, `products`) using XLOOKUP / INDEX-MATCH, with a clean data pipeline.
- **Dynamic KPIs:** Used `GETPIVOTDATA` wrapped in `IFERROR` to prevent `#REF!` errors and keep KPIs accurate when slicing data.
- **Interactive Controls:** Custom-styled Slicers and a Date Timeline connected across multiple Pivot Tables.
- **Dashboard Design:** Coffee-inspired colour theme with a clean KPI layout.

## 🖼 Screenshots

### Data Model (orders sheet)
![Data Model](data.png)

### Pivot Tables (Total Sales sheet)
![Pivot Tables](pivot_table.png)

## 🧰 Tools & Skills

`Microsoft Excel` · `Pivot Tables` · `Pivot Charts` · `Slicers` · `Timeline` · `XLOOKUP` · `INDEX-MATCH` · `GETPIVOTDATA` · `Data Cleaning` · `Data Visualization`

## 📂 Project Structure

```
coffee-sales-excel-dashboard/
├── Coffee_Sales_Dashboard.xlsx   # Full Excel workbook
├── dashboard.png                 # Dashboard preview
├── data.png                      # Data model screenshot
├── pivot_table.png               # Pivot tables screenshot
└── README.md
```

**Workbook sheets:** `Dashboard` · `Total Sales` (pivot tables) · `orders` · `customers` · `products`

## 📥 How to Use

1. Download `Coffee_Sales_Dashboard.xlsx`.
2. Open it in Microsoft Excel (Microsoft 365 recommended for the map chart).
3. Use the Slicers and Timeline on the `Dashboard` sheet to filter the data.

## 👤 Author
GAURAV ANIL ZAMBARE
🔗 [LinkedIn](https://www.linkedin.com/in/gaurav-zambare1021/)
