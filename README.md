# customer_shopping_behavior_analysis

Project Overview
This project analyzes customer shopping behavior using real transactional data to uncover patterns in spending, product preferences, and customer segments.
The analysis combines Python (EDA & cleaning), SQL (data querying), and Power BI (visualization) to deliver actionable business insights and support data-driven decision-making.

📂 Dataset
Dataset contains 3,900 customer transactions
Includes 18 columns covering:
Demographics: Age, Gender, Location, Subscription Status
Purchase Details: Product, Category, Purchase Amount, Season
Customer Behavior: Discounts, Review Ratings, Purchase Frequency
Data Quality:
Missing values found in Review Rating
Handled using median imputation (category-wise)
🧰 Tools & Technologies
Python (Pandas, NumPy) – Data cleaning & EDA
Matplotlib, Seaborn – Data visualization
MySQL / SQL – Data querying & analysis
Power BI – Interactive dashboard
Gamma – Presentation creation
⚙️ Project Workflow
1. Data Cleaning & Preparation (Python)
Converted column names to snake_case
Handled missing values (median imputation)
Removed inconsistencies
Created new features:
age_group
purchase_frequency_days
2. Exploratory Data Analysis (EDA)
Analyzed:
Revenue distribution
Customer demographics
Product category performance
Identified trends using visualizations
3. SQL Analysis
Loaded cleaned dataset into database
Performed:
Aggregations (revenue, average spend)
Customer segmentation queries
Product performance analysis
Ranking using window functions
4. Power BI Dashboard
Built an interactive dashboard with:
KPI Cards (Customers, Avg Purchase, Rating)
Revenue breakdowns
Category insights
Filters (Gender, Subscription, Shipping Type)
5. Reporting & Presentation
Created a structured business report
Designed presentation using Gamma for stakeholder communication
📊 Dashboard Highlights
👥 3.9K Customers analyzed
💰 Avg Purchase: ~$59.76
⭐ Avg Rating: 3.75
Interactive filters for deep analysis
📈 Key Insights
Revenue Insight
Male customers generated 2x more revenue than female customers
Customer Segmentation
80% customers are loyal
18% are returning
Only 2% are new customers
Subscription Insight
Subscribers and non-subscribers have similar average spending
Discount Behavior
839 customers used discounts but still spent above average
Top Categories
Clothing, Footwear, Accessories, Outerwear dominate sales
