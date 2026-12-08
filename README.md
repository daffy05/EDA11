# 🚗 Automobile Dataset — Data Cleaning, Feature Engineering & Group Analysis

## 📌 Project Overview

This project performs data cleaning, categorical feature engineering, and group-wise analysis on the **Automobile dataset** (`Automobile_data.csv`).

The main objective is to handle missing values, create meaningful risk and vehicle-type categories, and analyze insurance risk (`symboling`) and `normalized-losses` based on body styles and engine locations.

---

## 📂 Dataset Summary

- **Dataset:** `Automobile_data.csv`
- **Notebook:** `Task11.ipynb`
- **Missing Value Marker:** `?` (replaced with `NaN`)

### 🔑 Key Columns

| Feature | Description |
|---|---|
| `symboling` | Insurance risk rating (higher values indicate higher risk) |
| `normalized-losses` | Relative average loss payment per insured vehicle year |
| `make` | Car manufacturer |
| `body-style` | Body type of the car (sedan, hatchback, wagon, etc.) |
| `engine-location` | Engine location (front / rear) |

---

## 🛠️ Data Cleaning & Feature Engineering

The following operations were performed in `Task11.ipynb`.

### 1. 🔍 Data Inspection
- Displayed the first and last five rows using `head()` and `tail()`.
- Checked the dataset dimensions using `shape`.
- Inspected column names, data types, and non-null values using `info()`.

### 2. 🧹 Missing Value Handling
- Replaced `?` placeholders with `NaN`.
- Calculated missing value counts and percentages for each column.
- Converted `normalized-losses` into a numeric data type.
- Filled missing `normalized-losses` using the median of each `body-style` group.
- Used the overall median to fill any remaining missing values.

### 3. ⚠️ Risk Category (`risk_category`)

Created a new column called `risk_category` based on the `symboling` values.

| Symboling | Risk Category |
|---|---|
| `>= 2` | High Risk |
| `0 to 1` | Medium Risk |
| `< 0` | Low Risk |

### 4. 🚙 Vehicle Type (`vehicle_type`)

Created a new column called `vehicle_type` based on `body-style`.

- **Passenger Vehicle:** Sedan, Hatchback, Wagon
- **Other Vehicle:** All other body styles

---

## 📊 Group-wise Analysis

### 1. Summary by Body Style

Grouped the dataset by `body-style` and calculated:

- Total vehicle count
- Average normalized losses
- Average symboling

### 2. Summary by Engine Location

Grouped the dataset by `engine-location` and calculated:

- Total vehicle count
- Average normalized losses
- Average symboling

---

## 🚀 How to Run the Notebook

1. Clone the repository or open `Task11.ipynb` in Google Colab or Jupyter Notebook.
2. Upload `Automobile_data.csv` to the working directory.
3. Install the required libraries if they are not already installed:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

4. Run all notebook cells in order.
5. View the cleaned dataset, newly created features, and group-wise analysis results.

---

## 🧰 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

---

## ✅ Project Outcome

- Successfully handled missing values.
- Converted required columns into appropriate data types.
- Created risk and vehicle-type categories.
- Performed group-wise analysis based on body style and engine location.
- Generated meaningful summaries of vehicle counts and insurance-related values.
