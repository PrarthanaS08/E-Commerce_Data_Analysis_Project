# E-Commerce_Data_Analysis_Project
End-to-end E-Commerce data analysis on the Online Retail dataset using Python, Pandas, and NumPy. Includes data cleaning, feature engineering, customer/product/time analysis, advanced aggregations, and business-ready Excel reports.
---

## 📊 Dataset Information

**Dataset:** Online Retail Dataset  



---

## 🎯 Project Tasks

### **PART A: Initial Data Exploration**

**Task 1:** Load the dataset and display basic information about its structure.

**Task 2:** Show the first 15 and last 15 records.

**Task 3:** Display a random sample of 20 transactions.

**Task 4:** Find out how many rows and columns are in the dataset.

**Task 5:** List all column names.

**Task 6:** Check the data type of each column.

**Task 7:** Get a statistical summary of all numerical columns.

---

### **PART B: Data Quality Assessment**

**Task 8:** Identify which columns have missing values and how many.

**Task 9:** Find out how many transactions have missing CustomerID.

**Task 10:** Check if there are any duplicate rows in the dataset.

**Task 11:** Identify transactions where Quantity is less than or equal to zero.

**Task 12:** Find transactions where UnitPrice is zero or negative.

**Task 13:** Identify how many invoice numbers start with the letter 'C'.

**Task 14:** Check if the Description column has any leading or trailing spaces.

---

### **PART C: Data Cleaning**

**Task 15:** Remove all rows where CustomerID is missing.

**Task 16:** For missing product descriptions, fill them with "Unknown Product".

**Task 17:** Remove all duplicate transactions.

**Task 18:** Remove transactions where Quantity is less than or equal to zero.

**Task 19:** Remove transactions where UnitPrice is less than or equal to zero.

**Task 20:** Remove all cancelled transactions (invoices starting with 'C').

**Task 21:** Change the column name "Description" to "ProductName".

**Task 22:** Ensure the InvoiceDate column is in proper date-time format.

**Task 23:** Convert CustomerID to integer type.

**Task 24:** Reset the index after all cleaning operations.

---

### **PART D: Feature Creation**

**Task 25:** Create a new column called "TotalPrice" that represents the total value of each transaction.

**Task 26:** Extract the year from InvoiceDate and store it in a new column "Year".

**Task 27:** Extract the month from InvoiceDate and store it in a new column "Month".

**Task 28:** Extract the day from InvoiceDate and store it in a new column "Day".

**Task 29:** Extract the hour from InvoiceDate and store it in a new column "Hour".

**Task 30:** Create a column "DayOfWeek" showing which day of the week the transaction occurred.

**Task 31:** Create a column "Quarter" showing which quarter (Q1, Q2, Q3, Q4) the transaction belongs to.

**Task 32:** Create a column "RevenueCategory" with three levels:
- "Low" for transactions under £10
- "Medium" for transactions between £10 and £100
- "High" for transactions above £100

**Task 33:** Create a column "OrderSize" with three levels:
- "Small" for Quantity less than 5
- "Medium" for Quantity between 5 and 20
- "Large" for Quantity greater than 20

**Task 34:** Create a column that shows the length of each product name.

---

### **PART E: Text Data Processing**

**Task 35:** Convert all product names to uppercase.

**Task 36:** Remove any extra spaces from the Country column.

**Task 37:** Find all products that contain the word "BAG" in their name.

**Task 38:** Find all products whose names start with "WHITE".

**Task 39:** Find all products whose names end with "HOLDER".

**Task 40:** Replace "United Kingdom" with "UK" in the Country column.

**Task 41:** Replace "EIRE" with "Ireland" in the Country column.

---

### **PART F: Data Selection and Filtering**

**Task 42:** Select only the columns: InvoiceNo, ProductName, Quantity, UnitPrice, Country.

**Task 43:** Display transactions from Germany only.

**Task 44:** Display transactions where Quantity is greater than 50.

**Task 45:** Display transactions where UnitPrice is between £5 and £10.

**Task 46:** Display transactions from France with Quantity greater than 20.

**Task 47:** Display transactions from December 2010.

**Task 48:** Display transactions that occurred on weekends.

**Task 49:** Display the top 10 transactions by TotalPrice.

**Task 50:** Display the bottom 15 transactions by TotalPrice.

**Task 51:** Find all transactions from either UK, Germany, or France.

**Task 52:** Find transactions where TotalPrice is above the 95th percentile.

---

### **PART G: Sorting Operations**

**Task 53:** Sort the entire dataset by InvoiceDate in ascending order.

**Task 54:** Sort the dataset by TotalPrice in descending order.

**Task 55:** Sort by Country (ascending) and then by TotalPrice (descending).

**Task 56:** Find the 20 highest-value transactions.

**Task 57:** Find the 20 lowest-value transactions (excluding returns).

---

### **PART H: Aggregation and Summary Statistics**

**Task 58:** Calculate the total revenue generated across all transactions.

**Task 59:** Calculate the average transaction value.

**Task 60:** Find the maximum and minimum transaction values.

**Task 61:** Calculate the total number of unique customers.

**Task 62:** Calculate the total number of unique products sold.

**Task 63:** Find out how many unique countries are represented in the data.

**Task 64:** Calculate the average number of items per transaction.

