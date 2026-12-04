#  Automobile Data Analysis and Visualization

##  Project Overview

This project focuses on analyzing automobile data using Python and data visualization techniques. It explores the relationship between automobile pricing, engine performance, fuel efficiency, vehicle specifications, and manufacturers.

The project uses data analysis and visualization libraries to identify patterns, compare automobile features, and understand competitive market positioning across different automobile manufacturers.

##  Objectives

- Analyze automobile data using Python.
- Understand the relationship between horsepower and vehicle price.
- Study the relationship between engine size and city fuel efficiency.
- Compare automobile prices across different body styles.
- Analyze pricing based on fuel type and engine type.
- Identify correlations between technical specifications.
- Compare automobile manufacturers based on average price and performance.
- Evaluate the relationship between vehicle performance and fuel efficiency.
- Generate a Competitive Market Positioning Report.

##  Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Google Colab / Jupyter Notebook** – Development environment

##  Dataset

**Dataset Name:** Automobile Cleaned Dataset (`automobile_cleaned.csv`)

The dataset contains automobile information, including:

- Manufacturer (Make)
- Price
- Horsepower
- Engine Size
- Fuel Type
- Engine Type
- Body Style
- City MPG
- Highway MPG
- Combined MPG
- Curb Weight
- Wheel Base
- Length, Width and Height
- Power-to-Weight Ratio

##  Data Analysis Process

The project includes the following analysis steps:

1. Loaded the cleaned automobile dataset using Pandas.
2. Displayed the first five records.
3. Checked dataset dimensions and column names.
4. Identified numerical and categorical columns.
5. Examined additional calculated features such as Combined MPG and Power-to-Weight Ratio.
6. Performed statistical analysis and data visualization.
7. Generated manufacturer-level summaries.
8. Created a Competitive Market Positioning Report.

##  Data Visualizations

This project includes the following visualizations:

### 1. Horsepower vs Price Analysis
- Uses a scatter plot.
- Analyzes the relationship between horsepower and automobile prices.
- Differentiates vehicles based on fuel type.

### 2. Engine Size vs City MPG
- Uses a scatter plot.
- Examines the relationship between engine size and city fuel efficiency.
- Compares different fuel types.

### 3. Price Distribution Across Body Styles
- Uses a box plot.
- Compares automobile prices across different body styles.

### 4. Fuel Type and Engine Type Pricing Analysis
- Uses a bar plot.
- Compares average automobile prices based on fuel type and engine type.

### 5. Technical Specification Correlation Heatmap
- Uses a correlation heatmap.
- Identifies relationships between automobile technical specifications.
- Includes engine size, horsepower, curb weight, dimensions, MPG, power-to-weight ratio and price.

### 6. Average Automobile Price by Manufacturer
- Uses a bar plot.
- Compares average automobile prices across manufacturers.
- Displays manufacturers according to average price.

### 7. Performance vs Fuel Efficiency Analysis
- Uses a scatter plot.
- Examines the relationship between horsepower and combined MPG.
- Represents curb weight through bubble size and fuel type through different colors.

### 8. Competitive Market Positioning Report
Generates a report containing:
- Introduction
- Dataset Overview
- Pricing Analysis
- Engine Performance
- Fuel Efficiency
- Brand Positioning
- Technical Specifications
- Conclusion

##  Brand-Level Analysis

The project groups automobile data by manufacturer and calculates:

- Average Price
- Average Horsepower
- Average Engine Size
- Average Combined MPG

This analysis helps compare automobile manufacturers based on pricing, performance and fuel efficiency.

##  How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone <your-repository-url>
```

**Step 2:** Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

**Step 3:** Place the `automobile_cleaned.csv` dataset in the appropriate location.

**Step 4:** Open the Jupyter Notebook or Python file using Jupyter Notebook, Google Colab or a compatible Python environment.

**Step 5:** Update the dataset file path according to your system.

**Step 6:** Run all cells to generate the analysis and visualizations.

##  Project Structure

```text
Automobile-Data-Analysis/
│
├── automobile_data_dv_week_12.py
├── Automobile_Data_DV_Week_12.ipynb
├── automobile_cleaned.csv
└── README.md
```

##  Expected Outcome

The project provides insights into:

- Automobile pricing patterns.
- Engine performance and horsepower relationships.
- Fuel efficiency across different engine sizes.
- Price variations across body styles.
- Technical specification correlations.
- Manufacturer-level pricing and performance comparisons.
- Competitive market positioning of automobile brands.

##  Project Information

**Project Name:** Automobile Data Analysis and Visualization  
**Domain:** Data Analysis and Data Visualization  
**Week:** Week 12  
**Programming Language:** Python

---

⭐ If you find this project useful, feel free to star this repository!
