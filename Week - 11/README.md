Week 11 – Automobile Data Analysis

 Project Overview

This project focuses on data cleaning, preprocessing, feature engineering, and statistical analysis of the Automobile Dataset using Python.

The main objective is to clean automobile data, handle missing values, create new features, and analyze vehicle performance based on different automobile characteristics.

 Dataset

Dataset Name: Automobile_data.csv

The dataset contains automobile information such as:

- Make
- Fuel Type
- Body Style
- Engine Location
- Horsepower
- Engine Size
- Curb Weight
- City MPG
- Highway MPG
- Price

 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

 Tasks Performed

1. Data Loading and Exploration

- Imported required Python libraries.
- Loaded the automobile CSV dataset.
- Displayed first and last five records.
- Checked dataset dimensions and column names.
- Examined dataset information and statistical summary.
- Identified categorical and numerical columns.

2. Data Cleaning

- Checked missing values.
- Replaced '?' values with NaN.
- Converted important columns into numeric data types.
- Handled missing values using median imputation.
- Filled missing values based on automobile make and overall median.

3. Data Type Conversion

Converted the following columns into appropriate data types:

- Horsepower
- Peak RPM
- Price
- Bore
- Stroke

4. Feature Engineering

Power-to-Weight Ratio

Created a new feature to calculate the relationship between horsepower and curb weight.

Formula:

"(horsepower / curb-weight) * 1000"

Combined MPG

Created a new feature by calculating the average of city MPG and highway MPG.

Formula:

"(city-mpg + highway-mpg) / 2"

5. Grouping and Aggregation

Body Style Analysis

Grouped automobile data by body style and calculated the average of:

- Horsepower
- Engine Size
- Curb Weight
- Price
- Combined MPG

Engine Location Analysis

Grouped automobile data by engine location and calculated the average of:

- Horsepower
- Engine Size
- Curb Weight
- Price

6. Final Data Validation

- Checked missing values.
- Verified data types.
- Checked duplicate records.
- Displayed the final cleaned dataset.
- Checked the final dataset dimensions.

 Key Analysis

- Automobile performance analysis.
- Power-to-weight ratio calculation.
- Fuel efficiency analysis using Combined MPG.
- Average price comparison across body styles.
- Engine performance comparison based on engine location.

 Project Files

File Name| Description
"Week_11_DV.ipynb"| Jupyter Notebook
"week_11_dv.py"| Python source code
"Automobile_data.csv"| Original dataset
"automobile_cleaned.csv"| Cleaned output dataset

 Output

The cleaned automobile dataset is exported as:

"automobile_cleaned.csv"

 Conclusion

This project demonstrates automobile data cleaning, preprocessing, feature engineering, and statistical analysis using Python. It helps understand automobile performance, fuel efficiency, and pricing based on different vehicle characteristics.

---

Week 11 – Data Visualization & Analysis
