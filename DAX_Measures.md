# 📊 E-Commerce Sales & Customer Intelligence Dashboard

## Overview

Business Intelligence portfolio project built using **Power BI, Power
Query, DAX, and Excel** to transform 1M+ e-commerce transactions into
actionable business insights.

## Tech Stack

-   Power BI
-   Power Query
-   DAX
-   Microsoft Excel

## Data Preparation

-   Removed duplicate and invalid records
-   Removed administrative/accounting transactions
-   Standardized data types
-   Created `Total Amount`
-   Appended yearly datasets

## Core DAX Measures

``` dax
Total Revenue =
SUM(Data[Total Amount])

Total Orders =
DISTINCTCOUNT(Data[Invoice])

Total Customers =
DISTINCTCOUNT(Data[Customer ID])

Returning Customers =
COUNTROWS(
FILTER(
SUMMARIZE(Data,Data[Customer ID],"Orders",DISTINCTCOUNT(Data[Invoice])),
[Orders]>1))

Repeat Customer Rate =
DIVIDE([Returning Customers],[Total Customers],0)

Revenue per Customer =
DIVIDE([Total Revenue],[Total Customers],0)

Average Order Value =
DIVIDE([Total Revenue],[Total Orders],0)
```

## Dashboard KPIs

-   Total Revenue
-   Total Orders
-   Total Customers
-   Returning Customers
-   Repeat Customer Rate
-   Revenue per Customer
-   Average Order Value
-   Monthly Revenue Trend
-   Monthly Orders Trend
-   Top/Bottom Products
-   Top/Bottom Countries
-   Customer Purchase Categories

## Business Value

The dashboard enables stakeholders to monitor business performance,
identify revenue-driving products, understand customer purchasing
behavior, and support strategic decision-making.

## Author

Business Intelligence Portfolio Project
