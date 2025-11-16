# customer_behaviour_analysis
Analyzed customer shopping data with Excel, Python (Jupyter), adminpg2 for SQL, Power BI for dashboards, and GitHub for version control. Delivered insights on purchase patterns, top products, and trends to drive strategic business actions.
Customer Shopping Behaviour Analysis 
🔍 Overview
This project analyzes customer shopping behaviour using a combination of Python (Jupyter Notebook), SQL (PostgreSQL/MySQL), Power BI, and Gamma PPT.
The goal is to understand purchasing trends, customer segments, product performance, and factors influencing revenue.
The project follows a complete analytics workflow:
Loading and exploring the dataset
Cleaning & preparing data
Running SQL queries for deeper insights
Creating visualizations and a dashboard
Generating a final business report

📂 Dataset Information

The dataset used: customer_shopping_behavior.csv
Contains detailed customer-level transactional data.
Dataset Shape
Rows: ~3,900
Columns: 17
Key Columns
Column Name	Description
Customer_ID	Unique customer identifier
Age	Age of customer
Gender	Male/Female
Item_Purchased	Product purchased
Category	Clothing, Footwear, Accessories, etc.
Purchase_Amount (USD)	Order value
Review_Rating	Customer product rating
Size, Color, Season	Item attributes
Shipping_Type	Express, Free Shipping, etc.
Discount_Applied	Yes/No
Promo_Code_Used	Yes/No
Subscription_Status	Subscribed or Not
Location	Customer location
Previous_Purchases	Number of past purchases

🔧 Tools & Technologies Used
1. Python
Jupyter Notebook
Pandas


2. SQL
PostgreSQL (pgAdmin)
MySQL

3. Business Intelligence
Power BI (Dashboard)
Gamma (Automated PPT Generation)

🧪 Project Steps (End-to-End)
1. Loading the Dataset
In Jupyter Notebook:
import pandas as pd
df = pd.read_csv("customer_shopping_behavior.csv")
df.head()

2. Exploratory Data Analysis (EDA)
Checked null values
Summary statistics
Distribution of variables
Revenue trends
Correlation analysis

3. Data Cleaning
Removed duplicates
Standardized column names
Handled missing values
Converted data types
Created age groups and customer segments

4. SQL Analysis (PostgreSQL/MySQL)
Executed analytical SQL queries to answer key business questions such as:
Total revenue by gender
High-value customers using discounts
Top-rated products
Shipping method comparison
Subscriber vs non-subscriber spending
Product categories with most discounted orders
Customer segmentation
Loyalty & repeat purchase behaviour
Revenue by age group

5. Power BI Dashboard
Created an interactive dashboard covering:
Total customers
Average review rating
Average purchase amount
Subscription vs non-subscription insights
Revenue by category
Sales by category
Revenue by age group
Sales by age group
Filters for category, gender, shipping type, etc.

6. Gamma PPT (Final Report)
Generated a professional business presentation summarizing:
Key insights
Trends
Opportunities
Recommendations

📊 Power BI Dashboard Highlights
Key insights from the dashboard:
3.9K customers in the dataset
Average review rating: 3.75
Average purchase amount: $59.76
73% non-subscribers, 27% subscribers
Clothing generates the highest revenue

Young adults contribute the largest sales volume & revenue

Standard shipping dominates volume, but Express orders show higher purchase amounts
