# Task 1: Data Immersion & Wrangling

Cleaned and prepared a sales dataset of 1,000 orders using Python and Pandas.

## Files
| File | Description |
|---|---|
| Clean_Data_Task1.ipynb | Data profiling and cleaning code |
| cleaned_sales_data.csv | Final dataset (1,000 rows, 18 columns) |
| data_dictionary.md | Meaning of each column |

## Problems found and fixes
| Problem | Count | Fix |
|---|---|---|
| Missing Age | 20 | Filled with the median and marked |
| Missing City | 13 | Filled with "Unknown" |
| Wrong Order_ID | 8 | Corrected using row order |
| Order_Date stored as text | All rows | Converted to date |
| Total_Sales outliers | 19 | Marked, not removed |

No fully duplicated rows were found.

## New columns
Age_Imputed, Is_Outlier, Month, Quarter, Day_Name, Age_Group

## How to run
1. Open the notebook in Google Colab.
2. Upload ApexPlanet_DataAnalytics_Dataset.xlsx.
3. Click Runtime > Run all.

## Limitation
52 Customer_IDs have more than one customer name. This was not fixed because the correct name is unknown.
