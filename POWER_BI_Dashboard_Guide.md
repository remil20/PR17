# Power BI Dashboard Guide for PR17

## Recommended Data Source
Use either:
1. `PR17_Practical_Output.xlsx` → sheet/table: `Train_Cleaned`
2. `cleaned_california_housing_train.csv`

## Recommended Visuals
### KPI Cards
- Total Records
- Average Median House Value
- Average Median Income
- Average Population

### Charts
1. **Scatter Chart**  
   - X-axis: `median_income`  
   - Y-axis: `median_house_value`

2. **Column Chart**  
   - Axis: `income_band`  
   - Values: average of `median_house_value`

3. **Map / Scatter Plot**  
   - Longitude: `longitude`
   - Latitude: `latitude`
   - Size or Color: `median_house_value`

4. **Histogram-style Distribution**
   - Use bins of `median_house_value` or create grouped ranges in Power BI

5. **Bar Chart**
   - Axis: `age_band`
   - Values: average of `median_house_value`

## Suggested Slicers
- `income_band`
- `age_band`
- `housing_median_age`
- `median_income`

## Suggested DAX Measures
```DAX
Total Records = COUNTROWS(Train_Cleaned)

Average House Value = AVERAGE(Train_Cleaned[median_house_value])

Average Income = AVERAGE(Train_Cleaned[median_income])

Average Population = AVERAGE(Train_Cleaned[population])

Max House Value = MAX(Train_Cleaned[median_house_value])

Min House Value = MIN(Train_Cleaned[median_house_value])
```

## Dashboard Layout Suggestion
### Top Row
- 4 KPI Cards

### Middle Row
- Scatter: Median Income vs Median House Value
- Map: Longitude / Latitude with color by house value

### Bottom Row
- Column Chart: Average House Value by Income Band
- Bar Chart: Average House Value by Age Band

## Import Steps
1. Open Power BI Desktop.
2. Click **Get Data**.
3. Select **Excel** or **Text/CSV**.
4. Load `PR17_Practical_Output.xlsx` or `cleaned_california_housing_train.csv`.
5. Choose the `Train_Cleaned` table.
6. Create the visuals listed above.
7. Import `powerbi_theme.json` from **View > Themes > Browse for themes**.

## Output Image
Use `outputs/power_bi_dashboard_preview.png` as a reference layout while creating the actual dashboard.
