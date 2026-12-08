# Logistics Performance Dashboard
An interactive Power BI dashboard designed to analyze logistics operations and provide insights into fleet efficiency, driver performance, delivery performance, maintenance activities, safety incidents, and customer operations.

The project transforms operational data into actionable insights that support better decision-making and performance monitoring

## Project Objectives
- Monitor overall logistics and delivery performance.
- Evaluate fleet utilization and operational efficiency.
- Analyze driver productivity and performance
- Monitor maintenance activities and safety incidents.
- Identify delivery delays and detention patterns.
- Examine customer and facility performance.
- Analyze trip, route, fuel, and distance metrics.

## Dataset Description
The project uses a logistics dataset obtained from a previous capstone project, covering operational activities from January 1, 2022, to September 26, 2024.

- **Original file format:** Microsoft Excel
- **Reporting period:** January 2022 – September 2024
- **Data model:** 15 tables
- **Business domain:** Logistics and transportation

### Data Model Tables

| Table | Analytical purpose |
|---|---|
| Calendar | Date-based and time-series analysis |
| Customers | Customer performance analysis |
| Delivery_events | Delivery performance and event tracking |
| Driver monthly metrics | Monthly driver performance analysis |
| Drivers | Driver information |
| Facilities | Facility-level analysis |
| Fuel Purchases | Fuel consumption and expenditure analysis |
| Loads | Load and shipment analysis |
| Maintenance Records | Vehicle maintenance analysis |
| Routes | Route performance analysis |
| Safety incidents | Operational safety analysis |
| Trailers | Trailer information |
| Trips | Trip and transportation analysis |
| Truck utilization metrics | Fleet utilization analysis |
| Trucks | Truck information |

## Data Modeling

A relational data model consisting of 15 interconnected tables was developed in Power BI to support comprehensive logistics performance analysis.

The model follows a fact constellation architecture, integrating multiple operational fact tables with shared dimension tables.

### Modeling Techniques

- Fact and dimension table organization.
- One-to-many relationship management.
- Active and inactive relationships.
- Dedicated Calendar table for time-based analysis.
- Integration of multiple operational datasets.
- DAX-based measures for performance monitoring and KPI development.

This structure supports cross-functional analysis across delivery operations, fleet utilization, driver performance, maintenance, safety, customer operations, and trip and route performance.

### Data Model Preview

![Data Model](Screenshots/Data%20Model.png)

## Data Cleaning and Transformation

Power Query was used to prepare the logistics datasets for data modeling, analysis, and visualization in Power BI.

The data preparation process included:

- Importing operational datasets from Microsoft Excel.
- Navigating and selecting relevant source tables.
- Promoting the first row to column headers.
- Assigning appropriate data types to support accurate calculations and analysis.
- Applying duplicate removal to the delivery events table to reduce the risk of inaccurate delivery metrics.
- Extracting date values in the driver monthly metrics table to support time-based performance analysis.

These transformations prepared the datasets for relational modeling, DAX calculations, and interactive performance reporting.

## Dashboard Pages
The dashboard consists of seven interactive pages:
- Executive Overview: High-level operational KPIs and performance summary.
- Delivery Operations: Delivery efficiency, on-time performance, and detention analysis.
- Fleet Performance: Fleet utilization and vehicle performance.
- Driver Performance: Driver productivity, performance metrics, and operational contribution.
- Maintenance & Safety: Maintenance activities and safety incident analysis.
- Customer & Facility: Customer performance and facility-level insights.
- Trip & Route Analysis: Trip activity, distance, and fuel consumption analysis.

## Tools & Technologies
- Microsoft Power BI
- Power Query: Data cleaning and transformation
- DAX: Calculated measures and KPI development
- Data Modeling: Relationships between operational datasets.

## Project Files
- Power BI dashboard (.pbix)
- Dashboard screenshots

## Key Skills Demonstrated
- Data cleaning and transformation
- Data modeling and relationship management
- DAX calculations and measure development
- KPI development
- Interactive dashboard design
- Business intelligence and operational analysis
- Data visualization and storytelling

## How to Explore
Download the .pbix file from this repository and open it using Microsoft Power BI Desktop to interact with the complete dashboard.

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](Screenshots/Executive%20Overview.png)

### 2. Delivery Operations
![Delivery Operations](Screenshots/Delivery%20Operations.png)

### 3. Fleet Performance
![Fleet Performance](Screenshots/Fleet%20Performance.png)

### 4. Driver Performance
![Driver Performance](Screenshots/Driver%20Performance.png)

### 5. Maintenance & Safety
![Maintenance & Safety](Screenshots/Maintenance%20%26%20Safety.png)

### 6. Customer & Facility Analysis
![Customer & Facility Analysis](Screenshots/Customer%20%26%20Facility%20Analysis.png)

### 7. Trips & Route Analysis
![Trips & Route Analysis](Screenshots/Trips%20%26%20Route%20Analysis.png)

## Author
Joshua Edeh

Data Analyst | Business Intelligence
