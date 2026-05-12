# Online Retail Sales Analysis 📊

## Project Overview

This project involves a comprehensive data analysis of a UK-based online retail dataset. The goal is to transform raw transactional data into actionable business insights using **Python**. By analyzing revenue trends, product performance, and customer behavior, this project provides strategic recommendations to drive business growth.

## 📈 Key Business Questions Answered

1. **Top Revenue Drivers:** Which products are the "stars" of the inventory?
2. **Sales Trends:** How do sales fluctuate monthly and hourly?
3. **Regional Performance:** Which countries offer the highest growth potential?
4. **Efficiency Metrics:** What is the Average Order Value (AOV) across different markets?

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:** - `Pandas`: Data cleaning and manipulation.
* `Matplotlib` & `Seaborn`: Advanced data visualization.
* `Datetime`: Time-series analysis.



## 📂 Data Cleaning Process

To ensure the accuracy of the analysis, the following steps were taken:

* **Missing Data:** Handled null values in `Description` and `CustomerID`.
* **Cancellations:** Filtered out transactions with negative quantities and unit prices (returns).
* **Type Conversion:** Converted `InvoiceDate` from string to datetime objects for accurate trend analysis.
* **Feature Engineering:** Created a `Revenue` column ($Quantity \times UnitPrice$).

## 📊 Visual Insights

### 1. Monthly Revenue Trend

The data reveals strong seasonality, with a massive peak in **November** (Q4), driven by holiday shopping.

### 2. Regional Performance

While the **United Kingdom** represents the largest volume of sales, countries like the **Netherlands** and **Australia** show a significantly higher **Average Order Value (AOV)**, suggesting they are primary markets for wholesale buyers.

### 3. Hourly Customer Activity

Most purchasing activity occurs between **10:00 AM and 3:00 PM**, peaking at 10:00 AM.

## 💡 Strategic Recommendations

* **Inventory Management:** Increase stock levels for top-selling items (like the Regency Cakestand) starting in August to prepare for the November peak.
* **Marketing Timing:** Schedule promotional emails for **Thursday mornings at 9:00 AM** to capture the peak daily and hourly shopping windows.
* **VIP Program:** Focus retention efforts on the top 20 "Whale" customers who contribute a disproportionate share of total revenue.

## 🚀 How to Run the Analysis

1. Clone the repository:
```bash
git clone https://github.com/your-username/online-retail-analysis.git

```


2. Ensure you have the dataset `online_retail.csv` in the root folder.
3. Install dependencies:
```bash
pip install pandas seaborn matplotlib

```


4. Run the script:
```bash
python sales_analysis.py

```



---

