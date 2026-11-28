# Australian-Real-Estate-Analysis
An end-to-end data analysis of an Australian property dataset (about 5,000 records), built with Python (pandas, seaborn) in a Microsoft Fabric notebook.
- Note: This is a practice dataset. The values look synthetic (very even spread, almost no relationships between columns), so the findings describe this dataset only, not the real Australian property market.
# Objective

- Clean the data, explore how property price relates to the other columns, create new features, and present the findings with charts.
# Dataset

- Table aus_real_estate in the Fabric Lakehouse Aus_real_state17 (10 columns).

 | Column |	Description|
|Price	|Property price|
|Bedrooms|	Number of bedrooms|
|Bathrooms	|Number of bathrooms|
|SqFt	|Floor area in square feet|
|City|	Adelaide, Brisbane, Melbourne, Perth, Sydney|
|State	|NSW, QLD, SA, VIC, WA|
|Year_Built|	Year of construction (1950 to 2022)|
|Type|	House, Apartment, Townhouse|
|Garage|	0 or 1|
|Lot_Area|	Land area|

# Tools

## Python, pandas, NumPy, Matplotlib, Seaborn, Microsoft Fabric (PySpark notebook and Lakehouse)

# Workflow
- Load and inspect: shape, data types, summary statistics, duplicate check, unique values per column.
# Clean the data:
- Filled missing numeric values with the median and missing text values with the mode.
- Removed impossible values (price, SqFt or lot area of 0 or less, and build years after 2026).
- Removed price outliers with the IQR method.
# Feature engineering: created new columns.
| New column |	How it was made|
|Price_per_SqFt|	Price divided by SqFt|
|Property_Age|	2026 minus Year_Built|
|Total_Rooms	|Bedrooms plus Bathrooms|
|Has_Garage	|Yes if Garage is above 0, otherwise No|
|Decade_Built	|Year_Built grouped into decades|
|Price_Band	Price |split into Low, Medium and High (three equal groups)|

# Exploratory data analysis: average price by city, type and bedrooms, price per SqFt by city, a City by Type pivot table, the 10 highest-priced properties, and a correlation matrix.
# Visualization: bar chart of average price by city (see Charts below).
# Key Findings
- The dataset has about 5,000 records and 10 columns, with no duplicate rows.
- [N] missing values were filled, and [N] rows remained after removing impossible values and price outliers.
- Price has almost no linear relationship with any numeric column. Every correlation with Price is between -0.02 and +0.02 (Bedrooms -0.008, Bathrooms -0.009, SqFt +0.002, Year_Built -0.015, Garage +0.004, Lot_Area -0.013).
- Average price is similar across all five cities. [Add the highest and lowest city and the gap between them.]
- Property types are evenly split: Apartment 1,692, Townhouse 1,689 and House 1,619 records (before cleaning).
- State is not linked to City. Each city appears in all five states about 170 to 220 times, so the State column was treated as unreliable and was not used for conclusions.

<img width="943" height="618" alt="Screenshot 2026-11-28 004500" src="https://github.com/user-attachments/assets/b9f87f17-1ab4-4007-bebb-0d2a378dd79e" />


# Limitations
- The data appears synthetic, so there are no strong price drivers to find.
- The City and State columns do not match each other.
- Results should not be used to make real property decisions.







