
# Sales Data Analysis — Power BI Dashboard

## Project Overview
An end-to-end interactive Power BI dashboard analyzing retail sales performance, customer demographics, product profitability, and promotional discount impact across India (2020–2024). Built to transform raw transactional records into actionable business insights for executive decision-making.

---

## Tech Stack & Skills Used
* **BI & Visualization:** Microsoft Power BI Desktop
* **Data Cleaning & ETL:** Power Query Editor (Data type formatting, column renaming, conditional columns, and profiling)
* **Data Modeling:** Star Schema Architecture (1 Fact Table connected to 4 Dimension Tables + Date Tables)
* **Calculations:** DAX (Data Analysis Expressions) for dynamic KPIs and period comparisons

---

## Data Model & Architecture
The model follows a **Star Schema** design for optimal query performance and clean filtering:
* **Fact Table:** Transactional order records (`Order ID`, `Date`, `CustomerID`, `Product ID`, `PromotionID`, `Units Sold`, `Price Per Unit`, `Discount`, `Total Sales`, `Net Sales`, `Profit`)
* **Dim Customers:** Customer details across Indian cities and states (`Customer ID`, `Customer Name`, `City`, `State`, `Pincode`)
* **Dim Product:** Product catalog across 8 product lines including Electronics, Footwear, Clothing, and Home Appliances (`ProductID`, `Product Name`, `Product Line`, `Price Per Unit (INR)`)
* **Dim Promotion:** Campaign details (`PromotionID`, `Promotion Name`, `Ad Type`, `Coupon Code`, `Discount Percentage`)
* **Date Tables & Measures Table:** Dedicated calendar tables for period-over-period comparisons and a centralized folder for DAX measures

![Data Model](Dashboard%20Screenshots/Screenshot%202026-12-04%20224508.png)

---

## Key Business Insights
* **Overall Performance:** Recorded **3,510 total orders** generating **₹122M in Total Sales** and **₹12.2M in Total Profit** across **7.1K units sold**.
* **Top Performing Products:** **Apple iPhone 14** leads revenue (**₹21.4M**), quantity (**281 units**), and profit (**₹2.14M**), followed by **Apple MacBook Air** (**₹19.6M** sales) and **Sony Bravia 55" TV** (**₹19.4M** sales).
* **Underperforming Products:** Low-ticket personal care and household items such as **Colgate Toothpaste** (**₹0.02M** sales) and **Dove Soap Pack** (**₹0.08M** sales) contribute the least to overall revenue.
* **Promotion Impact:** **Weekend Flash Sale** drove the highest average discount utilization (**23K**), followed by **Clearance Sale** (**18K**), whereas **Festive Diwali** recorded minimal discount impact.
* **Geographic Reach:** Strong order concentration across major metro and tier-2 hubs including **Delhi, Mumbai, Bengaluru, Chennai, Kolkata, Pune, Bhopal, and Nagpur**.

---

## Dashboard Pages Preview

### 1. Executive Overview
Displays total orders, city-wise sales map, promotion category discounts, profit vs. net sales correlation, and multi-year sales trends.
![Overview](Dashboard%20Screenshots/Screenshot%202026-12-04%20222544.png)

### 2. Top & Bottom 5 Product Analysis
Ranks the top 5 and bottom 5 products across three key metrics: Total Sales, Units Sold, and Total Profit.
![Top Bottom 5](Dashboard%20Screenshots/Screenshot%202026-12-04%20223652.png)

### 3. Period-over-Period Comparison
Features dual date slicers (`Date Filter 1` & `Date Filter 2`) to compare Sales, Profit, and Quantity across custom timeframes.
![Comparison](Dashboard%20Screenshots/Screenshot%202026-12-04%20224008.png)

### 4. Edit Interactions & Custom Filtering
Demonstrates controlled visual interactions across independent date ranges for side-by-side KPI benchmarking.
![Edit Interactions](Dashboard%20Screenshots/Screenshot%202026-12-04%20224229.png)

### 5. Detailed Transaction Table View
Provides granular order-level reporting with dynamic slicers for Date, Customer Name, Product Name, and Promotion Name.
![Table Visual](Dashboard%20Screenshots/Screenshot%202026-12-04%20224508.png)

---

## How to Use This Project
1. Download the `Sales DB New.pbix` file from this repository.
2. Open it using **Microsoft Power BI Desktop** (free version).
3. Use the slicers on each report page to filter by date range, customer, product, or promotion campaign.
