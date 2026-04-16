# PR17 - California Housing Data Cleaning Practical

This repository contains the **PR17 DAT practical** based on the California Housing dataset.  
The notebook loads the training data, removes duplicate rows, prints dataset information, shows summary statistics, and previews the related test dataset.

## Practical Objective
- Load the California Housing training dataset
- Remove duplicate records
- Display dataset information
- Generate summary statistics
- Preview the related test dataset
- Prepare files for **GitHub**, **Excel analysis**, and **Power BI dashboarding**

## Repository Files
- `PR17.ipynb` - original uploaded notebook
- `PR17_local.ipynb` - local-path version of the notebook for GitHub/local execution
- `PR17_Practical_Output.xlsx` - Excel workbook with dashboard, summary, cleaned data, test data, and data dictionary
- `cleaned_california_housing_train.csv` - cleaned training dataset
- `outputs/house_value_distribution.png` - distribution chart
- `outputs/income_vs_house_value.png` - scatter plot
- `outputs/geo_value_scatter.png` - geo scatter plot
- `outputs/house_value_by_income_band.png` - income band analysis chart
- `outputs/power_bi_dashboard_preview.png` - dashboard preview image
- `POWER_BI_Dashboard_Guide.md` - Power BI build guide
- `powerbi_theme.json` - optional Power BI theme file
- `powerbi_measures.txt` - useful DAX measures

## Dataset Used
- `california_housing_train.csv`
- `california_housing_test.csv`

## Key Results
- Total cleaned records: **17,000**
- Duplicate rows removed: **0**
- Average median house value: **$207,300.91**
- Average median income: **3.88**
- Average population: **1,429.57**

## Generated Dashboard Preview
![Dashboard Preview](outputs/power_bi_dashboard_preview.png)

## Generated Charts
### 1. Distribution of Median House Value
![House Value Distribution](outputs/house_value_distribution.png)

### 2. Median Income vs Median House Value
![Income vs House Value](outputs/income_vs_house_value.png)

### 3. Geographic Housing Value Scatter
![Geo Scatter](outputs/geo_value_scatter.png)

### 4. Average House Value by Income Band
![Income Band Chart](outputs/house_value_by_income_band.png)

## How to Run
1. Clone or download this repository.
2. Place these files in the same folder:
   - `PR17_local.ipynb`
   - `california_housing_train.csv`
   - `california_housing_test.csv`
3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib openpyxl notebook
   ```
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `PR17_local.ipynb` and run all cells.

## Excel Workbook Overview
The Excel workbook contains:
- **Dashboard** - KPI cards and embedded chart images
- **Summary** - key formulas and grouped analysis
- **Train_Cleaned** - cleaned dataset with derived columns
- **Test_Data** - related test dataset
- **Data_Dictionary** - column meanings

## Power BI Overview
The Power BI guide explains how to:
- import the Excel workbook or cleaned CSV
- build KPI cards
- create charts and map visuals
- use suggested DAX measures
- apply the included Power BI theme

## Notes
- The original notebook uses Google Colab file paths (`/content/sample_data/...`).
- The included `PR17_local.ipynb` replaces those with local file names so it works in GitHub/Jupyter setups.
- A native `.pbix` file is **not generated here**, but all files needed to build the dashboard quickly are included.

## Authoring Suggestion for GitHub
Add this README to your GitHub repository root and upload all generated files together.
