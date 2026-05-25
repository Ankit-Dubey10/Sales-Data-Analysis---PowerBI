# 📊 Sales & Profitability Analytics Dashboard

## 📝 Project Overview
This project is an end-to-end Business Intelligence dashboard designed to analyze retail store performance spanning a four-year period (2020–2024). The objective of this project is to transform raw transactional data into actionable insights, helping stakeholders understand product viability, promotional effectiveness, and overall revenue trends.

## 🎯 Business Questions Answered
This dashboard was built to specifically answer the following 8 core business questions:
1. **Which 5 products generate the highest total revenue?**
2. **Which 5 products are severely underperforming in sales?**
3. **What are the top 5 most frequently purchased products (by volume/quantity)?**
4. **Which products are moving the slowest in terms of unit sales?**
5. **Which 5 products drive the highest absolute profit?**
6. **Which 5 products are the least profitable (or causing losses)?**
7. **How does overall profit correlate with net sales across different product categories?**
8. **What are the historical sales trends, and are there identifiable seasonal peaks between 2020 and 2024?**

## 📂 Dataset Details
The analysis is based on a robust store dataset structured into a Star Schema data model to optimize DAX query performance. 
* **Fact Table:** Store Transaction Data (Order ID, Product ID, Net Sales, Profit, Units Sold)
* **Dimension Tables:** * `Dim Product` (Product hierarchies and details)
  * `Dim Customers` (Customer demographics and IDs)
  * `Dim Promotion` (Promotion types, discount percentages, and campaign dates)

## 🛠️ Tools & Technologies Used
* **Microsoft Power BI:** Core dashboard development and interactive visualizations.
* **Power Query:** Data extraction, cleaning, and transformation.
* **DAX (Data Analysis Expressions):** Engineered custom measures for dynamic time-period comparisons, profit calculations, and aggregations.
* **Data Modeling:** Established primary/foreign key relationships between fact and dimension tables.

## 💡 Key Insights & Dashboard Features
- **Performance Polarization:** A clear visualization of Top/Bottom performers allows for immediate identification of products that require strategic review (e.g., Apple iPhone 14 consistently dominates both revenue and profit).
- **Profit Margin Analysis:** The interactive scatter plot (Profit vs. Net Sales) highlights the variance in profit margins, revealing that high sales volume does not uniformly guarantee high profitability.
- **Promotional Impact:** Analyzed 3.51K total orders against active campaigns to determine the average discount by promotion name and its effect on total sales volume.
- **Dynamic Time Filtering:** Built-in slicers enable users to isolate specific date ranges to compare "Total Sales," "Total Profit," and "Total Quantity Sold" across custom comparative periods.
- **Granular Ledger View:** A dedicated transaction page allows for deep dives into individual order metrics, including Customer ID, applied discounts, and price-per-unit.

## ⚙️ How to Explore This Project
1. Clone this repository to your local machine.
2. Ensure you have the latest version of [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
3. Open the `Sales_Analytics_Dashboard.pbix` file.
4. Use the custom date slicers on the report pages to interact with the visualizations.
5. *(Note: Map visualizations are currently disabled to comply with tenant-level security settings regarding third-party geographic data processing, but all core analytical charts remain fully functional).*

## 👨‍💻 Author
**Ankit**
*Data Analytics & Business Intelligence Portfolio Project*
