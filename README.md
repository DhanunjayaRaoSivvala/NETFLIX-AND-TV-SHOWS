# Netflix Movies and TV Shows – Data Cleaning Using Python

## Project Overview

This project focuses on cleaning and preprocessing the Netflix Movies and TV Shows dataset using Python and Pandas.

The objective is to improve data quality by identifying missing values, removing duplicate records, standardizing text fields, converting date formats, and validating column data types.

The cleaned dataset is exported as a new CSV file for further analysis and visualization.

## Project Objectives

- Identify missing values across dataset columns.
- Handle missing values in selected columns.
- Remove duplicate records.
- Standardize column names and text values.
- Convert date columns into a consistent format.
- Validate and correct data types.
- Export the cleaned dataset into a CSV file.

## Dataset Information

**Dataset:** Netflix Movies and TV Shows  
**Source file:** `netflix_titles_nov_2019.csv`

The dataset contains information about Netflix titles, including:

- Show ID
- Title
- Director
- Cast
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In
- Description
- Type

## Technologies Used

- **Python** – Programming language
- **Pandas** – Data cleaning and manipulation
- **Jupyter Notebook** – Interactive development environment

## Data Cleaning Process

### 1. Missing Value Detection

Identified missing values in each column using Pandas.

- Removed rows where `title` or `type` was missing.
- Replaced missing values in the `country` column with `Unknown`.
- Inspected missing values in other columns.

### 2. Duplicate Removal

Used `drop_duplicates()` to identify and remove duplicate records from the dataset.

### 3. Text Standardization

- Converted column names to lowercase.
- Replaced spaces in column names with underscores.
- Removed unnecessary leading and trailing spaces from country values.
- Standardized country names using title case.

### 4. Date Format Conversion

- Converted the `date_added` column into a datetime format.
- Used `errors='coerce'` to handle invalid date values.
- Formatted valid dates into `DD-MM-YYYY` format.

### 5. Data Type Validation

- Converted the `release_year` column into a numeric data type.
- Checked the final data types of all columns.
- Reviewed the cleaned dataset to verify the changes.

### 6. Export Cleaned Dataset

Exported the processed data into a new CSV file using Pandas `to_csv()`.

**Output file:** `netflix_cleaned.csv`

## Missing Values Identified

The following missing values were identified in the original dataset:

| Column | Missing Values |
|---|---:|
| show_id | 0 |
| title | 0 |
| director | 1901 |
| cast | 556 |
| country | 427 |
| date_added | 642 |
| release_year | 0 |
| rating | 10 |
| duration | 0 |
| listed_in | 0 |
| description | 0 |
| type | 0 |

## Key Outcomes

- Identified missing values across multiple dataset columns.
- Removed duplicate records.
- Standardized column names and country values.
- Converted date values into a consistent format.
- Validated the dataset's data types.
- Generated a cleaned CSV file for future use.

**Note:** Missing values in columns such as `director`, `cast`, and `rating` were not filled by the implemented code. Invalid or missing dates were converted to `NaT` during datetime conversion.

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/DhanunjayaRaoSivvala/NETFLIX-AND-TV-SHOWS.git
```

### 2. Navigate to the Project Directory

```bash
cd Netflix Movies and TV Shows
```

### 3. Install Required Libraries

```bash
pip install pandas jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells to perform the data cleaning process.

**Important:** Place `netflix_titles_nov_2019.csv` in the location specified in your notebook, or update the CSV file path before running the code.

## Skills Demonstrated

- Python Programming
- Pandas
- Data Cleaning
- Data Preprocessing
- Missing Value Handling
- Duplicate Removal
- Data Standardization
- DateTime Conversion
- Data Type Validation
- CSV File Handling

## Future Improvements

- Perform exploratory data analysis (EDA).
- Analyze Netflix content by country, genre, and release year.
- Explore Movies vs TV Shows distribution.
- Create visualizations to identify content trends.
- Develop an interactive dashboard using Power BI.

## Author

**Dhanunjaya Rao Sivvala**

- GitHub: https://github.com/DhanunjayaRaoSivvala

---

*This project demonstrates practical data cleaning and preprocessing techniques using Python and Pandas.*
