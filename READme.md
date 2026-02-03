# Aviation Accident Analysis


## 1 Project Overview

This project uses ASN aviation accident data to identify trends in fatalities, aircraft types, locations, and damage severity for better safety decision-making.


## 2 Business Understanding

Aviation safety stakeholders,regulators, operators, insurers, and manufacturers need reliable insights to reduce fatalities and manage risk. This analysis uses historical ASN data to understand when, where, and how aviation accidents cause fatalities.

It addresses four key questions:

~- How have fatalities changed over time?
To evaluate safety improvements and regulations.

~ Which aircraft types are most involved?
To guide targeted safety, maintenance, and training.

~ Which locations have the highest fatality impact?
To identify geographic risk hotspots.

~ How does damage severity relate to fatalities?
To assess accident severity and support risk planning.

These insights support evidence-based safety planning and risk mitigation across the aviation industry.


## 3 Data Overview

i. Source: Aviation Safety Network (ASN)

ii. Coverage: Global aviation accidents

iii. Time Period: Up to 2022

iv. Raw File: flight.csv

v. Cleaned Output: aviation_crash_clean.csv


## 4 Tools & Technologies

Python: Jupyter Notebook

Libraries: pandas, numpy, matplotlib

Dashboard: Tableau


## 5 Data Preparation

Key data preprocessing steps included:

~ Splitting fatality data into:

i. Ground fatalities

ii. Onboard fatalities

iii. Total fatalities

RangeIndex: 2500 entries, 0 to 2499
Data columns (total 11 columns):
       Column       Non-Null Count  Dtype 
---  ------       --------------  ----- 
 0   Unnamed: 0   2500 non-null   int64 
 1   acc.date     2500 non-null   object
 2   type         2500 non-null   object
 3   reg          2408 non-null   object
 4   operator     2486 non-null   object
 5   fat          2488 non-null   object
 6   location     2500 non-null   object
 7   dmg          2500 non-null   object
 8   fat_ground   2488 non-null   Int64 
 9   fat_onboard  38 non-null     Int64 
 10  fat_total    2488 non-null   Int64 


~ Converting accident dates to datetime format and extracting year

#Changing the datatype of the dates and extracting year
df['acc.date'] = pd.to_datetime(df['acc.date'], errors='coerce')
df['year'] = df['acc.date'].dt.year


~ Handling missing values:

i. Aircraft registration filled as "Unknown"


ii. Rows with missing operator or accident dates removed

~ Removing duplicate records

~ Exporting a cleaned dataset for visualization and reporting


6 Exploratory Data Analysis & Visualizations

~ Fatalities Over Time

Bar chart showing total fatalities per year

Indicates a general decline in fatalities, suggesting improvements in aviation technology and safety regulations over time

~ Aircraft Types Most Frequently Involved

Pie chart of the top 5 aircraft types by crash frequency

Smaller aircraft dominate accident counts, likely due to higher operational exposure

~ Ground vs Onboard Fatalities by Location

Stacked bar chart comparing fatalities in the top 5 locations with known onboard data

Onboard fatalities consistently exceed ground fatalities, though ground fatalities remain significant in certain regions

~ Fatalities by Aircraft Damage Category

Damage categories analyzed:

- sub → Substantial damage

- w/o → Write-off (total loss)

- non → No or minor damage

Scatter plot comparing ground and onboard fatalities

Severe damage categories are associated with higher fatalities across both groups


## 6 Key Insights

i. Aviation fatalities have declined over time, reflecting enhanced safety standards and regulations

ii. Small aircraft types appear most frequently in accident records

iii. Onboard fatalities dominate in high-risk locations, but ground fatalities cannot be overlooked

iv. Severe aircraft damage strongly correlates with higher fatality counts


## 7 Recommendations

i. Conduct deeper analysis by aircraft type and operator risk profiles

ii. Improve handling of missing onboard fatality data

iii. Incorporate exposure metrics (e.g., flight hours) for more accurate risk normalization



## 8 Next Steps

i. Explore machine learning models to predict accident likelihood or severity

ii. Extend analysis to include weather, operator history, and aircraft age


 

### Tableau Dashboard

https://public.tableau.com/views/AviationAnalysis_17699644461290/AviationCrashAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link