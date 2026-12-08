# Air Quality Analysis with Power BI

## Overview
A beginner-level project that analyses air pollution by city, month and
weather, with steps to build an interactive Power BI dashboard.

> **Note:** The data is synthetic (computer-generated) practice data.
> It is not from Kaggle or real monitoring stations, and the findings
> do not describe actual air quality.

## Objectives
- Compare pollution levels across cities and months
- Check the relationship between wind speed and PM2.5
- Suggest actions based on the results

## Dataset
Daily readings from 2024 to 2025 for Delhi, Mumbai, Kolkata, Hyderabad
and Chennai.

Columns: Date, City, PM2.5, PM10, NO2, Temperature, WindSpeed

## Tools Used
- Python (data generation, cleaning, analysis and charts)
- Power BI Desktop (dashboard, to be built using the steps provided)
- Microsoft Word (report)

## Files
| File | Description |
|---|---|
| air_quality_raw_SYNTHETIC.csv | Data before cleaning |
| air_quality_clean_SYNTHETIC.csv | Data after cleaning |
| PowerBI_Steps.txt | Dashboard steps and DAX formulas |
| Project_Report.docx | Project report |
| charts/ | Chart images |

## Data Cleaning
- Removed duplicate rows
- Set negative readings to blank
- Kept missing values blank instead of replacing them with zero

## How to Run
1. Extract the zip file.
2. Open Power BI Desktop.
3. Follow PowerBI_Steps.txt using the cleaned CSV file.
4. Save the dashboard as AirQuality.pbix.

## Key Findings (synthetic data)
- Highest average PM2.5: Delhi (109.7 µg/m³)
- Lowest average PM2.5: Chennai (40.0 µg/m³)
- Worst month: December; best month: August
- About 19.8% of valid readings are Poor or worse
- Wind speed has a weak negative correlation with PM2.5 (-0.17)

## Future Improvements
- Use real air quality data
- Add CO2 and ozone readings
- Set up scheduled data refresh
