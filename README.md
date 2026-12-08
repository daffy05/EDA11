🚗 Automobile Dataset — Data Cleaning, Feature Engineering & Group Analysis
📌 Project Overview
This project performs data cleaning, categorical feature engineering, and group-wise analysis on the Automobile dataset (Automobile_data.csv). The goal is to handle missing values, create meaningful risk and vehicle-type categories, and summarize insurance risk (symboling) and normalized-losses across body styles and engine locations.

📂 Dataset Summary
Source: Automobile_data.csv
Missing Value Marker: Missing entries are stored as ? in the raw file
Notebook: Task11.ipynb
🔑 Key Columns
Feature	Description
symboling	Insurance risk rating (higher means riskier)
normalized-losses	Relative average loss payment per insured vehicle year
make	Car manufacturer
body-style	Body type of the car (sedan, hatchback, wagon, etc.)
engine-location	Location of the engine (front / rear)
🛠️ Data Cleaning & Feature Engineering
The following steps were applied in Task11.ipynb:

🔍 Data Inspection:
Viewed the first and last rows with head() / tail().
Checked the shape and data types using shape and info().
🧹 Missing Value Handling:
Replaced ? placeholders with NaN.
Calculated the count and percentage of missing values per column.
Converted normalized-losses to a numeric type.
Filled missing normalized-losses with the median of each body-style group, and used the overall median for any values still missing.
⚠️ Risk Category (risk_category):
Derived from symboling:
Symboling	Category
>= 2	High Risk
0 to 1	Medium Risk
< 0	Low Risk
🚙 Vehicle Type (vehicle_type):
Derived from body-style:
sedan, hatchback, wagon → Passenger Vehicle
All other body styles → Other Vehicle
📊 Group-wise Analysis
1. Summary by Body Style
Grouped by body-style, showing:

Vehicle count
Average normalized losses
Average symboling
2. Summary by Engine Location
Grouped by engine-location, showing:

Vehicle count
Average normalized losses
Average symboling
🚀 How to Run the Notebook
Clone this repository or open Task11.ipynb in Google Colab / Jupyter Notebook.
Ensure the dataset /content/Automobile_data.csv is uploaded to your working directory.
Install the required dependencies if running locally:
pip install pandas numpy matplotlib seaborn
Run all cells in order to see the cleaned data, new features, and group summaries.
