create database transaction_analysis;
use transaction_analysis;
select * from banking_transactions_usa_2023_2024;

alter table banking_transactions_usa_2023_2024
rename banking_transactions;

select * from banking_transactions;

#Q1. Showing the 1st 10 rows from the table
select * from banking_transactions
LIMIT 10;

#Q2.Find the number of unique customers (account numbers).
SELECT COUNT(DISTINCT Account_Number)
from banking_transactions;

#Q3.Find the number of unique cities where transactions occurred.
SELECT count(DISTINCT city)
from banking_transactions;

#Q4.Find the number of unique merchant names
SELECT count(DISTINCT merchant_name)
from banking_transactions;

#Q5 Find the total transaction amount.
SELECT round(sum(transaction_amount),2) as total_transaction
from banking_transactions;

#Q6 Find the total average amount.
SELECT round(avg(transaction_Amount),2) as avg_amnt
from banking_transactions;

#7 Find the minimum and maximum transaction amount.
select max(transaction_amount) as max_amount,
min(transaction_Amount) as min_amount
from banking_transactions;

#8 Count the number of credit and debit transactions.
SELECT transaction_type, count(*)
from banking_transactions
group by transaction_type;

#9.Find the total transaction amount by category.
SELECT category,sum(transaction_Amount) as total_amount
from banking_transactions
group by category
order by total_amount desc limit 5;

-- CUSTOMER ANALYSIS
#Q10. Find the average income of customers.
SELECT avg(customer_income)
from banking_transactions;

#11. Find the average age of customers.
SELECT avg(customer_age)
from banking_transactions;

#11. Count customers by gender.
select customer_gender,count(*)
from banking_transactions
group by customer_gender;

#12. Find the total transaction amount by occupation.
select customer_occupation, round(sum(transaction_Amount),2)
from banking_transactions
group by customer_occupation
order by round(sum(transaction_Amount),2) desc;

#13. Find the top 10 accounts by total spending.
select account_number, sum(transaction_amount)
from banking_transactions
group by account_number
order by sum(transaction_amount) desc 
limit 10;

-- FRAUD AND RISK ANALYSIS
#14. Count the number of fraud transactions.
select count(*)
from banking_transactions
where (fraud_Flag) = "yes";

SELECT Fraud_Flag, COUNT(*)
FROM banking_transactions
GROUP BY Fraud_Flag;

#15. Find total transaction amount for fraud vs non-fraud.
SELECT Fraud_Flag, SUM(Transaction_Amount)
FROM banking_transactions
GROUP BY Fraud_Flag;

#16.Find the average transaction amount for fraud transactions.
select avg(transaction_Amount)
from banking_transactions
where fraud_flag = "yes";

#17. Find fraud transactions by payment method.
select payment_method,sum(transaction_amount) as fraud_amount
from banking_transactions
where fraud_flag = "yes"
group by payment_method
order by fraud_amount desc;

#18. Find fraud transactions by city.
select city, sum(transaction_amount) as fraud_amount
from banking_transactions
where fraud_flag = "yes"
group by city
order by fraud_amount desc;

-- ADVANCED SQL QUERIES
#19. Rank Customers by spending
SELECT account_number,
sum(transaction_amount) as total_spent,
rank() over(order by sum(transaction_amount) desc) as spending_rank
from banking_transactions
group by account_number;

#20. Running total of transactions by date.
select 
transaction_date,
transaction_amount,
sum(transaction_amount) over(order by transaction_date) as running_total
from banking_transactions;

#21. Find top 3 transactions in each city.
select *
from(
select * ,
rank() over (partition by city order by transaction_Amount desc )as rnk
from banking_transactions) t
where rnk <= 3;

#22.Customer segmentation based on spending.
select 
account_number,
sum(transaction_amount) as total_spent,
case 
when sum(transaction_Amount) > 3000 then "high value"
when sum(transaction_amount) > 1000 then "medium value"
else "Low Value"
END as customer_segment
from banking_transactions
group by account_number;

#23. Find monthly transaction totals.
select 
month(transaction_date) as month,
sum(transaction_amount) as total_amount
from banking_transactions
group by month
order by month;

#24. Detect Unusual High Transactions Compared to Customer Average
select 
account_number,
transaction_id,
transaction_amount,
avg(transaction_Amount) over(partition by account_number) as avg_customer_amount
from banking_transactions
where transaction_amount >
      (select avg(transaction_amount)
      from banking_transactions);
      
#25. Customer Income vs Transaction Spending Ratio
select 
account_number,
customer_income,
sum(transaction_amount) as total_spent,
sum(transaction_amount)/customer_income as spending_ratio
from banking_transactions
group by account_number, customer_income
order by spending_ratio desc;

#26. Top merchant category per city
select *
from(
select
city,
category,
sum(transaction_amount) as total_Spending,
rank() over(partition by city order by sum(transaction_amount) desc) as rnk
from banking_transactions
group by city,category
)t
where rnk = 1;

#27.Fraud Rate by payment
select
payment_method,
count(*) as total_transaction,
sum(case when fraud_flag = "yes" then "1" else 0 end) as fraud_transactions,
(sum(case when fraud_flag = "yes" then "1" else 0 end) / count(*))*100 as fraud_rate_percentage
from banking_transactions
group by payment_method
order by fraud_rate_percentage desc;

#Loyalty Points Efficiency Analysis
SELECT
Account_Number,
SUM(Loyalty_Points_Earned) AS total_points,
SUM(Transaction_Amount) AS total_spent,
SUM(Loyalty_Points_Earned)/SUM(Transaction_Amount) AS points_per_dollar
FROM banking_transactions
GROUP BY Account_Number
ORDER BY points_per_dollar desc;

SELECT
Transaction_Date,
COUNT(*) AS number_of_transactions,
SUM(Transaction_Amount) AS daily_transaction_value
FROM banking_transactions
GROUP BY Transaction_Date
ORDER BY Transaction_Date;













