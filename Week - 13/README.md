#  Hotel Booking Data Analysis

##  Project Overview

This project focuses on analyzing hotel booking data using Python and data analysis techniques. It explores hotel reservations, booking cancellations, customer behavior, stay duration, guest information, and booking patterns.

The project involves data inspection, data cleaning, feature engineering, statistical analysis, and outlier detection to understand hotel booking trends and prepare a cleaned dataset for further analysis.

##  Objectives

- Analyze hotel booking data using Python.
- Understand hotel reservation and cancellation patterns.
- Calculate the percentage of cancelled and non-cancelled bookings.
- Analyze repeated guest information.
- Study booking lead time.
- Compare cancellation rates between different hotel types.
- Calculate total stay duration and total guests.
- Identify outliers in lead time and Average Daily Rate (ADR).
- Clean the dataset and export the processed data.

## Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Google Colab / Jupyter Notebook** – Development environment

##  Dataset

**Dataset Name:** Hotel Bookings Dataset (`hotel_bookings.csv`)

The dataset contains hotel reservation information, including:

- Hotel
- Is Canceled
- Lead Time
- Country
- Agent
- Company
- Repeated Guest
- Weekend Nights
- Week Nights
- Adults
- Children
- Babies
- Average Daily Rate (ADR)

##  Data Analysis Process

The project includes the following steps:

### 1. Data Inspection
- Displayed the first five and last five records.
- Checked dataset dimensions.
- Examined column data types.
- Generated descriptive statistical summaries.
- Analyzed cancellation and repeated guest counts.
- Examined lead time statistics.

### 2. Data Cleaning
- Replaced missing country values with `Unknown`.
- Replaced missing agent values with `0`.
- Replaced missing company values with `0`.
- Removed duplicate records.
- Checked remaining missing values.
- Converted selected numerical columns into appropriate numeric data types.

### 3. Feature Engineering

Created two new features:

- **Total Stay Duration:** Sum of weekend nights and weekday nights.
- **Total Guests:** Sum of adults, children, and babies.

### 4. Booking Cancellation Analysis

Analyzed:
- Total number of reservations.
- Total cancelled bookings.
- Total non-cancelled bookings.
- Overall cancellation percentage.

### 5. Hotel Comparison

Compared different hotel types based on:
- Average cancellation percentage.
- Average booking lead time.

### 6. Outlier Detection

Used the **Interquartile Range (IQR)** method to identify outliers in:

- Lead Time
- Average Daily Rate (ADR)

Calculated the lower and upper bounds for detecting outliers.

### 7. Cleaned Dataset Export

Saved the processed dataset as:

`cleaned_hotel_bookings.csv`

##  Key Analysis Areas

| Analysis | Purpose |
|---|---|
| Booking Analysis | Understand total reservations |
| Cancellation Analysis | Identify booking cancellation patterns |
| Guest Analysis | Examine repeated guests and guest counts |
| Stay Duration | Calculate total nights stayed |
| Lead Time Analysis | Understand advance booking patterns |
| Hotel Comparison | Compare cancellation rates and lead times |
| Outlier Detection | Identify unusual lead time and ADR values |
| Data Cleaning | Prepare a cleaned dataset |

##  Project Structure

```text
Hotel-Booking-Data-Analysis/
│
├── hotel_booking_data_dv_week_13.py
├── Hotel_Booking_Data_DV_Week_13.ipynb
├── hotel_bookings.csv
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
pip install pandas numpy
```

**Step 3:** Place the `hotel_bookings.csv` dataset in the appropriate location.

**Step 4:** Open the Jupyter Notebook or Python file using Google Colab or Jupyter Notebook.

**Step 5:** Update the dataset path according to your environment.

**Step 6:** Run all cells to perform data analysis and generate the cleaned dataset.

##  Expected Outcome

The project helps to understand:

- Hotel booking and cancellation patterns.
- Customer reservation behavior.
- Repeated guest information.
- Booking lead time.
- Total stay duration and guest counts.
- Differences between hotel types.
- Outliers in important numerical variables.

It also produces a cleaned hotel booking dataset that can be used for further analysis.

##  Project Information

**Project Name:** Hotel Booking Data Analysis  
**Domain:** Data Analysis  
**Week:** Week 13  
**Programming Language:** Python

---

⭐ If you find this project useful, feel free to star this repository!
