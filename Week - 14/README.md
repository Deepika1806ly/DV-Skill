#  Hotel Booking Analysis and Visualization

##  Project Overview

This project focuses on analyzing and visualizing hotel booking data using Python. It explores booking cancellation patterns, monthly arrival trends, Average Daily Rate (ADR) fluctuations, and customer booking behavior.

The project uses data analysis and visualization techniques to identify important hotel booking trends, compare hotel performance, and generate meaningful business recommendations for better hotel management.

##  Objectives

- Analyze hotel booking data using Python.
- Understand cancellation rates across different market segments.
- Compare booking cancellation patterns between hotel types.
- Identify monthly hotel arrival trends.
- Analyze monthly Average Daily Rate (ADR) fluctuations.
- Understand the relationship between lead time and booking cancellations.
- Identify peak and lowest arrival months.
- Generate business recommendations based on the analysis.

##  Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Google Colab / Jupyter Notebook** – Development environment

##  Dataset

**Dataset Name:** Cleaned Hotel Bookings Dataset (`cleaned_hotel_bookings.csv`)

This project uses the cleaned hotel booking dataset generated in the previous analysis.

Important dataset columns used include:

- Hotel
- Market Segment
- Is Canceled
- Arrival Date Year
- Arrival Date Month
- Lead Time
- ADR (Average Daily Rate)

##  Data Analysis Process

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the cleaned hotel booking dataset using Pandas.

### 2. Cancellation Rate Analysis
- Grouped booking records by market segment and hotel type.
- Calculated cancellation percentages.
- Compared cancellation rates using a bar chart.

### 3. Monthly Arrival Trend Analysis
- Created an arrival month column using arrival year and month.
- Grouped hotel bookings by arrival month and hotel type.
- Visualized monthly arrival trends using a line chart.
- Identified peak and lowest arrival months.

### 4. Monthly ADR Analysis
- Calculated average daily rates for each arrival month and hotel type.
- Visualized monthly ADR fluctuations.
- Identified the highest and lowest ADR values.

### 5. Lead Time Analysis
- Used a box plot to examine lead time distribution based on cancellation status.
- Calculated the median lead time for cancelled and non-cancelled bookings.

### 6. Business Recommendations
Generated recommendations based on the analysis to improve hotel booking and revenue management.

##  Data Visualizations

This project includes five major analysis outputs:

### 1. Cancellation Rate by Market Segment
- Uses a bar chart.
- Compares cancellation percentages across market segments.
- Differentiates hotel types.

### 2. Monthly Arrival Trends
- Uses a line chart.
- Displays the number of hotel arrivals across different months.
- Compares monthly arrival patterns between hotel types.

### 3. Monthly ADR Fluctuations
- Uses a line chart.
- Displays changes in Average Daily Rate over time.
- Compares ADR trends between hotel types.

### 4. Lead Time Distribution
- Uses a box plot.
- Compares booking lead time based on cancellation status.
- Helps understand advance booking patterns.

### 5. Statistical Analysis
Calculates and displays:
- Cancellation rates by market segment and hotel type.
- Peak arrival month.
- Lowest arrival month.
- Highest ADR.
- Lowest ADR.
- Median lead time by cancellation status.

##  Business Recommendations

The project provides the following recommendations:

1. Reduce cancellations using advance payments.
2. Optimize prices during peak seasons.
3. Manage room allocation carefully.
4. Use overbooking protection strategies.
5. Monitor advance booking patterns.

##  Project Structure

```text
Hotel-Booking-Analysis-Week-14/
│
├── hotel_booking_data_dv_week_14.py
├── Hotel_Booking_Data_DV_Week_14.ipynb
├── cleaned_hotel_bookings.csv
└── README.md
```

##  How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone <your-repository-url>
```

**Step 2:** Install the required libraries.

```bash
pip install pandas matplotlib seaborn
```

**Step 3:** Place the `cleaned_hotel_bookings.csv` dataset in the appropriate location.

**Step 4:** Open the Python file or Jupyter Notebook using Google Colab or Jupyter Notebook.

**Step 5:** Update the dataset file path according to your system.

**Step 6:** Run all cells to generate the visualizations and analysis results.

##  Expected Outcome

This project helps to understand:

- Hotel booking cancellation patterns.
- Cancellation differences across market segments.
- Monthly hotel arrival trends.
- Seasonal changes in average daily rates.
- Booking lead time distribution.
- Peak and lowest arrival periods.
- Business strategies for improving hotel operations.

##  Project Information

**Project Name:** Hotel Booking Analysis and Visualization  
**Domain:** Data Analysis and Data Visualization  
**Week:** Week 14  
**Programming Language:** Python

---

 If you find this project useful, feel free to star this repository!
