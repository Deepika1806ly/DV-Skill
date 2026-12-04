# Week 10 – House Price Data Analysis and Visualization

## Project Overview

This project focuses on analyzing and visualizing house price data using Python. It explores the relationship between property prices and different housing features such as living area, property grade, waterfront status, and geographical location.

The project uses data cleaning, preprocessing, and visualization techniques to understand patterns and trends in house prices.

## Objectives

- Load and explore the house price dataset.
- Understand the structure and statistical summary of the data.
- Clean and preprocess the dataset.
- Handle missing and invalid values.
- Analyze the relationship between living area and house prices.
- Compare house prices across different property grades.
- Analyze the impact of waterfront status on property prices.
- Visualize geographical property price distribution.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

##Dataset

**Dataset Name:** `kc_house_data.csv`

The dataset contains house-related information, including:

- Price
- Living Area (sqft_living)
- Property Grade
- Waterfront Status
- Latitude (lat)
- Longitude (long)

## Project Workflow

### 1. Data Loading
Imported the required Python libraries and loaded the house price dataset using Pandas.

### 2. Data Exploration
Used the following functions to understand the dataset:

- `head()`
- `tail()`
- `info()`
- `describe()`
- `columns`
- `shape`

### 3. Data Cleaning and Preprocessing

- Removed extra spaces from column names.
- Converted important columns into numeric data types.
- Removed missing values from selected columns.
- Filtered out invalid records with non-positive house prices and living areas.

### 4. Data Visualization

Created the following visualizations using Matplotlib and Seaborn:

**1. Living Area vs Property Price**

Used a regression plot to visualize the relationship between living area and property price.

**2. Price Distribution Across Property Grades**

Used a box plot to compare house price distributions across different property grades.

**3. Price by Waterfront Status**

Used a box plot to compare property prices between waterfront and non-waterfront houses.

**4. Geographic Property Price Distribution**

Used a scatter plot with a color bar to visualize property prices based on latitude and longitude.

## Key Learnings

- Understanding and exploring real-world datasets.
- Performing data cleaning and preprocessing.
- Handling missing and invalid values.
- Working with numerical data using Pandas and NumPy.
- Creating statistical visualizations using Matplotlib and Seaborn.
- Understanding relationships between housing features and property prices.

## Project Files

- `week_10.py` – Python source code.
- `Week_10.ipynb` – Jupyter Notebook containing the analysis.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates the process of exploring, cleaning, analyzing, and visualizing house price data using Python. The visualizations help understand how living area, property grade, waterfront status, and geographical location relate to property prices.

It provides practical experience in data analysis and data visualization techniques using Python.


