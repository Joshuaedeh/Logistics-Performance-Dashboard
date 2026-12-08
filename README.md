# Logistics Performance Dashboard | Power BI

## Project Overview

An interactive, seven-page Power BI dashboard designed to evaluate logistics operations, identify operational inefficiencies, monitor key performance indicators (KPIs), and support data-driven business decisions.

The project analyzes logistics performance from January 2022 to December 2024, covering delivery operations, fleet utilization, driver performance, maintenance, safety, customer relationships, and route efficiency.

![Executive Overview](Screenshots/Executive%20Overview.png)

## Business Problem

Logistics companies generate large volumes of operational data across multiple business functions. Without a centralized reporting system, identifying delivery delays, monitoring operational costs, evaluating fleet performance, and assessing customer relationships can be challenging.

This project addresses these challenges by transforming interconnected datasets into a centralized business intelligence solution that supports operational and strategic decision-making.

## Project Objectives

- Monitor overall logistics and delivery performance.
- Identify delivery delays and operational bottlenecks.
- Evaluate fleet utilization and fuel efficiency.
- Assess driver productivity and delivery performance.
- Analyze maintenance expenditure and safety incidents.
- Evaluate customer revenue potential and facility capacity.
- Monitor trip duration, distance, and fuel consumption.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Trips | 85K |
| Total Fleet Revenue | $257.34M |
| On-Time Delivery Rate | 44.61% |
| Late Delivery Rate | 55.39% |
| Average Fleet Utilization | 83.04% |
| Total Maintenance Costs | $5.73M |
| Average Delivery Detention | 106.60 minutes |
| Average Pickup Detention | 76.47 minutes |
| Total Detention Hours | 260.61K |
| Active Drivers | 124 |
| Total Customers | 200 |
| Total Facilities | 50 |
| Annual Customer Revenue Potential | $537.65M |
| Total Safety Incidents | 170 |
| Preventable Safety Incidents | 64 |
| Total Vehicle Damage Cost | $1.60M |
| Total Trip Distance | 122M miles |
| Average Trip Duration | 25.01 hours |
| Total Fuel Consumed | 18.9M gallons |

Figures are displayed using the dashboard's reporting precision.

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Source data |
| Power Query | Data cleaning and transformation |
| Power BI Desktop | Data modelling and visualization |
| DAX | KPI calculations and analytical measures |
| GitHub | Project documentation and portfolio presentation |

## Dataset Description

The project uses an Excel-based logistics dataset obtained from a previous capstone project.

- **Reporting Period:** January 2022 – December 2024
- **Original File Format:** Microsoft Excel
- **Data Model:** 15 tables
- **Business Domain:** Logistics and Transportation
- **Dashboard Pages:** 7

### Dimension Tables

- Calendar
- Customers
- Drivers
- Facilities
- Routes
- Trailers
- Trucks

### Transactional and Performance Tables

- Delivery Events
- Driver Monthly Metrics
- Fuel Purchases
- Loads
- Maintenance Records
- Safety Incidents
- Trips
- Truck Utilization Metrics

## Data Cleaning and Transformation

Power Query was used to prepare the datasets for analysis.

The transformation process included:

- Importing multiple Excel tables into Power BI.
- Promoting appropriate column headers.
- Assigning appropriate data types.
- Removing duplicate records from the Delivery Events table.
- Creating a date column for monthly driver performance analysis.
- Preparing datasets for relational data modelling.

Additional validation was performed to identify incorrect aggregations, inconsistent calculations, and reporting discrepancies.

## Data Modelling

A multi-fact relational data model was developed using shared dimension tables and transactional datasets.

The model follows a fact constellation approach, connecting multiple business functions within a centralized reporting environment.

The modelling approach supports:

- Cross-functional performance analysis.
- Date-based reporting.
- Truck-level and driver-level analysis.
- Customer and facility performance evaluation.
- Filtering through shared dimension tables.

### Data Model

![Data Model](Screenshots/Data%20Model.png)

## Key DAX Measures

Custom DAX measures were developed to calculate business performance indicators.

### Total Trips

```dax
Total Trips = COUNTROWS(trips)
```

### Total Fleet Revenue

```dax
Total Fleet Revenue =
SUM(truck_utilization_metrics[total_revenue])
```

### Total Driver Revenue

```dax
Total Driver Revenue =
SUM(driver_monthly_metrics[total_revenue])
```

### Total Maintenance Costs

```dax
Total Maintenance Costs =
SUM(maintenance_records[total_cost])
```

### Total Driver Trips

