# SIGO E-Commerce Analytics

### End-to-End Data Analytics & Business Intelligence Project

An end-to-end e-commerce analytics project focused on data cleaning, exploratory data analysis, SQL querying, and interactive business intelligence dashboards.

## Project Overview

The project analyses an e-commerce dataset containing **20,000 rows and 15 columns** covering orders, customers, products, payments, delivery times, and customer ratings.

The project is divided into two phases:

- **Phase 1:** Data Analysis using Python, Pandas, NumPy, and MySQL.
- **Phase 2:** Business Intelligence and Dashboard Development using Power BI.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- MySQL
- Microsoft Power BI
- DAX
- Jupyter Notebook

## Phase 1: Data Analysis

The first phase focused on understanding and preparing the dataset.

### Key Activities

- Dataset inspection and exploration.
- Identification of missing values.
- Duplicate record checking.
- Data cleaning and missing-value recovery.
- Exploratory Data Analysis (EDA).
- Numerical validation using NumPy.
- SQL queries for business analysis.

### Key Findings

- Original dataset: 20,000 rows and 15 columns.
- Original missing cells: 30,000.
- Fully duplicated rows: 0.
- Missing numerical values were recovered where sufficient information was available.
- Final cleaned dataset: 20,000 rows and 15 columns.

## Phase 2: Business Intelligence with Power BI

The second phase focused on transforming the analysis into an interactive business dashboard.

### Dashboard Components

- Total Sales
- Total Orders
- Total Quantity
- Average Order Value
- Sales by Product Category
- Monthly Sales Trends
- Order Status Distribution

### Interactive Features

- Payment Method slicer
- Customer Location slicer
- Product Category slicer

## Key Business Insights

- Grocery recorded the highest sales amount among product categories.
- Bangalore recorded the highest sales amount among the analysed locations.
- Card was the most frequently recorded payment method.
- The average customer rating was approximately 2.99 out of 5.
- The average recorded delivery time was approximately 5.47 days.

**Note:** Total Sales represents recorded order amounts across all order statuses, including returns and cancellations. It should not be interpreted as net revenue or profit.

## Project Deliverables

| File | Description |
|---|---|
| `Sigo_Ecommerce_Project_Phase_1.ipynb` | Python analysis notebook |
| `SIGO_Ecommerce_Analysis.sql` | SQL analysis queries |
| `SIGO_Ecommerce_Phase_1_Final_Report.docx` | Phase 1 report |
| `SIGO_Phase_1_EDA_Dashboard.png` | Phase 1 EDA dashboard |
| `SIGO_Ecommerce_Final_Presentation.pptx` | Project presentation |
| `SIGO_Ecommerce_Phase_2.pbix` | Power BI report file |
| `SIGO_Phase_2_Dashboard.pdf` | Dashboard PDF export |
| `SIGO_Phase_2_Project_Report.docx` | Phase 2 report |

## Project Workflow

1. Dataset Collection and Inspection
2. Data Cleaning and Preparation
3. Exploratory Data Analysis
4. SQL-Based Data Analysis
5. Power BI Dashboard Development
6. Business Insights and Reporting

## Limitations

- Some missing values could not be reliably recovered.
- Certain numerical recoveries relied on the assumption that Total Amount = Product Price × Quantity.
- Records with missing dates could not be included in monthly trend analysis.
- Recorded sales amounts do not represent net revenue or profit.

## Dataset Availability

The cleaned dataset is not included in this public repository. The project notebooks and reports document the analysis, subject to applicable data-sharing permissions.

## Author

**Mohd Rahil**

Data Analytics | Python | SQL | Power BI

---

*This project demonstrates an end-to-end data analytics workflow, from raw data inspection and preparation to business intelligence reporting.*
