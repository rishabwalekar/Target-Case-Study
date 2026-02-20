🛒 Target E-commerce SQL Case Study (Business Analytics Project)

This project analyzes Target’s Brazilian e-commerce dataset using SQL to understand customer behavior, sales trends, delivery performance, and payment patterns.
The objective is to generate business insights and provide actionable recommendations for improving operations and customer experience.

📂 Dataset Overview

The dataset contains multiple relational tables:

customers → customer location details

orders → order timestamps & delivery dates

order_items → freight cost & item price

payments → payment values, type & installments

The project focuses on analyzing customer purchasing behavior across Brazil. 

Target_Case_Study

🔍 Exploratory Analysis
Customer Distribution

Orders placed from 50 different cities

Customers spread across multiple Brazilian states 

Target_Case_Study

Order Time of Day

Customer order activity:

Dawn (0–6 hrs)

Morning (7–12 hrs)

Afternoon (13–18 hrs)

Night (19–23 hrs)

➡️ Most orders placed in the Afternoon 

Target_Case_Study

📈 Order Trend Analysis
Growth Over Years

Orders consistently increased year-over-year indicating platform growth. 

Target_Case_Study

Monthly Pattern

Highest orders: November 2017

No strong seasonality due to missing comparable yearly months 

Target_Case_Study

🌎 State-wise E-commerce Evolution

Monthly order count calculated per state

Customer distribution analyzed across states

Helps identify high demand regions 

Target_Case_Study

💰 Revenue & Cost Analysis
Order Price

Calculated for each state:

Total order value

Average order value

Freight Cost

Calculated:

Total freight value

Average freight value per state 

Target_Case_Study

Yearly Cost Increase

Computed % increase in order cost from 2017 → 2018 (Jan–Aug) 

Target_Case_Study

🚚 Delivery Performance Analysis
Delivery Time

Calculated:

delivery_time = delivered_date − purchase_date
estimated_gap = delivered_date − estimated_delivery_date

Target_Case_Study

Freight Analysis

Top 5 Highest Avg Freight States:

RR, PB, RO, AC, PI

Lowest Avg Freight States:

SP, PR, MG, RJ, DF 

Target_Case_Study

Delivery Speed

States with slowest delivery:

AP, RR, PE, PI, CE

Fastest delivery compared to estimate:

AM, AC, AP, PA, RS 

Target_Case_Study

💳 Payment Behavior Analysis
Payment Types (Monthly)

UPI

Credit Card

Debit Card

Voucher

Analyzed month-on-month usage of each payment method 

Target_Case_Study

Installment Purchases

Calculated number of orders paid in single installment 

Target_Case_Study

🛠️ Skills Used

SQL Joins (Inner Join)

Aggregations (SUM, AVG, COUNT)

Window Functions

Date Functions

Case Statements

CTEs (WITH Clause)

Business KPI Analysis

🎯 Project Outcome

This project helps business teams:

Identify peak order times

Understand regional demand

Optimize delivery logistics

Reduce freight cost

Improve payment experience
