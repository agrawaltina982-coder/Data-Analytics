# Data Dictionary: Sales Dataset (1,000 rows)

## Original columns
| Column | Type | Meaning | Business relevance |
|---|---|---|---|
| Order_ID | Text | Order number | Identifies each sale |
| Order_Date | Date | Date of the order | Trends and seasonality |
| Customer_ID | Text | Customer code | Repeat-purchase analysis |
| Customer_Name | Text | Customer name | Reference only; one name appears under several IDs |
| Age | Number | Customer age in years | Age targeting |
| Gender | Category | Male / Female | Customer segmentation |
| City | Category | Customer city | Regional performance |
| Product | Category | Item sold | Best and worst sellers |
| Category | Category | Product group | Category revenue |
| Quantity | Integer | Units bought (1-10) | Demand |
| Unit_Price | Decimal | Price of one unit (currency not stated) | Pricing |
| Total_Sales | Decimal | Quantity x Unit_Price | Revenue |

## Columns added by cleaning
| Column | Type | Meaning | Business relevance |
|---|---|---|---|
| Age_Imputed | True/False | Age was missing and filled with the median | Shows which ages are estimates |
| Is_Outlier | True/False | Unusually high Total_Sales (IQR rule) | Finds high-value orders |
| Month | Text | Month of the order | Monthly trends |
| Quarter | Text | Quarter of the order (Q1-Q4) | Quarterly reporting |
| Day_Name | Text | Weekday of the order | Planning staff and offers |
| Age_Group | Category | 18-25, 26-35, 36-45, 46-55, 56+ | Targeting campaigns |
