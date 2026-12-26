# Retail Store Sales — Data Cleaning & Exploratory Analysis

An end-to-end Python data analytics project using **pandas**, **matplotlib**, and **seaborn** to clean, recover missing values, and extract business insights from 12,575 retail transactions.

## Dataset
- **Source:** [Retail Store Sales: Dirty for Data Cleaning](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning) (Kaggle)
- **Raw Shape:** 12,575 rows × 11 columns
- **Cleaned Shape:** 11,971 rows × 14 columns (95.2% retained; 604 unrecoverable rows dropped)

## Data Cleaning Highlights
Instead of dropping all incomplete rows, missing data was recovered logically:
- **`Price Per Unit` (609 missing → 0):** Back-calculated using `Total Spent / Quantity`.
- **`Item` (1,213 missing → 0):** Mapped using a `(Category, Price Per Unit) -> Item` lookup dictionary built after price recovery.
- **`Quantity` & `Total Spent` (604 missing):** Dropped only the 604 rows missing *both* values simultaneously (unrecoverable mathematically).
- **`Discount Applied` (4,199 missing → 0):** Explicitly labeled as `"Unknown"` instead of guessing `True`/`False`, preserving statistical honesty (~1/3 of the dataset).
- **Date Engineering:** Converted `Transaction Date` to `datetime` and extracted `Year`, `Month`, and `Day of Week`.

## Key Business Insights
- **Overall KPIs:** **$1,552,071.00** total revenue across **11,971 orders** and **66,276 units sold** (**$129.65** AOV).
- **Top Categories:** **Butchers** leads revenue (**$208,118.00**, **$139.12** AOV), while **Furniture** leads unit volume (**8,462 units**, **1,525 orders**).
- **Channel Split:** **Online** slightly edges out **In-store** (**$791,401.00** vs. **$760,670.00**).
- **Time Trends:** Full-year revenue peaked in **2024 ($524,881.00)**. **2025 ($25,548.50)** is partial (January 2025 only) and excluded from the monthly trend chart. **Friday** is the highest-grossing day (**$232,786.00**), while **Monday** is the lowest (**$213,090.50**).
- **Payment & Discounts:** Payment methods are evenly split across both channels (Cash slightly ahead). Discounted orders show nearly identical AOV (**$130.49**) and average quantity (**5.53**) compared to non-discounted orders (**$129.95**, **5.58**).

📄 **[Read the full Project Report (PDF)](reports/retail_store_sales_report.pdf)**

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook retail_sales_analysis.ipynb
