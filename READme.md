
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

<img width="223" height="75" alt="image" src="https://github.com/user-attachments/assets/bf33f05c-36de-44b1-8cf8-b3b378726ada" />


~ Converting accident dates to datetime format and extracting year


<img width="252" height="88" alt="image" src="https://github.com/user-attachments/assets/c2819482-a4a2-40d7-9385-acc67affdf7e" />



<img width="561" height="105" alt="image" src="https://github.com/user-attachments/assets/f0de586a-c960-46b2-9d12-0f732c5ff554" />


~ Handling missing values:

i. Aircraft registration filled as "Unknown"


<img width="437" height="230" alt="image" src="https://github.com/user-attachments/assets/079c77cf-c05a-434e-8650-ba70840d6fbc" />


ii. Rows with missing operator or accident dates removed

<img width="226" height="182" alt="image" src="https://github.com/user-attachments/assets/f2720249-aa3d-426d-8227-a418ffa74e8c" />


~ Removing duplicate records

<img width="285" height="216" alt="image" src="https://github.com/user-attachments/assets/7a55656e-f57a-491d-84f3-e5cfb56f8668" />



~ Exporting a cleaned dataset for visualization and reporting

<img width="265" height="22" alt="image" src="https://github.com/user-attachments/assets/1185ec59-6836-4219-915f-824c93d0b7fb" />


6 Exploratory Data Analysis & Visualizations

~ Fatalities Over Time

<img width="397" height="287" alt="image" src="https://github.com/user-attachments/assets/b92a052b-5d7c-4265-877d-73a4600ea174" />

Bar chart showing total fatalities per year

Indicates a general decline in fatalities, suggesting improvements in aviation technology and safety regulations over time

~ Aircraft Types Most Frequently Involved

<img width="487" height="278" alt="image" src="https://github.com/user-attachments/assets/a0557b4a-d0ec-4ecc-b6dd-a56efda95f37" />

Pie chart of the top 5 aircraft types by crash frequency

Smaller aircraft dominate accident counts, likely due to higher operational exposure

~ Ground vs Onboard Fatalities by Location

<img width="466" height="308" alt="image" src="https://github.com/user-attachments/assets/06b14bc7-d593-45a0-9a15-cf1a38441063" />

Stacked bar chart comparing fatalities in the top 5 locations with known onboard data

Onboard fatalities consistently exceed ground fatalities, though ground fatalities remain significant in certain regions

~ Fatalities by Aircraft Damage Category

Damage categories analyzed:

- sub → Substantial damage

- w/o → Write-off (total loss)

- non → No or minor damage

<img width="392" height="235" alt="image" src="https://github.com/user-attachments/assets/585f5bc0-4af9-43dd-bc76-d367a810d8b4" />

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
