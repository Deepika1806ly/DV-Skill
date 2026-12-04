# Week 09 – House Sales Data Cleaning and Preprocessing

## Project Overview
This project focuses on cleaning and preprocessing the House Sales Dataset using Python. It performs data inspection, handles missing values, removes duplicate records, converts date columns, creates new features, and identifies price outliers.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset
**Dataset Name:** KC House Sales Dataset

The dataset contains house sales information, including:
- Price
- Bedrooms
- Bathrooms
- Living Area
- Lot Area
- Year Built
- Year Renovated
- Sale Date

## Project Steps

1. Imported the required Python libraries.
2. Loaded the house sales dataset using Pandas.
3. Inspected the dataset using head(), tail(), info(), describe(), and shape.
4. Checked missing values and duplicate records.
5. Converted the date column into datetime format.
6. Extracted sale year, month, and day.
7. Removed duplicate records.
8. Converted numerical columns into numeric data types.
9. Handled missing values in important columns.
10. Created new features such as property age and renovation status.
11. Calculated price per square foot.
12. Identified price outliers using the IQR method.
13. Saved the cleaned dataset as a CSV file.

## Output
The final cleaned dataset is saved as:

`House_Sales_Data_Cleaned_Week_09.csv`

## Conclusion
The project successfully performs data cleaning and preprocessing on the House Sales Dataset. It prepares the data for further analysis by handling missing values, removing duplicates, creating useful features, and identifying outliers.
