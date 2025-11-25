Overview 
The dataset provided has the details of an E-Commerce platform. It includes three sheets. 
First sheet ORDERS has details about the orders placed online and has following columns.
-Order ID 
-Order Date 
-Ship Date 
-Customer Name 
-Country 
-Region 
-Category 
-Sub-Category 
-Sales 
-Quantity 
-Discount 
-Profit 
-Order Priority 
Total records:51291
Second Sheet RETURNS has Return Status, Order ID and  Region.
Third Sheet PEOPLE has one representative from each region. 

Describing Each column in Orders Sheet 
1.Order ID 
Total records:51291
Missing values=3296
Missing values has been replaced with “Unknown”

2. Order Date
The column is in Date Format of dd-mm-yyyy.
There are many formatting errors in this column such as 32/13/2020, yyyy-mm-dd and some invalid date entries such as 109-062-015. 
Null values-1704
3. Ship Date 
There are many formatting errors in this column such as 32/13/2020, yyyy-mm-dd and some invalid date entries such as 109-062-015. 
Null values-1716
4. Customer Name 
Customers name has been capitalized using Proper().
Unwanted spaces have been removed using TRIM(CLEAN()).
Non-printable characters has been removed using Substitute().
Null Values has been replaced with “UNKNOWN”
Null Values- 3192
5.Country 
Country Column has been sorted in an alphabetical order.
Unwanted spaces have been removed using TRIM(CLEAN()).
Non-printable characters has been removed using Substitute().
Null Values has been replaced with “UNKNOWN”
Null Values- 3143
6.Region
Region Column has been sorted with respect to Country column.
Unwanted spaces have been removed using TRIM(CLEAN()).
Non-printable characters has been removed using Substitute().
Null Values has been replaced with “UNKNOWN”
Null Values- 626