**Task 65:** Find which product appears most frequently in transactions.

---

### **PART I: Country-wise Analysis**

**Task 66:** Calculate total revenue for each country.

**Task 67:** Find the top 10 countries by total revenue.

**Task 68:** Calculate the number of transactions per country.

**Task 69:** Calculate the average transaction value for each country.

**Task 70:** Find which country has the highest average order value.

**Task 71:** Calculate the total quantity of products sold to each country.

**Task 72:** Find the country with the most unique customers.

---

### **PART J: Time-based Analysis**

**Task 73:** Calculate total revenue for each month.

**Task 74:** Find which month had the highest sales.

**Task 75:** Calculate revenue for each quarter.

**Task 76:** Calculate the number of transactions per day of the week.

**Task 77:** Find which day of the week has the highest average revenue.

**Task 78:** Calculate hourly sales patterns (revenue by hour of day).

**Task 79:** Compare sales between 2010 and 2011.

**Task 80:** Calculate month-over-month revenue growth rate.

---

### **PART K: Customer Analysis**

**Task 81:** Calculate total spending for each customer.

**Task 82:** Find the top 20 customers by total spending.

**Task 83:** Calculate the number of transactions per customer.

**Task 84:** Find the average order value for each customer.

**Task 85:** Identify customers who have made only one purchase.

**Task 86:** Find customers who spent more than £10,000 in total.

**Task 87:** Calculate the average number of days between purchases for each customer.

---

### **PART L: Product Analysis**

**Task 88:** Find the top 20 products by revenue.

**Task 89:** Find the top 20 products by quantity sold.

**Task 90:** Calculate the average price for each product.

**Task 91:** Find products that have been sold to more than 10 different countries.

**Task 92:** Identify the most expensive and cheapest products.

---

### **PART M: Advanced Grouping**

**Task 93:** Calculate total revenue by Country and Year.

**Task 94:** Calculate average transaction value by Country and Quarter.

**Task 95:** Find the number of transactions by Country and Month.

**Task 96:** Calculate total revenue by Day of Week and Hour.

**Task 97:** For each country, calculate the sum, mean, maximum, and minimum TotalPrice.

**Task 98:** For each customer, calculate their total spending, number of orders, and average order value.

**Task 99:** For each product, calculate total quantity sold and total revenue generated.

---

### **PART N: Creating Summary Reports**

**Task 100:** Create a summary table showing monthly sales for each country (countries as rows, months as columns).

**Task 101:** Create a summary showing average quantity purchased by country and quarter.

**Task 102:** Create a table showing the count of transactions in each RevenueCategory by Country.

---

### **PART O: Data Transformation**

**Task 103:** Add a column to each row showing what percentage of the monthly total revenue that transaction represents.

**Task 104:** Add a column showing each customer's ranking based on their total spending.

**Task 105:** Add a column showing the cumulative revenue over time.

---

### **PART P: Combining Analysis**

**Task 106:** Split the dataset into two parts: 2010 data and 2011 data. Then combine them back together vertically.

**Task 107:** Create separate datasets for UK and non-UK transactions. Combine them back horizontally with appropriate labeling.

---

### **PART Q: External Data Integration**

**Task 108:** Create a new dataset with customer information (make up data):
- CustomerID, CustomerName, MembershipLevel (Bronze/Silver/Gold), JoinDate

**Task 109:** Combine this customer dataset with your sales data to show customer names and membership levels in transactions.

**Task 110:** Create a product categories dataset (make up data):
- StockCode, Category (e.g., Home, Kitchen, Gift, etc.)

**Task 111:** Combine the sales data with product categories to analyze which categories generate the most revenue.

**Task 112:** Perform an analysis that shows total revenue by MembershipLevel.

**Task 113:** Show which product categories are most popular in each country.

---

### **PART R: NumPy Operations**

**Task 114:** Extract Quantity and UnitPrice as arrays and perform element-wise multiplication.

**Task 115:** Create an array of 1000 random transaction IDs.

**Task 116:** Generate 50 equally spaced price points between £0 and £500.

**Task 117:** Create a matrix representing 12 months and 7 product categories filled with zeros.

**Task 118:** Extract quantities greater than 100 from the Quantity array.

**Task 119:** Calculate the square root of all UnitPrice values.

**Task 120:** Find the 25th, 50th, and 75th percentiles of TotalPrice.

**Task 121:** Round all UnitPrice values to the nearest integer.

**Task 122:** Find positions where Quantity is maximum.

**Task 123:** Calculate the correlation between Quantity and UnitPrice.

**Task 124:** Normalize the TotalPrice column (subtract mean, divide by standard deviation).

**Task 125:** Split the Quantity array into 4 equal parts.

---

### **PART S: Export and Documentation**

**Task 126:** Save your cleaned dataset to a CSV file.

**Task 127:** Save your cleaned dataset to an Excel file.

**Task 128:** Create an Excel file with multiple sheets:
- Sheet 1: Full cleaned data
- Sheet 2: Country-wise summary
- Sheet 3: Monthly revenue trends
- Sheet 4: Top 50 customers

**Task 129:** Export the pivot table from Task 100 to Excel.

**Task 130:** Create a text file documenting all the insights you discovered from this analysis.

---
