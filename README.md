# Phase 1 Project: Aviation Accident Analysis

##  Overview 
This project analyzes the Aviation Accident NTSB dataset from Kaggle.
The goal is to examine patterns, trends, and insights from aviation accident reports—such as accident causes, aircraft models, fatalities, and accident frequency over time—to support data-driven decision-making.

##  Business Understanding
Stakeholder: Head of the Aviation Division

Business Problem:
The company is entering the aviation industry but lacks clear insight into the risks of different aircraft. To guide safe and strategic investments, we need to identify which aircraft makes pose the highest and lowest risks

### Key Business Questions

1. Which aircraft makes have the highest vs. lowest accident risk?
2. How have aviation accidents changed over time?
3. How does fatal vs. non-fatal accidents compare?



## Data Understanding and Analysis
### Source:  https://www.kaggle.com/datasets/yassereleraky/aviation-accident-ntsb

### Description of Data:** 
- Rows: ~88,889
- Columns: 31 (e.g., event details, aircraft details, injuries, weather, location)
- Timeframe: 1962–2023
- Missing values handled appropriately during cleaning

**Data Cleaning & Preparation:**
- Standardized column names
- Converted dates and extracted year
- Dropped less relevant columns (e.g., schedule, far_description, air_carrier)
- Created an is_fatal column to separate fatal vs. non-fatal accidents

##  Visualizations

### 1. Fatal vs. Non-Fatal Accidents
Most accidents are non-fatal, but fatal accidents remain a high-risk factor for business decisions.
![Fatal vs Non-Fatal Accidents](Images/fatal_vs_nonfatal.png)


### 2. Accidents Over Time 
Accident frequency has generally declined over time, showing improvements in aviation safety.
![Accidents Over Time](Images/accidents_over_time.png)

### 3. Top 10 Aircraft Makes with Most Accidents
Certain makes consistently appear in more accidents, highlighting higher business risk.
![Top 10 Aircraft Makes](Images/top_10_aircraft_makes.png)

### 4. Geographic Accident Density (Latitude vs Longitude)
This heatmap shows where accidents are most concentrated based on latitude and longitude.
Darker red areas represent regions with more reported accidents.
Most accidents cluster across the continental United States, aligning with areas of higher air traffic.

![Geographic Accident Density](Images/geographic_accident_density.png)


##  Conclusion


- Accident frequency has declined over time, but fatalities remain a concern.
- Most accidents are non-fatal, yet fatal ones pose a higher business risk.
- Some makes and models consistently appear in more accidents, while others show safer records.

## Recommendations
- Choose aircraft from makers with a lower accident history.
- Monitor weather risks since poor conditions contribute to accidents.
- Factor in the purpose of the flight and the engine type when assessing safety.

## Next Steps
- Conduct deeper geographic analysis using latitude/longitude to spot accident hotspots.
- Explore injury data in more detail.
- Compare safety by flight purpose (training, personal, commercial).

## Interactive Dashboard
https://public.tableau.com/views/Phase1_Aviation_Accidents/AviationAccidentRiskDashboard19622023?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

## Slides presentation
https://docs.google.com/presentation/d/1YFkbklt27sux19G3fXTVWPVg3eMU1yfO33k4gH4w8bM/edit?slide=id.p#slide=id.p

## Author
Name: Maureen Kitonyi
