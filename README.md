🛒 Instacart Market Basket Analysis
Overview
This project explores customer purchasing behavior using the Instacart dataset — a real-world collection of grocery orders containing information about 478,952+ orders across multiple datasets (orders, products, aisles, departments, and order items).
The goal was to clean the data, uncover shopping patterns, and answer key business questions about when, what, and how frequently customers buy groceries.

Tools & Libraries

Python — core language
Pandas — data manipulation and cleaning
Matplotlib — data visualization


Skills Demonstrated

Data cleaning (handling missing values, duplicates, type conversions)
Exploratory Data Analysis (EDA)
Multi-table merging and aggregation
Data visualization with labeled, titled bar charts and histograms


Dataset
Five interconnected CSV files:
FileDescriptioninstacart_orders.csvOrder-level data (user, day, hour, days since prior order)order_products.csvProduct-level data per order (product ID, cart order, reorder flag)products.csvProduct names and IDsaisles.csvAisle names and IDsdepartments.csvDepartment names and IDs

Data Cleaning

Filled missing product_name values (isolated to aisle 100 / department 21 — the "missing" category) with 'unknown'
Left days_since_prior_order as NaN for first-time orders — logically correct since no prior order exists
Replaced missing add_to_cart_order values (items placed 65th or later in cart) with 999 as a sentinel value, then cast to integer
Removed duplicate rows across all datasets
Standardized product_name to lowercase for consistent duplicate detection


Key Questions & Findings
🕐 When do people shop?

Most orders are placed between 9 AM and 5 PM
Peak shopping hours are 10 AM and 3 PM
Sunday and Monday are the busiest shopping days

📅 Wednesday vs. Saturday Shopping Patterns

Both days show similar overall distributions, concentrated in late morning to early afternoon
Wednesdays show a small dip between 11 AM–1 PM, possibly due to lunch breaks
Saturday activity extends slightly later into the afternoon

⏳ How long between orders?

Most customers wait 2 to 10 days between orders
The most common interval is 7 days — weekly grocery runs are the norm
Smaller spikes at 14, 21, and 28 days reflect bi-weekly and monthly shoppers
A notable spike at exactly 30 days may indicate subscription/auto-order customers

👤 Orders per customer

Most customers have placed between 1 and 10 orders
Order counts drop sharply after just 1 order, suggesting many one-time users

🥦 Top 20 Most Popular Products

The most frequently ordered items are almost entirely produce and dairy
Reflects customer preference for fresh, perishable groceries

🔁 Top 20 Most Reordered Products

Produce and dairy also dominate reorders — consistent with their perishable nature
Customers reliably return for fresh staples like bananas, strawberries, and milk

🛍️ Items per Order

Most orders contain 5 to 6 items
The majority of orders fall between 1 and 20 items

📊 Reorder Rates

Calculated per product: the proportion of a product's orders that were reorders
Calculated per customer: the proportion of each customer's cart that consists of previously ordered items

🥇 First Items Added to Cart

Identified the top 20 products customers add to their cart first, revealing shopping priorities and habits


How to Run

Clone the repository
Open instacart_analysis_clean.ipynb in Jupyter Notebook or JupyterLab
Update the dataset file paths if running locally (datasets are loaded from /datasets/)
Run all cells in order


Project Status
Completed as part of the TripleTen Machine Learning & AI Bootcamp — Data Analysis sprint.
