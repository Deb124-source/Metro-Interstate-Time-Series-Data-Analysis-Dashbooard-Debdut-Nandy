# Metro Interstate Traffic Time Series Data Analysis Dashboard

An interactive Power BI dashboard designed to analyze historical metro interstate traffic patterns, identify temporal trends, and explore the relationship between traffic volume and weather conditions.

## Project Overview

This project focuses on analyzing historical traffic volume data collected from a metro interstate highway between October 2012 and September 2018.

Using Microsoft Power BI, the dataset is transformed into an interactive dashboard that provides insights into traffic trends across different months, quarters, years, holidays, and weather conditions.

The primary objective is to turn raw traffic observations into meaningful insights through data visualization and exploratory analysis.

## Dashboard Preview

![Metro Interstate Traffic Analysis Dashboard](assets/dashboard.png)

## Dataset Information

**Dataset:** Metro Interstate Traffic Volume

**Dataset Size:** 48,204 records

**Original Features:** 9 columns

**Time Period:** October 2012 – September 2018

### Dataset Features

| Feature | Description |
|---|---|
| holiday | Holiday information |
| temp | Temperature in Kelvin |
| rain_1h | Rainfall recorded during the previous hour |
| snow_1h | Snowfall recorded during the previous hour |
| clouds_all | Percentage of cloud coverage |
| weather_main | Main weather category |
| weather_description | Detailed weather conditions |
| date_time | Date and time of observation |
| traffic_volume | Number of vehicles recorded |

## Dashboard Features

### 1. Key Performance Indicators (KPIs)
- Total Records: 48,204
- Maximum Traffic Volume: 7,280
- Average Traffic Volume: Approximately 3,260

### 2. Traffic Trend Analysis
- Monthly traffic volume trends.
- Quarterly traffic comparisons.
- Year-wise traffic distribution.
- Identification of variations in historical traffic patterns.

### 3. Weather Impact Analysis
- Comparison of average traffic across weather categories.
- Analysis of traffic patterns under different weather conditions.
- Cloud coverage and traffic volume relationship.

### 4. Traffic Heatmap
- Day-wise traffic analysis.
- Quarterly traffic comparisons.
- Identification of recurring temporal patterns.

### 5. Holiday Analysis
- Traffic distribution across holidays.
- Comparison of holiday and non-holiday observations.
- Exploration of traffic patterns during special occasions.

## Interactive Dashboard Controls

The dashboard includes interactive slicers to support dynamic analysis:

- Temperature Range
- Day Range

These filters allow users to explore traffic patterns under different conditions.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and analytical calculations |
| CSV | Dataset storage and input |

## Data Preparation

The dataset was examined for data quality and consistency before visualization.

Key data preparation considerations:

- Handling missing holiday values.
- Identifying duplicate records.
- Converting date-time information into usable temporal attributes.
- Converting temperature from Kelvin to Celsius where required.
- Creating time-based analytical attributes such as month, quarter, year, and day.

**Data quality note:** The original dataset contains 48,143 missing values in the holiday column and 17 exact duplicate rows. These should be handled or explicitly documented during preprocessing.

## Key Analytical Areas

The dashboard supports exploration of the following questions:

1. How does traffic volume change throughout the year?
2. Which months and quarters show higher average traffic?
3. How does traffic vary across different weather conditions?
4. What patterns can be observed across days and quarters?
5. How does traffic distribution differ during holidays?
6. Is cloud coverage associated with variations in traffic volume?

## Project Structure

```text
Metro-Interstate-Traffic-Analysis/
│
├── dataset/
│   └── Metro_Interstate_Traffic_Volume.csv
│
├── assets/
│   └── dashboard.png
│
├── Metro_Traffic_Analysis.pbix
│
└── README.md
```

## Project Outcomes

- Developed an interactive, single-page Power BI dashboard.
- Explored historical traffic patterns across multiple time dimensions.
- Analyzed traffic distribution across weather categories.
- Incorporated interactive filtering for deeper data exploration.
- Transformed raw transportation data into an accessible analytical report.

## Future Improvements

- Integrate time series forecasting using Python.
- Perform advanced seasonal analysis.
- Investigate weather-related traffic variations using statistical methods.
- Incorporate anomaly detection to identify unusual traffic patterns.
- Develop more advanced traffic forecasting models.

## Conclusion

This project demonstrates how business intelligence tools can be used to explore transportation data, identify historical patterns, and communicate analytical findings through interactive visualizations.

**Domain:** Transportation Analytics | Time Series Analysis | Business Intelligence

**Developed using:** Microsoft Power BI, Power Query and DAX.
