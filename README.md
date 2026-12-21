# Uber Trip Analysis \| Power BI

An interactive Power BI report exploring New York City Uber trip
activity for June 2024. The report analyses booking volume and value,
trip distance and duration, payment preferences, vehicle usage, pickup
and drop-off hotspots, and time-based demand patterns.

> **Data scope:** The tutorial dataset represents New York City trips
> for June 2024. It contains approximately 103,728 trip records and a
> separate location lookup table. This is a city- and month-specific
> analysis, not a global Uber performance report. Confirm the exact
> figures against the final source files before publishing.

## Project objectives

-   Monitor trip volume, booking value, average booking value, distance
    and trip duration.
-   Compare trip activity by payment method, day/night classification
    and vehicle type.
-   Identify daily and intraday demand patterns.
-   Explore frequently used pickup and drop-off locations.
-   Provide record-level detail through drill-through.
-   Demonstrate Power BI data modelling, DAX, bookmarks, dynamic
    measures and report navigation.

## Report pages

### 1. Overview

Executive summary of trip activity with KPI cards, payment and day/night
analysis, vehicle-type comparison, daily bookings, and location
insights.

![Overview Dashboard](assets/Overview_dashboard.gif)

### 2. Time Analysis

Time-based exploration of bookings, booking value and trip distance by
10-minute pickup-time intervals, day of week, and hour/day combinations.

![Overview Dashboard](assets/Time_analysis_dashboard.gif)

### 3. Details

Trip-level table for investigating records behind summary visuals.
Supports drill-through and a bookmark to show the full unfiltered
dataset.

![Overview Dashboard](assets/Details_dashboard.gif)

## Data model

The report uses three logical tables:

-   **Trip Details** --- central fact table; one row represents one
    trip.
-   **Locations** --- location lookup dimension used for pickup and
    drop-off descriptions.
-   **Calendar Table** --- date dimension created from the minimum and
    maximum pickup dates.

The Locations table has an active relationship to the pickup location ID
and an inactive relationship to the drop-off location ID. DAX
`USERELATIONSHIP` is used when a calculation needs the drop-off
relationship.

## Key Power BI capabilities

-   Power Query data-quality profiling
-   Star-schema modelling
-   Active and inactive relationships
-   DAX measures and calculated columns
-   Date table and weekday sorting
-   Field parameter / dynamic measure selector
-   Dynamic visual titles
-   Conditional formatting
-   Slicers and visual interactions
-   Drill-through to trip details
-   Bookmarks and action buttons
-   Page navigation

## Tools

-   Microsoft Power BI Desktop
-   Power Query
-   DAX
-   Excel source files

## Repository structure

``` text
uber-trip-analysis-powerbi/
├── Uber_Trip_Analysis.pbix
├── data/
│   └── README.md
├── docs/
│   ├── Project_Overview.md
│   ├── Data_Dictionary.md
│   ├── Data_Preparation_and_Model.md
│   ├── DAX_Measures.md
│   ├── Dashboard_Guide.md
│   ├── Business_Insights.md
│   └── Master_Project_Plan.md
├── screenshots/
│   ├── Overview.png
│   ├── Time_Analysis.png
│   └── Details.png
└── README.md
```

Adjust filenames and folders to match the final GitHub repository.

## How to view the project

1.  Download the `.pbix` file from this repository.
2.  Open it using Power BI Desktop.
3.  Use the page navigator to move between Overview, Time Analysis and
    Details.
4.  Use the date and city slicers to filter the report.
5.  Use the information icon to open the page/data explanation panel,
    where implemented.
6.  Use drill-through from supported visuals to inspect underlying trip
    records.

## Data and interpretation notes

-   The analysis period is June 2024; it does not provide year-over-year
    or long-term trend analysis.
-   The source data is described in the tutorial as New York City trip
    data. It should not be presented as official company-wide Uber data
    unless its provenance independently confirms that.
-   Booking value is calculated as fare amount plus search fee,
    following the tutorial's definition. Confirm that this definition is
    appropriate for the supplied data before describing it as revenue.
-   The day/night classification is a business rule based on pickup
    hour. The tutorial classifies hours greater than or equal to 17 and
    earlier than 6 as night; all other hours are classified as day.
    Document this cutoff clearly.
-   Trip distance is measured in miles in the tutorial.
-   A highest-volume pickup or drop-off location is a hotspot in this
    dataset; it does not by itself prove driver availability,
    profitability or customer satisfaction.

## Documentation

See the `docs/` folder for the project overview, data dictionary,
transformation and modelling notes, DAX concepts, page guide,
business-insight template and master implementation plan.
