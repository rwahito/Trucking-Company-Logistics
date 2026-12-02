# TRUCKING COMPANY LOGISTICS REPORT
### **Period: 2022: 2024** 
### Introduction
This dataset simulates the logistics operations of a trucking company over a three-year period from 2022 to 2024. It provides a comprehensive view of the company’s transportation and logistics activities, covering key operational entities and transactional records. The dataset is structured around six main reference tables: Customers, Drivers, Facilities, Trailers, Trucks & Routes, alongside transactional tables that capture day–to-day business activities.

The primary Objective of this analysis is to evaluate the company’s operational and financial performance throughout the period. Specifically, the analysis will examine revenue generated across different customers, assess driver performance, evaluate truck 7 trailer utilization, monitor fuel consumption and maintenance costs, and investigate delivery efficiency and safety performance. Ultimately, the analysis aims to identify operational trends, highlight inefficiencies, uncover areas of improvement, and provide data-driven recommendations to support management decision-making and improve overall business performance.

### Tool:
i.	Excel - Data cleaning, data transformation, analysis, and visualizations
- Excel File: [Click here](https://docs.google.com/spreadsheets/d/1luFahQuXxPQxXYMues86Var7Hcq-z9Sak_kzQzWWQLU/edit?usp=drive_link)
- Dataset: [Click here](https://www.kaggle.com/datasets/yogape/logistics-operations-database)
### **Data cleaning & preparations**
1.	New columns:
    - Driver's name (Drivers table): Concatenated the driver's first & last names, which were in separate columns.
    - Added Month and year columns in two tables: delivery events, driver’s monthly metrics.
    - Added a driver's tenure column in the drivers table to calculate the time the driver has been working with the company before their termination date.

### Relationships identified within the dataset: 
1.	Delivery events [facility id] – facilities [facility id] *:1
2.	Delivery events[load id] – loads [load id] *:1
3.	Fuel purchases [driver id] – Drivers [driver id] *:1
4.	Loads [customer id] – customers [customer id] *:1
5.	Maintenance records [truck id] – trucks [truck_id] *:1
6.	Safety incidents[driver id] – driver [driver id] *:1
7.	Safety incidents [truck id] – trucks [truck id] *:1
8.	Trips [driver id] – driver [driver id] *:1
9.	Trips [load id] – loads [load id] *:1
10.	Trips [trailer id] – trailers [trailer id] *:1
11.	Trips [truck id] – trucks [truck id] *:1

### Guiding questions:
Definations
•	Operations refer to all the activities, resources and processes involved in moving freight from the point of origin to its destination.
•	
### 1. Overall business performance
Objective: Establish how the trucking company performed between 2022 and 2024.
1.	How has the company's overall revenue changed from 2022 to 2024?
2.	How many loads and trips did the company handle each year?
3.	What proportion of booked loads were successfully completed?
4.	How has the company's operational activity changed over the three years?
5.	Which months recorded the highest and lowest revenue?
6.	Is revenue growth accompanied by an increase in completed loads and trips?
7.	Which operational factors appear to have the greatest influence on business performance?
Tables: Loads, Trips, Customers, Driver Monthly Metrics, Truck Utilization Metrics.

### 2. Customer and revenue performance
Objective: Understand where the company's revenue comes from and identify its most valuable customers.
1.	Which customers generate the highest total revenue?
2.	What percentage of total revenue comes from the top five customers?
3.	Which customer types contribute the most revenue?
4.	Which customers have the highest number of loads?
5.	Are there customers with high shipment volumes but relatively low revenue?
6.	Which customers have inactive, suspended or terminated contracts?
7.	How does revenue potential compare with actual revenue generated?
8.	Which customers have the highest concentration of accessorial charges?
9.	How do payment terms vary across customers, and which customers may require closer payment monitoring?
Tables: Customers, Loads.
Business value: Identify key accounts, revenue concentration risks and opportunities to improve customer profitability.

### 3. Driver performance
Objective: Evaluate driver productivity, efficiency and reliability.
1.	Which drivers complete the highest number of trips?
2.	Which drivers generate the highest revenue?
3.	Which drivers cover the highest total mileage?
4.	Which drivers achieve the highest on-time delivery rates?
5.	How does fuel efficiency (MPG) vary across drivers?
6.	Is there a relationship between driver experience and performance?
7.	Which drivers record the highest idle hours?
8.	Which drivers have the highest number of safety incidents?
9.	Do drivers with lower on-time delivery rates also experience higher downtime?
10.	How does driver performance change month over month?
11.	Are terminated drivers associated with any notable differences in performance before termination?
Tables: Drivers, Trips, Driver Monthly Metrics, Safety Incidents.
Business value: Identify high-performing drivers, training needs, and opportunities to improve fleet productivity.

### 4. Truck performance and utilization
Objective: Determine whether the company's trucks are being used efficiently.
1.	Which trucks complete the highest number of trips? 
2.	Which trucks generate the highest revenue? 
3.	Which trucks cover the highest mileage? 
4.	What is the average utilization rate across the fleet? 
5.	Which trucks have the highest and lowest utilization rates? 
6.	Which trucks experience the most frequent maintenance events? 
7.	Which trucks incur the highest maintenance costs? 
8.	Is there a relationship between truck age and maintenance expenditure?
9.	Which trucks experience the most downtime?
10.	Are trucks with high utilization also generating higher revenue?
11.	How does fuel efficiency vary across different truck models?
12.	Are inactive trucks contributing to underutilization of the fleet?
Tables: Trucks, Trips, Truck Utilization Metrics, Maintenance Records, Fuel Purchases.
Business value: Identify underutilised assets, high-maintenance trucks and opportunities to improve fleet allocation.

# 1. Executive Summary
#### To get the full report: [click here](https://github.com/rwahito/Trucking-Company-Logistics/blob/main/Trucking%20Company%20Logistics%20Performance%20Report.pdf)
The company generated $262.5M in revenue across 85,410 loads/trips over three years, operating 120 trucks, 180 trailers, 150 drivers, and 50 facilities. Performance is stable but flat: revenue moved less than 1% a year. The main findings:
-	Revenue is flat. 2022 was the peak year ($87.85M); 2023 dipped 1.0% and 2024 recovered 0.9% to $87.72M.
-	Contract business leads. Contract customers bring in 37.6% of revenue and 37.7% of loads.
-	Fleet utilization averages 83.0%, with a spread of about 13 points between the best and worst trucks.
-	Maintenance cost $5.73M across 2,920 records, and 2024 spend fell 7.6% from 2023.
-	Safety: 170 incidents recorded, led by DOT violations (39) and accidents (35).
-	Driver on-time delivery rates are low (about 47–49% for the top 10), which needs 

## Recommendations
1.	Investigate on-time delivery. Confirm the metric, then find the causes by route, facility, and customer type.
2.	Raise utilization in the weakest trucks. Moving the bottom 20 trucks toward the fleet average would add capacity without new equipment.
3.	Grow beyond flat revenue. Contract work is the strongest segment, and Automotive and Food/Beverage are the strongest freight types.
4.	Win back inactive customers (32 accounts), starting with larger names.
5.	Plan for October peaks in staffing and maintenance, since it leads to revenue, trips, and maintenance costs.
6.	Review safety for repeat drivers and the DOT violation trend.
7.	Reconcile the data sources noted in Section 7 so that one set of totals is used.

## Dashboards
### Overview

<img width="733" height="340" alt="Overview" src="https://github.com/user-attachments/assets/7d2cc635-7808-4ea1-95bd-72c66a2601dd" />

### Customers

<img width="749" height="320" alt="Customer Performance" src="https://github.com/user-attachments/assets/ccf0ed65-8e84-436d-b3bf-999703901a3d" />

### Driver

<img width="617" height="296" alt="Drivers performance" src="https://github.com/user-attachments/assets/587d65a5-398a-441e-9d5d-138b1075254b" />

### Maintenance

<img width="716" height="335" alt="Maintenance" src="https://github.com/user-attachments/assets/d1276fdd-e5d8-4e32-b904-072572eaf0c8" />