```dax
Total Driver Trips =
SUM(driver_monthly_metrics[trips_completed])
```

### Total Miles Driven

```dax
Total Miles Driven =
SUM(truck_utilization_metrics[total_miles])
```

### Total Distance

```dax
Total Distance (Miles) =
SUM(trips[actual_distance_miles])
```

## Dashboard Pages

### 1. Executive Overview

Provides a high-level summary of logistics performance, including:

- Total trips.
- On-time delivery performance.
- Average delivery detention.
- Monthly trip volume.
- Customer trip volume.
- Geographical delivery distribution.

![Executive Overview](Screenshots/Executive%20Overview.png)

### 2. Delivery Operations

Evaluates delivery performance and identifies potential operational bottlenecks.

Key metrics include:

- Total deliveries.
- Late deliveries.
- Total detention hours.
- Average pickup detention.
- Facility-level detention.
- Late deliveries by state.
- Delivery volume by facility.

![Delivery Operations](Screenshots/Delivery%20Operations.png)

### 3. Fleet Performance

Monitors fleet productivity, revenue generation, utilization, fuel efficiency, and maintenance expenditure.

Key metrics include:

- Total fleet revenue.
- Total miles driven.
- Average fleet utilization.
- Total maintenance costs.
- Monthly revenue trends.
- Truck-level fuel efficiency.
- Truck-level maintenance costs.

![Fleet Performance](Screenshots/Fleet%20Performance.png)

### 4. Driver Performance

Evaluates driver productivity, revenue contribution, and delivery performance.

Key metrics include:

- Total active drivers.
- Total driver trips.
- Total driver revenue.
- Average driver on-time delivery rate.
- Top drivers by revenue.
- Top drivers by completed trips.
- Top drivers by on-time delivery rate.

![Driver Performance](Screenshots/Driver%20Performance.png)

### 5. Maintenance & Safety

Examines maintenance expenditure, vehicle downtime, safety incidents, and associated damage costs.

Key metrics include:

- Total maintenance records.
- Total downtime hours.
- Total safety incidents.
- Total vehicle damage costs.
- Maintenance expenditure by type.
- Monthly maintenance cost trends.
- Preventable and non-preventable incidents.

![Maintenance and Safety](Screenshots/Maintenance%20%26%20Safety.png)

### 6. Customer & Facility Analysis

Evaluates customer relationships, revenue potential, and facility capacity.

Key metrics include:

- Total customers.
- Annual customer revenue potential.
- Total facilities.
- Total dock doors.
- Customer distribution by type.
- Facility distribution by type.
- Dock door capacity by facility.

![Customer and Facility Analysis](Screenshots/Customer%20%26%20Facility%20Analysis.png)

### 7. Trip & Route Analysis

Analyzes trip distances, duration, fuel consumption, and truck-level fuel efficiency.

Key metrics include:

- Total distance travelled.
- Average trip duration.
- Total fuel consumed.
- Monthly distance travelled.
- Truck-level fuel consumption.
- Average trip duration by truck.
- Truck-level fuel efficiency.

![Trip and Route Analysis](Screenshots/Trips%20%26%20Route%20Analysis.png)

## Key Business Insights

### 1. Delivery Punctuality Requires Improvement

Only 44.61% of deliveries were completed on time, while 55.39% were not on time.

This indicates a significant opportunity to improve delivery reliability through better scheduling, dispatch coordination, and operational monitoring.

### 2. Delivery Detention Is a Major Operational Concern

Average delivery detention was 106.60 minutes, compared with average pickup detention of 76.47 minutes.

Delivery detention was approximately 39.4% higher than pickup detention, highlighting the need to investigate unloading processes and delivery facility operations.

### 3. Geographical Delivery Performance Requires Investigation

California recorded the highest number of late deliveries and the highest overall delivery volume.

Late delivery rates should therefore be evaluated alongside delivery volumes before concluding which state has the poorest delivery performance.

### 4. Fleet Maintenance Represents a Significant Operational Expense

Total recorded maintenance expenditure amounted to $5.73 million.

Truck TRK00003 recorded the highest individual maintenance expenditure at approximately $90,000, highlighting the importance of vehicle-level cost monitoring.

### 5. Customer Concentration Presents Strategic Opportunities

First Group recorded the highest trip volume and annual revenue potential, making it an important customer for retention and account management.

The total annual revenue potential across 200 customers was $537.65 million.

### 6. Facility Capacity and Delivery Activity

Nashville Distribution Center recorded the highest delivery volume and dock door capacity.

This makes it an important facility for further capacity planning and operational performance monitoring.

