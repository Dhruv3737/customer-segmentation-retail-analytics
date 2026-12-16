<img width="982" height="712" alt="Clustered" src="https://github.com/user-attachments/assets/f24bd160-3406-46bd-990e-76aadbd4ee18" />
<img width="1057" height="730" alt="CS Dashboard_Final" src="https://github.com/user-attachments/assets/02cbfb2d-9eb6-4239-ab2d-6bbfec3c29c7" />
<img width="1057" height="730" alt="CS Dashboard_Final" src="https://github.com/user-attachments/assets/592ff963-91d2-4144-9770-ddb1a6d2870c" />
# customer-segmentation-retail-analytics
End-to-end customer segmentation and retail analytics using MySQL, Python, and Power BI
# Customer Segmentation & Retail Analytics (`CDACL-002`)

An end-to-end customer segmentation and retail analytics project built using **MySQL**, **Python** (data preparation & clustering), and **Power BI Desktop** to uncover spending patterns, discount impact, payment preferences, and customer satisfaction gaps across retail segments.

---

## Executive Summary & Key KPIs

- **Total Revenue:** `$996.38K` (`PurchaseAmountUSD`)
- **Total Customers:** `3.9K` (`CustomerID`)
- **Average Order Value (AOV):** `$255.48`
- **Average Review Rating:** `3.03 / 5.0`

---

## Customer Segments Overview

The analysis highlights clear behavioral differences across customer clusters:

- **High-Spend Dissatisfied VIPs:** Highest average spend (`~$390`) paired with the lowest average rating (`~1.81`)—a high-priority retention and service-recovery segment.
- **Loyal Premium Seniors:** Strong average spend (`~$293`) with the highest customer satisfaction (`~4.30` average rating).
- **Happy Young Shoppers:** Solid engagement and healthy satisfaction (`~3.99` average rating) with moderate average spend (`~$223`).
- **Low-Spend At-Risk Customers:** Lower average spend (`~$120`) and below-average satisfaction (`~1.97` rating), signaling churn risk if not targeted effectively.

---

## Key Insights

1. **VIP Retention Opportunity:** High-spending customers (`High-Spend Dissatisfied VIPs`) generate top average order values but experience low ratings, making proactive support and product quality checks critical to protect revenue.
2. **Satisfaction Benchmark:** `Loyal Premium Seniors` demonstrate the strongest rating (`4.30`), offering a clear reference point for loyalty and service standards.
3. **Demographic & Channel Mix:** Customers aged **36–50 (Middle Age)** lead total revenue contribution across payment methods (`Cash`, `Credit Card`, `Debit Card`, `PayPal`, `UPI`), followed by **51+ (Seniors)**.
4. **Category & Discount Performance:** Revenue is well-distributed across **Clothing**, **Accessories**, **Home Decor**, **Electronics**, and **Sports**, allowing targeted promotion strategies rather than blanket discounting.

---

## Dashboard Views & Visuals

- **KPI Summary Strip:** Total Revenue (`996.38K`), Customer Count (`3.9K`), Average Spend (`255.48`), and Average Review Rating (`3.03`).
- **Spend & Rating by Customer Segment:** Combo chart comparing average purchase amount (bars) against average review rating (line).
- **Revenue by Category & Discount:** Clustered column chart comparing revenue with and without discounts (`DiscountApplied`) across product categories.
- **Customers by Segment:** Donut chart showing customer volume and share (`3.9K` total) across segments.
- **Revenue by Age & Payment:** Stacked horizontal bar chart breaking down revenue by age group and payment method.

---

## Tech Stack & Workflow

1. **Data Extraction & SQL:** Queried and validated retail/customer records in **MySQL**.
2. **Data Processing & Clustering (Python):** Cleaned data, engineered features, and generated segmented customer data (`clustered_customers.csv`) using **Pandas**, **NumPy**, and **Scikit-learn**.
3. **Interactive Visualization (Power BI Desktop):** Built a clean single-page executive dashboard with custom KPI cards, combo visuals, and interactive cross-filtering.

---

## Repository Structure

```text
├── data/
│   └── clustered_customers.csv
├── notebooks/
│   └── customer_segmentation.ipynb
├── sql/
│   └── retail_analysis_queries.sql
├── dashboard/
│   └── customer_segmentation_dashboard.pbix
├── presentation/
│   └── customer_segmentation_presentation.pptx
└── README.md<img width="1057" height="730" alt="CS Dashboard_Final" src="https://github.com/user-attachments/assets/3dbc1317-0dc1-4231-a2ee-cfdc82dd3be3" />
[shopping_trend.csv](https://github.com/user-attachments/files/36450029/shopping_trend.csv)
[full-data.csv](https://github.com/user-attachments/files/36450028/full-data.csv)
[customer-seg.ipynb](https://github.com/user-attachments/files/36450023/customer-seg.ipynb)
<img width="1696" height="992" alt="customer-data-sql" src="https://github.com/user-attachments/assets/b79c599c-2d8d-4d49-b6a2-8d53dbac30e2" />


<img width="1057" height="730" alt="CS Dashboard_Final" src="https://github.com/user-attachments/assets/5214cff2-0b7e-4c6c-897f-f69ea44f9f3f" />
[clustered_customers.csv](https://github.com/user-attachments/files/36450008/clustered_customers.csv)
<img width="982" height="712" alt="Clustered" src="https://github.com/user-attachments/assets/389192b9-997a-4dfd-8e38-1fac6ad8f767" />

