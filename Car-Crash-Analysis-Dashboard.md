This Dashboard is a comprehensive analysis of car crash data using Power BI. The dashboard provides valuable insights into various aspects of car crashes, such as collision types, primary causes, crash locations, and seasonal patterns. This document will guide you through the purpose, setup, structure, and insights available within the dashboard.


### Table of Contents
1. Project Purpose
2. Dataset Overview
3. Dashboard Setup
4. Dashboard Components and Visuals
    * Total Crashes
    * Average Crashes
    * Year Filter
    * Crashes by Weekend vs. Weekday
    * Crashes by Time of Year
    * Reported Location
    * Crashes by Collision Type
    * Crashes by Collision Type & Primary Factor
5. Key Insights
6. Conclusion


## 1. Project Purpose
The primary goal of this dashboard is to provide insights into car crash data to help stakeholders, such as traffic authorities, city planners, and policymakers, understand factors contributing to crashes. By analyzing patterns and trends, this dashboard can support the development of preventive strategies to reduce crash rates and enhance road safety.

## 2. Dataset Overview
Dataset Name: Car Crash Dataset
Source: This dataset compiles records of car crashes, including various factors like collision type, injury type, time of crash, location, and the primary factor contributing to each incident.

### Key Attributes:

* Year, Month, Day: Date attributes of each crash
* Weekend Indicator: Whether the crash occurred on a weekend or weekday
* Hour: Time of the day when the crash occurred
* Collision Type: Type of collision (e.g., 2-Car, 1-Car, 3+ Cars)
* Injury Type: Severity of injuries reported
* Primary Factor: Leading cause of the crash (e.g., failure to yield, signal disregard)
* Reported Location, Latitude, Longitude: Location details of the crash

## 3. Dashboard Setup
To recreate this dashboard or modify it, follow these steps:

1. Install Power BI Desktop: Ensure you have Power BI Desktop installed on your computer.
2. Download Dataset: Use the provided Car Crash Dataset in .csv format.
3. Load Dataset into Power BI: Open Power BI, load the dataset, and transform the data as needed in Power Query.
4. Set Up Calculated Fields: In Power BI, use DAX (Data Analysis Expressions) to create calculated fields for various metrics, like total crashes and average crashes.

## 4. Dashboard Components and Visuals
The dashboard contains multiple visuals, each serving a unique purpose. Below is an in-depth explanation of each visual, its purpose, and how to interpret it.

### V1: Total Crashes
Description:
This card displays the total number of crashes recorded in the dataset. This high-level metric provides an overview of the dataset’s scale.

How It’s Calculated:
Using a DAX measure, we count all rows in the dataset, representing individual crash records.

### V2: Average Crashes
Description:
This card displays the average number of crashes, helping to understand the frequency of crashes over time.

How It’s Calculated:
We use DAX to calculate the average by dividing the total crashes by the time period or grouping (e.g., daily, monthly, or yearly).

### V3: Year Filter (Button)
Description:
The Year filter allows users to view crash data for specific years. By selecting a year, users can observe year-over-year changes and identify any notable trends.

How It Works:
Implemented as a button or slicer in Power BI, the Year filter dynamically updates all visuals on the dashboard to display only data from the selected year.

### V4: Crashes by Weekend vs. Weekday (Donut Chart)
Description:
This donut chart shows the distribution of crashes between weekends and weekdays. This information helps identify whether crashes are more common on weekends.

How It’s Set Up:
In Power BI, the Weekend field categorizes crashes as “Weekend” or “Weekday.” The donut chart visual is set to count records in each category.

### V5: Crashes by Time of Year (Line Chart)
Description:
This line chart illustrates the distribution of crashes throughout the year, providing insight into seasonal variations, such as spikes in winter months.

How It’s Set Up:
The Month field is placed on the x-axis, and the count of crashes on the y-axis. The line chart then shows crash trends across different months.

### V6: Reported Location (ArcGIS Map for Power BI)
Description:
This map provides a geographic representation of crashes, allowing users to identify high-risk areas or hotspots for crashes.

How It’s Set Up:
Latitude and Longitude columns are used to plot each crash location. Using ArcGIS for Power BI helps create an interactive map where each point represents a crash.

### V7: Crashes by Collision Type (Stacked Bar Chart)
Description:
This stacked bar chart categorizes crashes by Collision Type (e.g., 2-Car, 1-Car, 3+ Cars) and counts incidents for each category.

How It’s Set Up:
The Collision Type field is placed on the x-axis, and the count of incidents on the y-axis, stacked by type. This visual helps identify the most common types of collisions.

### V8: Crashes by Collision Type & Primary Factor (Pie Chart)
Description:
This pie chart shows the Primary Factors contributing to crashes, categorized by Collision Type. It highlights the most frequent causes of crashes for each collision type.

How It’s Set Up:
The Primary Factor and Collision Type fields are used to create this pie chart, giving a visual breakdown of causes and types.

## 5. Key Insights
From the dashboard, some significant insights may include:

* Weekend vs. Weekday Crashes: Identifying whether weekends or weekdays see more crashes can guide traffic management policies.
* Seasonal Patterns: Higher crash rates in specific months or seasons may correlate with weather conditions, holidays, or other factors.
* Hotspot Locations: Locations with a high density of crashes may need traffic monitoring or infrastructure improvements.
* Collision Type & Causes: Understanding the most common types of collisions and their primary causes can help address common road safety issues.

## 6. Conclusion
The Car Crash Analysis Dashboard provides an interactive and comprehensive view of crash data, highlighting key metrics and patterns that can guide road safety improvements. By identifying trends, common causes, and high-risk locations, stakeholders can use this data-driven approach to target interventions and enhance public safety on the roads.