### 7. Safety Performance Can Be Improved

Of the 170 recorded safety incidents, 64 were classified as preventable, representing approximately 37.65% of all incidents.

Recorded vehicle damage costs amounted to $1.60 million.

These findings highlight opportunities for stronger safety management and incident prevention.

### 8. Driver Delivery Performance Requires Attention

The average driver on-time delivery rate was 44.6%, while the highest recorded average among the ranked drivers was 50.77%.

This suggests that delivery reliability challenges may extend beyond individual driver performance and warrant investigation into broader operational processes.

## Business Recommendations

| Business Area | Recommendation |
|---|---|
| Delivery Operations | Improve dispatch scheduling and investigate recurring delivery delays. |
| Facility Management | Review loading and unloading procedures to reduce detention time. |
| Regional Performance | Evaluate late delivery rates relative to regional delivery volumes. |
| Fleet Management | Monitor high-cost vehicles and evaluate preventive maintenance effectiveness. |
| Driver Management | Monitor driver productivity while investigating operational factors affecting punctuality. |
| Safety Management | Strengthen driver safety training and incident prevention measures. |
| Customer Management | Prioritize high-value customer retention and account development. |
| Capacity Planning | Evaluate facility throughput and dock door utilization. |
| Fuel Management | Monitor fuel consumption relative to distance travelled and vehicle operating conditions. |

## Data Validation and Quality Assurance

During dashboard development, several analytical issues were identified and corrected:

- Incorrect summation of driver on-time delivery rates.
- Incorrect aggregation of fuel efficiency metrics.
- Incorrect aggregation of average trip duration.
- Non-chronological sorting of monthly performance trends.
- Incorrect aggregation of facility dock door capacity.
- Inconsistent maintenance cost calculations across dashboard pages.
- Incorrect truck-level filter context for maintenance expenditure.

Maintenance expenditure was standardized using the Maintenance Records table.

The shared Trucks dimension was used to ensure that maintenance costs were evaluated within the appropriate truck-level filter context.

These corrections improved the consistency, interpretability, and reliability of the dashboard.

## Data Limitations

Some performance metrics differ across transactional and monthly summary tables.

| Metric | Source 1 | Source 2 |
|---|---:|---:|
| Revenue | Fleet: $257.34M | Driver: $257.26M |
| Trips | Trip Records: 85K | Driver Summaries: 84K |
| Distance | Fleet Records: 119.7M miles | Trip Records: 122M miles |

These differences may reflect variations in reporting coverage, aggregation methods, or data completeness. Their exact causes have not been independently verified.

Additional limitations include:

- Fuel efficiency and driver delivery rates calculated using averages of recorded metrics may differ from weighted performance calculations.
- Annual customer revenue potential represents estimated opportunity rather than realized revenue.
- Delivery volumes and incident counts should be normalized where appropriate for fair comparisons.
- The original dataset provenance has not been independently verified.

The findings should therefore be interpreted within the context of the supplied dataset.

## Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- Relational Data Modelling
- DAX Calculations
- KPI Development
- Business Intelligence
- Interactive Dashboard Development
- Data Validation
- Business Performance Analysis
- Data Storytelling
- Analytical Problem-Solving

## Repository Structure

    Logistics-Performance-Dashboard/
    |
    |-- Screenshots/
    |   |-- Executive Overview.png
    |   |-- Delivery Operations.png
    |   |-- Fleet Performance.png
    |   |-- Driver Performance.png
    |   |-- Maintenance & Safety.png
    |   |-- Customer & Facility Analysis.png
    |   |-- Trips & Route Analysis.png
    |   |-- Data Model.png
    |
    |-- Logistics Dashboard Power BI.pbix
    |-- README.md

## Data Availability and Confidentiality

The underlying dataset and Power BI project file are not publicly available due to data confidentiality and distribution restrictions.

This repository serves as a portfolio case study, showcasing the dashboard design, analytical methodology, selected DAX calculations, business insights, and recommendations without distributing the underlying dataset.

## Conclusion

This project demonstrates how Power BI can transform interconnected logistics datasets into a comprehensive business intelligence solution.

By combining data transformation, relational modelling, DAX calculations, interactive visualization, and business analysis, the dashboard provides a structured approach to monitoring logistics performance and identifying opportunities for operational improvement.

## Author

**Joshua Edeh**

Data Analyst | Business Intelligence | Power BI | Excel

Passionate about transforming complex data into meaningful insights that support better business decisions.

**GitHub:** [Joshuaedeh](https://github.com/Joshuaedeh)
