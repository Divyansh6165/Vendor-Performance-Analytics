# Procurement & Inventory Analytics

## 📌 Project Overview

An end-to-end data analytics project focused on evaluating procurement efficiency, vendor performance, sales contribution, inventory movement, and product profitability.

The project integrates Python, SQL, SQLite, Pandas, NumPy, Seaborn, SciPy, Excel, and Power BI to process procurement, sales, inventory, pricing, and vendor invoice data and derive insights for business decision-making.

The analysis explores three key business areas:

- **Procurement Efficiency:** Understanding vendor contribution, purchasing patterns, and procurement concentration.
- **Inventory Management:** Evaluating inventory movement, turnover, and capital tied up in unsold stock.
- **Sales & Profitability:** Examining sales contribution, product performance, and profit margins.

## 🎯 Business Objectives

The analysis addresses the following business questions:

1. Which vendors contribute the most to overall sales?
2. Which brands generate the highest revenue?
3. How is procurement distributed across vendors, and where are dependencies concentrated?
4. Does bulk purchasing result in lower unit purchase prices?
5. Which products and vendors are associated with low inventory turnover?
6. How much working capital is tied up in unsold inventory?
7. Which low-sales products generate relatively higher profit margins?
8. Are profit margins significantly different between high-sales and low-sales product groups?
9. Which areas offer opportunities for procurement cost and inventory optimization?

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Data cleaning, exploratory data analysis, and feature engineering |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical computations |
| SQL | Data transformation, joins, and aggregation |
| SQLite | Database storage and querying |
| Seaborn & Matplotlib | Exploratory data visualization |
| SciPy | Statistical analysis and hypothesis testing |
| Excel | Supporting data analysis and review |
| Power BI | Interactive dashboards and business reporting |

## 📊 Dataset

The analysis uses six datasets covering different aspects of procurement, sales, inventory, pricing, and vendor transactions.

| Dataset | Description |
|---|---|
| `begin_inventory.csv` | Opening inventory records |
| `end_inventory.csv` | Closing inventory records |
| `purchases.csv` | Vendor purchase transactions |
| `purchase_prices.csv` | Product pricing and purchase volume information |
| `sales.csv` | Sales transaction records |
| `vendor_invoice.csv` | Vendor invoice and freight information |

The datasets were consolidated into a vendor-brand-level analytical dataset containing **10,692 records**.

*Note: The raw CSV files are not included in this repository.*

## 🔄 Project Workflow

The project follows an end-to-end analytics workflow:

```text
Raw CSV Datasets
       ↓
Data Ingestion
       ↓
SQLite Database Creation
       ↓
SQL Joins & Aggregations
       ↓
Vendor-Brand Summary Dataset
       ↓
Data Cleaning & Preparation
       ↓
Exploratory Data Analysis
       ↓
Feature Engineering
       ↓
Statistical Analysis
       ↓
Business Insights
       ↓
Power BI Dashboard
```

## 📈 Key Areas of Analysis

- **Vendor Performance:** Vendor contribution, procurement concentration, and purchasing patterns.
- **Purchasing Efficiency:** Bulk purchasing behaviour and unit purchase price analysis.
- **Inventory Management:** Inventory turnover, stock movement, and working capital exposure.
- **Sales Contribution:** Vendor and brand-level sales performance.
- **Product Profitability:** Revenue contribution and profit margin comparisons.
- **Statistical Analysis:** Examination of differences in profitability across product groups.

## 🎯 Business Value

The analysis provides a structured view of procurement and inventory performance, helping identify potential opportunities to improve supplier evaluation, purchasing efficiency, inventory utilization, and product-level profitability.

## Project Attribution

This repository documents my implementation and learning from an existing procurement analytics case study. The project concept and underlying dataset are not original to this repository. Credit and a link to the original source should be provided here.
