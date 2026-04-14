# 🛒 E-Commerce Sales Dashboard using Power BI

## 📌 Project Overview
This project focuses on analyzing an e-commerce sales dataset and building an interactive **Power BI dashboard** to generate meaningful business insights.

The dashboard provides a complete overview of:
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Category-wise Revenue
- Product Performance
- Payment Method Analysis
- Monthly Revenue Trend
- Order Status Distribution

This project highlights skills in **data cleaning, preprocessing, dashboard development, and business insight generation**.

---

## 📂 Dataset Information
The dataset contains **103 records and 11 columns** related to e-commerce transactions.

### Columns Included
- ID
- Customer_Name
- Order_ID
- Order_Date
- Product
- Category
- Quantity
- Price
- Payment_Method
- Status
- Total

---

## 🧹 Data Cleaning & Preprocessing
Before building the dashboard, the dataset was cleaned and preprocessed using Python.

### Data Cleaning Steps Performed
- Removed extra spaces from column names
- Converted `Order_Date` into proper date format
- Converted `Quantity`, `Price`, and `Total` into numeric format
- Handled missing values in category, quantity, price, and total columns
- Recalculated missing total values using quantity × price
- Standardized inconsistent category labels such as:
  - electronics
  - ELECTRONICS
  - electronic
  
  into:
  - Electronics
- Corrected inconsistent values like `sports` and `Sports`
- Prepared the final cleaned dataset for Power BI visualization

---

## 📊 Dashboard Features
The Power BI dashboard includes the following visuals:

### KPI Cards
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value

### Visualizations
- Revenue by Category (Bar Chart)
- Order Status Distribution (Pie Chart)
- Orders by Payment Method (Donut Chart)
- Monthly Revenue Trend (Line Chart)
- Top 5 Products by Revenue (Bar Chart)
- Product Revenue Contribution (Treemap)

---

## 📈 Key Insights
- **100 total orders** were placed by **100 unique customers**
- **Total revenue generated:** ₹138,475
- **Average order value:** ₹1,344
- **Books** is the highest revenue-generating category with **₹41,068.09**
- **Shoes** is the top-performing product with **33 units sold**
- **Shoes generated ₹20,665.95 in revenue**
- **Cash on Delivery** accounts for **33% of total orders**
- **Returned orders account for 27%**, indicating a high return rate
- **June 2025 recorded the highest monthly revenue** of **₹20,653.47**

---

## 🔗 Live Dashboard
**Power BI Dashboard Link:**  
https://app.powerbi.com/groups/me/reports/b7916576-9108-4e18-9dfc-8700b8bae2e3/6cd7cb25695f4e429af2?experience=power-bi

---

## 📄 Dashboard PDF
The final Power BI dashboard has been exported and included in this repository as a **PDF file** for easy viewing and sharing.

---

## 🛠️ Tools & Technologies Used
- Python
- Pandas
- Jupyter Notebook
- Power BI
- GitHub

---

## 🚀 Future Scope
- Customer segmentation analysis
- Sales forecasting dashboard
- Real-time data integration
- Interactive drill-down reports
- Deployment on Power BI Service

---
