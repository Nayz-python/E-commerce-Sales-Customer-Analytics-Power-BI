# E-commerce-Sales-Customer-Analytics-Power-BI
End-to-end 3-page Power BI analytics report analyzing E-Commerce sales performance, revenue leakage, customer retention, and product inventory health using custom DAX measures and a relational star schema.


# E-Commerce Sales, Customer Retention & Inventory Analytics

Hi! This is a three-page Power BI project I built to analyze sales realization, repeat customer behavior, and inventory health across an Indian e-commerce dataset. Instead of stopping at simple revenue totals, I designed the report to answer practical business questions—like how much money is lost to discounts, whether loyalty tiers actually drive repeat orders, and which products are close to running out of stock.

---

## Data Architecture & Modeling

To keep calculations fast and accurate across all three pages, I structured the raw CSV files into a clean **Star Schema** in Power BI:

![data model schema](images/data-model-%20schema.PNG)

* **Fact Table (`SALES`):** Stores order-level transactions, quantities, gross revenue, net revenue, coupon codes, payment modes, and order dates.
* **Dimension Tables (`CUSTOMERS` & `PRODUCTS`):** Connected to `SALES` via one-to-many (`1:*`) relationships using `CUSTOMER_ID` and `PRODUCT_ID` so every slicer filters all visuals dynamically.
* **Currency & Data Prep:** Standardized all pricing metrics into Indian Rupees (`₹`) and resolved data type mismatches in Power Query before building DAX measures.

---

## Project Overview

This project covers the complete reporting workflow from raw tables to an interactive executive report:

1. **Data Cleaning & Modeling:** Shaped `SALES`, `CUSTOMERS`, and `PRODUCTS` tables in Power Query and built a relational star schema.
2. **Custom DAX Calculations:** Wrote measures for **Net Revenue**, **Revenue Leakage**, **Repeat Customer Rate %**, **Revenue per Customer**, **Weighted Product Rating** (`SUMX`), and a calculated column for **Stock Status**.
3. **Interactive Visual Storytelling:** Designed a cohesive three-page report with dynamic slicers (`Category`, `Brand`, `State`, `Loyalty Tier`) and top-N filtering.

**Core Skills Used:**
* Power BI Desktop
* DAX (Data Analysis Expressions)
* Power Query (ETL & Data Cleaning)
* Star Schema Data Modeling
* KPI Design & Business Storytelling

---

## Power BI Business Analytics Dashboard

This report is split into three focused pages, each built to give a clear view of a different part of the business:

* **Executive Sales Overview**
* **Customer Retention & Behavior**
* **Products & Inventory Performance**

### 1. Executive Sales Overview

![Sales Overview](images/Sales%20Overview.PNG)

* **Revenue Leakage Tracking:** Compares Gross Revenue against Net Realized Revenue so stakeholders can clearly see how much margin is lost to discounts and cancellations.
* **Coupon & Payment Insights:** Evaluates how promo codes (`No Coupon`, `SAVE10`, `FLAT50`, `DIWALI100`) and payment modes impact order volume and Average Order Value (AOV).
* **Geographic Performance:** Highlights top revenue-contributing states to support regional sales and logistics planning.

---

### 2. Customer Retention & Behavior

![Customers Retention](images/Customers%20Retention.PNG)

* **Repeat Buyer Health:** Tracks **Repeat Customer Rate %**, **Orders per Customer**, and **Revenue per Customer (ARPU)** to distinguish one-time discount shoppers from loyal buyers.
* **Loyalty Tier Breakdown:** Measures revenue share across `Platinum`, `Gold`, and `Silver` tiers to check how heavily the business relies on top-tier members.
* **Age-Group Spending:** Compares total spend and per-customer value across age brackets to identify the strongest demographic segments.

---

### 3. Products & Inventory Performance

![Products Inventory](images/Products%20Inventory.PNG)

* **Review-Weighted Rating:** Uses a review-weighted DAX formula (`SUMX` of rating × total reviews divided by total reviews) so products with only a handful of reviews do not skew true customer satisfaction.
* **Category Discount Dependency:** Pairs category net revenue with average discount percentage to spot categories that depend heavily on markdowns to sell.
* **Inventory Stock Health:** Groups every SKU into `Healthy Stock`, `Low Stock (<10 units)`, and `Out of Stock` to highlight replenishment priorities early.

---

## Business Objective

The goal of this report is to help decision-makers move from raw transactional spreadsheets to clear, everyday actions:

* Identify where discounts are eroding net revenue without lifting basket size.
* Understand which customer segments and loyalty tiers generate lasting repeat business.
* Spot low-stock products and low-rated categories before they hurt customer experience.

**Explore the Report Files:**
* [View Interactive Power BI File (.pbix) & PDF Report](BI%20Report/)
* [View Project Datasets](Dataset/)

---

## About Me

Hi! I'm a B.Sc.Graduate & I really enjoy building clean, practical dashboards that turn messy data into clear & actionable insights. and super passionate about data & its tools.

feel free to connect with mee on the following platforms:
* **GitHub:** [github.com/Nayz-python](https://github.com/Nayz-python)
* **LinkedIn:** [https://www.linkedin.com/in/nayz077]
* **Email:** [nayeemazafar03@gmail.com]

---
