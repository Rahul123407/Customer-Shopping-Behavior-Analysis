# Customer-Shopping-Behavior-Analysis
Analyzed 3,900 customer transactions from a retail dataset to understand how demographics, discounts, and subscriptions influence purchasing behavior. The goal was to identify high-value customer segments, optimize marketing strategies, and improve retention using real business-style data analysis.
⚙️ Workflow

1. Data Preparation (Python)

Loaded and cleaned raw CSVs using pandas and numpy.

Handled missing review ratings with median imputation.

Created new features like age_group and purchase_frequency_days.

Validated data consistency and standardized columns.

2. Data Analysis (SQL)

Loaded cleaned data into PostgreSQL.

Wrote SQL queries to analyze:

Revenue by gender and age group

Top-rated products

High-spending discount users

Subscription vs non-subscription behavior

Customer segmentation (New, Returning, Loyal)

3. Dashboard (Power BI)

Built a dynamic dashboard showing:

Revenue and purchase breakdowns

Customer segments and loyalty metrics

Product and shipping preferences

Discount impact on sales

Enabled management to explore KPIs and trends interactively.

📈 Key Insights

45% of total revenue came from subscription customers.

Female customers generated slightly higher revenue than males.

Express shipping customers spent 12% more per purchase.

Loyal customers (15%) accounted for most repeat transactions.

🧠 Business Impact

Identified high-value customer groups for targeted marketing.

Recommended expanding loyalty and subscription programs.

Suggested optimizing product positioning for top-rated items.

🧰 Tech Stack

Languages: Python, SQL
Libraries: Pandas, NumPy, Matplotlib
Database: PostgreSQL
BI Tool: Power BI
Other Tools: GitHub, Excel

📂 Repository Structure
├── data/                     # Raw & cleaned datasets
├── notebooks/                # Jupyter notebook for Python analysis
├── sql/                      # SQL queries for business questions
├── dashboard/                # Power BI (.pbix) file
├── reports/                  # Project report and PPT
└── README.md                 # Project documentation

🧾 Deliverables

Cleaned dataset and database integration

SQL analysis scripts

Power BI dashboard

Final business report & presentation
