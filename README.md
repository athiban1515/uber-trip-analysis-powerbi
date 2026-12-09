# Uber Trip Analysis | Power BI

An interactive Power BI project exploring New York City Uber trip data for June 2024. The report analyses booking activity, booking value, trip distance, vehicle performance, payment preferences, location patterns and time-based demand.

## Project Overview

This project uses Power BI to transform trip-level data into an interactive report with three pages:

- **Overview** – high-level booking KPIs, payment and vehicle analysis, day/night patterns and location performance.
- **Time Analysis** – booking activity by pickup time, hour and day of the week.
- **Details** – trip-level records for examining individual bookings.

## Tools & Skills

- Power BI Desktop
- Power Query for data inspection and preparation
- DAX measures and calculated columns
- Data modelling with fact and dimension tables
- Interactive report features: slicers, dynamic metric selection, bookmarks, page navigation and drill-through

## Data

The analysis is based on New York City trip records for **June 2024**. The source data contains a trip details table and a location lookup table. The trip table contains approximately 103K records; validate the exact row count against the source files used in the final PBIX.

See [Data Dictionary](Documentation/Data_Dictionary.md) and [Data Preparation & Data Model](Documentation/Data_Preparation_and_Model.md).

## Documentation

| Document | Description |
|---|---|
| [Project Overview](Documentation/Project_Overview.md) | Business context, objectives and scope |
| [Data Dictionary](Documentation/Data_Dictionary.md) | Source tables and field descriptions |
| [Data Preparation & Data Model](Documentation/Data_Preparation_and_Model.md) | Power Query steps and model relationships |
| [DAX Measures](Documentation/DAX_Measures.md) | Main measures and calculated fields |
| [Dashboard Guide](Documentation/Dashboard_Guide.md) | Purpose and functionality of each report page |
| [Business Insights](Documentation/Business_Insights.md) | Template for recording validated findings |
| [Master Project Plan](Documentation/Master_Project_Plan.md) | End-to-end build and review checklist |

## Key Analysis Areas

- Booking volume and booking value
- Average booking value and trip distance
- Vehicle type and payment method distribution
- Day versus night trip patterns
- Pickup and drop-off location hotspots
- Daily, hourly and weekday demand patterns

## Important Definitions

- **Booking Value** is defined in this project as fare amount plus search fee. It should not automatically be interpreted as Uber's revenue, driver earnings or gross bookings.
- **Day/Night classification** is a project-defined grouping: Night covers pickup hours from 5:00 PM through 5:59 AM; Day covers 6:00 AM through 4:59 PM.
- The dataset represents a limited period and geography (New York City, June 2024); findings should not be generalized to all Uber trips or other periods.

## Repository Structure

```text
uber-trip-analysis-powerbi/
│
├── PowerBI/
│   └── Uber_Trip_Analysis.pbix
│
├── Dataset/
│   └── Location Table.xlsx
|   └── User Trip Details.xlsx
│
├── Documentation/
│   ├── Project_Overview.md
│   ├── Data_Dictionary.md
│   └── Business_Insights.md
│
├── Screenshots/
│   ├── Overview.png
│   ├── Time_Analysis.png
│   └── Details.png
│
├── Report/
│   └── Uber_Trip_Analysis.pdf
│
└── README.md
```

## Project Status

The report build is complete. Documentation and final validation are in progress. Screenshots and verified business findings can be added after checking the final PBIX.

---
