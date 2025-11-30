🛍️ Customer Shopping Behavior Analysis: End-to-End Data Analytics Project
📜 Overview

This project implements an end-to-end data analysis pipeline to **understand customer purchasing habits** and identify key segments driving revenue. The process covers data cleaning, data warehousing using SQL, and developing an interactive dashboard for strategic decision-making.

| Metric | Insight |
| :--- | :--- |
| **Total Customers** | 3.9K |
| **Avg. Purchase** | $59.76 |
| **Top Age Group** | Young Adults generate the highest revenue. |

-----

## 🛠️ Tools and Technologies

| Category | Tool/Language | Purpose |
| :--- | :--- | :--- |
| **Programming** | **Python** (Pandas, SQLAlchemy) | Data cleaning, EDA, Feature Engineering. |
| **Data Storage** | **PostgreSQL** | Relational Database for structured storage and complex querying. |
| **Analysis** | **SQL** | Performing advanced analytical queries (e.g., Segmentation, Top-N). |
| **Visualization** | **Power BI** | Creating an interactive, drill-down dashboard. |

-----

## ⚙️ Key Project Steps

1.  **Data Loading & EDA (Python):** Initial dataset loaded into Pandas DataFrame.
2.  **Data Cleaning & Feature Engineering:**
      * Column names converted to **snake\_case** (`purchase_amount_usd`, `customer_id`) for standardization.
      * **New Feature 1:** `age_group` column created using `pd.qcut` for customer segmentation (Young Adult, Adult, Middle-aged, Senior).
      * **New Feature 2:** `purchase_frequency_days` calculated based on the purchase frequency category.
      * Redundant columns (`promo_code_used`) dropped.
3.  **Data Warehousing (PostgreSQL):** The cleaned DataFrame was successfully loaded into the `customer` table in the PostgreSQL database.
4.  **Advanced SQL Analysis:** 10 analytical queries were executed to derive key insights, including top products, revenue by gender, and discount effectiveness.
5.  **Dashboard Development (Power BI):** Data connected to Power BI and key metrics (KPIs) and visual reports created.

-----

## 📊 Dashboard Insights (Power BI)

The dashboard provides a holistic view of customer behavior, revealing:

  * **Age Group Contribution:** **Young Adults** are the highest revenue-generating segment.
  * **Revenue by Category:** Clothing is the highest-selling category, followed by Accessories.
  * **Key Metrics:** Total Customers (3.9K), Average Purchase Amount ($59.76), and Average Review Rating (3.75).
  * **Segmentation:** Filters allow dynamic analysis by Gender, Subscription Status, Category, and Shipping Type.



-----

## ▶️ How to Run the Project Locally

To replicate this analysis, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone [your-repo-link]
    ```
2.  **Setup Environment:**
      * Install Python dependencies (Pandas, SQLAlchemy, Psycopg2).
      * Set up a PostgreSQL server locally (`customer_behavior` database).
3.  **Run Jupyter Notebook:** Execute the notebook sequentially to:
      * Load and clean the data.
      * Create the `age_group` and `purchase_frequency_days` features.
      * Upload the final clean data to PostgreSQL.
4.  **Analyze in Power BI:** Open the provided Power BI file and refresh the data source (ensure PostgreSQL is running).
