# 📊 Power BI Sales Performance Dashboard (2023–2024)

## 🧠 Project Overview
This Power BI dashboard provides a comprehensive view of sales performance across products, regions, channels, and customer segments.  
It visualizes key business metrics such as **Revenue**, **Orders**, **Average Order Value**, **Profit**, and **Year-over-Year Growth**.

The dataset contains **3,000 sales transactions** from **2023–2024**, covering multiple **products**, **customers**, **cities**, and **sales channels**.  
Data is modeled in a **Star Schema** for optimal performance and analytical flexibility.

<img width="1116" height="591" alt="Screenshot 2025-10-15 200253" src="https://github.com/user-attachments/assets/99fc40cd-e361-4da5-9879-4ed7f4cac094" />


---




## 🧩 Data Model

### 🏗️ Schema Design (Star Schema)
| Table | Description |
|-------|--------------|
| **FactSales** | Transaction-level data including dates, customers, products, geographies, and sales amounts. |
| **DimDate** | Calendar table containing date attributes like Year, Quarter, Month, etc. |
| **DimProduct** | Product details such as category, brand, and unit cost (used for profit calculation). |
| **DimCustomer** | Customer and segment information. |
| **DimGeo** | Geographical details including region, city, and coordinates. |

### 🔑 Key Fields
- **FactSales:** OrderDate, ShipDate, CustomerID, ProductID, GeoID, Channel, Quantity, UnitPrice, Discount, ShippingCost, OrderID  
- **DimDate:** Date, Year, Quarter, MonthNo, MonthName, YearMonth, WeekOfYear, DayOfWeek  
- **DimProduct:** ProductID, ProductName, Category, Subcategory, Brand, UnitCost  
- **DimCustomer:** CustomerID, CustomerName, Segment  
- **DimGeo:** GeoID, Country, Region, State, City, Latitude, Longitude  

---

## 🧮 Core DAX Measures

### 1. Total Revenue
```DAX
Total Revenue =
SUMX (
    FactSales,
    FactSales[Quantity] * FactSales[UnitPrice] * (1 - FactSales[Discount])
)
```

### 2. Total Orders
```DAX
Total Orders = DISTINCTCOUNT ( FactSales[OrderID] )
```

### 3. Average Order Value (AOV)
```DAX
AOV = DIVIDE ( [Total Revenue], [Total Orders] )
```

### 4. Total Profit
```DAX
Total Profit =
VAR COGS =
    SUMX ( FactSales, FactSales[Quantity] * RELATED ( DimProduct[UnitCost] ) )
VAR Shipping = SUM ( FactSales[ShippingCost] )
RETURN
    [Total Revenue] - COGS - Shipping
```

### 5. Revenue LY (Last Year)
```DAX
Revenue LY =
CALCULATE ( [Total Revenue], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
```

### 6. YoY % Growth
```DAX
YoY % =
VAR Diff = [Total Revenue] - [Revenue LY]
RETURN DIVIDE ( Diff, [Revenue LY] )
```

---

## 📈 Dashboard Visuals

### 💰 KPI Cards
| Metric | Description |
|---------|-------------|
| **Total Revenue** | Overall revenue across all transactions |
| **Total Orders** | Count of unique orders |
| **AOV (Average Order Value)** | Revenue per order |

---

### 📊 Trend Analysis
- **Line Chart:** Total Revenue by Month  
  *(X-Axis: DimDate[MonthNo], Values: [Total Revenue])*  

- **Clustered Column Chart:** Total Revenue and Total Profit by Category  
  *(Category on X-axis, Profit in Tooltips)*  

---

### 🌍 Regional & Channel Insights
- **Stacked Bar Chart:** Total Revenue by Region and Channel  
- **Map Visualization:** City-wise Revenue and Orders using Latitude/Longitude  

---

### 🧾 Detailed Breakdown
- **Matrix Table:**  
  Rows → Category  
  Columns → Region  
  Values → [Total Revenue], [Total Profit]  
  Subtotals → Enabled (alternating row style)

- **Donut Chart:** Revenue Share by Customer Segment  

---

## 📋 Data Quality Checks
- No missing or duplicate values  
- Consistent primary/foreign key relationships  
- Verified date range: 2023–2024  
- Correct aggregation of totals (Revenue, Orders, Profit)

---

## 🧠 Key Learnings
- Leveraged **DAX iterators (SUMX)** for row-wise calculations.  
- Used **variables (VAR)** to simplify complex measure logic.  
- Demonstrated **time intelligence** with `SAMEPERIODLASTYEAR()`.  
- Applied **clean visual design principles** for balanced layout and clarity.

---

## 🖼️ Dashboard Preview
![Power BI Dashboard Screenshot](9c3f3959-77b4-440d-a439-95d972f7a92f.png)

---

## ⚙️ Tools & Technologies
- **Power BI Desktop**  
- **DAX (Data Analysis Expressions)**  
- **Star Schema Modeling**  
- **Data Visualization & Analytics**

---

## 🏁 Conclusion
This Power BI dashboard serves as an end-to-end demonstration of:
- Data modeling best practices  
- DAX measure design  
- Analytical storytelling through visuals  

It empowers stakeholders to monitor performance across **regions, products, and segments**, ensuring data-driven business decisions.

---

### 📚 Author
*Created by Vivek Singh* 
Power BI | Data Analytics | Business Intelligence  

---

### 🏷️ Tags
`#PowerBI` `#DAX` `#DataAnalytics` `#BusinessIntelligence` `#SalesDashboard`

