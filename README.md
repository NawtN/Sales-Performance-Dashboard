# 📊 Sales Performance Dashboard (Power BI)

An interactive, clean, and executive-level Power BI dashboard designed to analyze overall sales performance, category dynamics, and product-level volume trends over time.

---

## 📌 Project Overview
The goal of this project is to transform raw sales transaction records into actionable business insights. It provides decision-makers with a high-level view of key metrics (KPIs) alongside interactive visual breakdowns by time, product categories, and individual items.

---

## 📸 Dashboard Preview
![Sales Performance Dashboard](Sales_Dashboard_Preview.png)

---

## 📁 Data Architecture & Modeling (Data Normalization)
To optimize performance and reduce redundancy, the dataset was structured into a Star Schema using a One-to-Many relationship between dimension and fact tables:

1. `Fact_Sales` (Fact Table):
   - Contains transactional records and measures (`Transaction_ID`, Customer_Name, Product_Name, Quantity, `Transaction_Date`).
2. `Dim_Products` (Dimension Table):
   - Contains descriptive product metadata (`Product_Name`, Product_Category, `Unit_Price`).

---

## 🧹 Data Cleaning & Transformation (Power Query)
The raw dataset underwent several transformation steps in Power Query to ensure data integrity:
- Data Type Formatting: Converted Transaction_Date to Date format, Quantity to Whole Number, and text fields to String.
- Text Normalization: Applied Trimmed Text and Capitalized Each Word to resolve whitespace issues and inconsistent capitalization across text columns.
- Column Pruning: Removed redundant columns (`Product_Category`, `Unit_Price`) from the fact table (`Fact_Sales`) to normalize the schema.
- Handling Values: Replaced missing/null values and filtered out irrelevant records to ensure accurate aggregation.

---

## 🧮 DAX Measures & Calculations
Row-level sales values and overall aggregations were calculated using DAX (Data Analysis Expressions):

- Row-Level Total Sales (Calculated Column):
  Total_Sales = Fact_Sales[Quantity] * RELATED(Dim_Products[Unit_Price])
  *Fetches the unit price from Dim_Products via the active relationship and calculates total revenue per transaction line.*

---

## 📊 Dashboard Features & Visualizations

### 1. Executive KPI Cards
- Total Sales: Aggregated overall revenue (`41K`).
- Total Units Sold: Total quantity of products sold (`155`).
- Total Orders: Count of unique transactions (`47`).
- Top Selling Product: Dynamically identifies the best-performing item (`Notebook`).

### 2. Interactive Visual Breakdown
- Sales Trend Over Time (Line Chart): Tracks monthly revenue performance from January to June.
- Sales By Category (Donut Chart): Visualizes revenue distribution across product categories (*Electronics*, *Office Supplies*, *Furniture*).
- Units Sold By Product (Clustered Bar Chart): Ranks products by volume sold.
- Product Details Table: Tabular view showing unit prices and categories.
- Category Slicers: Interactive side navigation bar allowing dynamic filtering across the entire report.

---

## 🎨 UI/UX & Design Considerations
- Executive Layout: Clean, modern card-based interface with rounded borders and a soft contrast background.


---

## 🚀 How to Open and Use the Report
1. Download and install Power BI Desktop.
2. Clone this repository or download the .pbix file.
3. Open Sales_Performance_Dashboard.pbix in Power BI Desktop to interact with the visualizations and filters.

---

## 🛠️ Tools & Technologies Used
- Power BI Desktop
- Power Query Editor (ETL Process)
- DAX (Data Analysis Expressions)
- Data Modeling (Star Schema Architecture)
