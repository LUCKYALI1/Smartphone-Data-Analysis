# Comprehensive Smartphone Data Cleaning and Preparation

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/downloads/)
[![Libraries](https://img.shields.io/badge/Libraries-Pandas%20%7C%20Scikit--learn%20%7C%20Seaborn-orange.svg)](https://pypi.org/project/pandas/)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](https://github.com/your-username/your-repo)

## 1. Project Overview

This project provides an end-to-end workflow for cleaning, structuring, and preparing a raw smartphone dataset for analysis. The initial data suffered from significant quality and tidiness issues, making it unsuitable for reliable analysis or machine learning. This repository documents the systematic process of assessing these issues and implementing a robust cleaning pipeline to transform the data into an analysis-ready format.

The core of this project lies in the detailed data wrangling documented in the notebooks, culminating in a clean dataset (`smartphone_cleaned_v5.csv`) that serves as the foundation for the Exploratory Data Analysis (EDA).

---

## 2. The Challenge: Raw Data Assessment

An initial assessment of the `smartphones.csv` file revealed numerous data integrity problems falling into two categories: Quality and Tidiness.

### Data Quality Issues

-   **Consistency**:
    -   `model`: Contained inconsistent brand name formatting (e.g., different variations of "OPPO").
    -   `os`: Used non-standard version names like "Lollipop" alongside version numbers.
-   **Validity**:
    -   `price`: Contained non-numeric characters ('₹', ',') and was stored as a string.
    -   `card` / `os`: Contained mixed, irrelevant information (e.g., OS details in the `card` column).
    -   Multiple columns (`processor`, `memory`, `battery`, `display`, `camera`) had incorrect values in specific rows.
    -   The dataset contained non-smartphone entries, such as an 'iPod' on row 756.
-   **Accuracy**:
    -   `price`: A phone was listed with an unrealistic price of ₹99, indicating a data entry error or outlier.
-   **Completeness**:
    -   Key columns like `ratings`, `camera`, `card`, `os`, and `display` (refresh rate) had missing values.

### Data Tidiness Issues

The raw dataset violated the principles of tidy data, where each column should represent one variable.
-   **`sim`**: Contained combined information about 5G, NFC, and IR Blaster support.
-   **`ram`**: Merged RAM and internal storage (ROM) into a single column.
-   **`processor`**: Combined the processor name, core count, and clock speed.
-   **`battery`**: Mixed battery capacity with fast charging availability.
-   **`display`**: Contained screen size, resolution, and refresh rate in one string.
-   **`camera`**: Combined front and rear camera specifications.
-   **`card`**: Merged information about SD card support and maximum expandable size.

---

## 3. The Solution: Data Cleaning & Tidying Pipeline

To address the issues above, a sequential cleaning pipeline was implemented in the project's Jupyter Notebooks.

### Phase 1: Cleaning for Quality
1.  **Sanitize `price` Column**: Removed all non-numeric characters ('₹', ',') and converted the data type to numeric to enable calculations.
2.  **Standardize Text**: Applied string manipulation techniques to ensure consistent formatting for brand names in the `model` column and versioning in the `os` column.
3.  **Correct Invalid Entries**: Programmatically parsed columns like `card` and `os` to remove and re-assign misplaced information. Filtered out irrelevant device entries like the 'iPod'.
4.  **Handle Outliers and Errors**: Investigated the ₹99 phone, treating it as an outlier. Corrected dozens of specific, identified row-level errors in `processor`, `memory`, `battery`, etc.
5.  **Impute Missing Values**: Addressed `completeness` by using appropriate strategies (e.g., statistical imputation for `ratings`, filling with "Unknown" for categorical features) to handle NaNs.

### Phase 2: Restructuring for Tidiness
The following columns were decomposed into new, more granular features:
-   **`sim`** → `has_5g`, `has_NFC`, `has_IR_Blaster`
-   **`ram`** → `RAM`, `ROM`
-   **`processor`** → `processor_name`, `num_cores`, `cpu_speed`
-   **`battery`** → `battery_capacity`, `fast_charging_available`
-   **`display`** → `screen_size`, `resolution_width`, `resolution_height`, `refresh_rate`
-   **`camera`** → `front_camera`, `rear_camera_setup`
-   **`card`** → `is_expandable`, `extended_upto`

---

## 4. Repository Structure

-   **`smartphones.csv`**: The original, raw, and messy dataset.
-   **`data_cleaning_smartphone_data.ipynb`**: Notebook for initial data assessment and cleaning steps.
-   **`data_cleaning_round_2_smartphones.ipynb`**: Notebook for advanced cleaning, feature extraction, and tidying.
-   **`smartphone_cleaned_v[2,3,5].csv`**: Intermediate and final versions of the cleaned dataset.
-   **`eda_on_smartphone_data.ipynb`**: Notebook for Exploratory Data Analysis performed on the final cleaned data.
-   **`Readme.md`**: This project documentation file.

---

## 5. Tech Stack

-   **Data Manipulation**: `pandas`, `numpy`
-   **Data Visualization**: `matplotlib`, `seaborn`
-   **Machine Learning (Imputation)**: `scikit-learn`
-   **Environment**: `Jupyter Notebook`

---

## 6. How to Use

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repo.git](https://github.com/your-username/your-repo.git)
    cd your-repo
    ```

2.  **Install dependencies:**
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```

3.  **Run the notebooks in sequence:**
    -   Start with `data_cleaning_smartphone_data.ipynb`.
    -   Continue with `data_cleaning_round_2_smartphones.ipynb`.
    -   Finally, explore the insights in `eda_on_smartphone_data.ipynb`.