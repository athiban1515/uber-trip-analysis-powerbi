# Dashboard Guide

The report contains three pages: Overview, Time Analysis and Details.

## 1. Overview

**Purpose:** Provide a high-level view of trip activity and key performance indicators.

Analysis areas include:

- Total Bookings and Total Booking Value.
- Average Booking Value, trip distance and trip time.
- Payment type distribution.
- Day versus Night trip distribution.
- Vehicle type performance.
- Daily booking trends.
- Pickup and drop-off location analysis, including frequently used locations.
- Longest/farthest trip information, where included in the final report.

**Interactions:** Date and city filters, metric selectors, dynamic titles, and bookmark-driven information/reset/navigation actions where implemented.

![Overview Dashboard](Screenshots/01_Overview_Analysis.png)

![Project Screenshot](Screenshots/01_Overview_Analysis.png)

## 2. Time Analysis

**Purpose:** Understand when trips take place and how demand varies throughout the day and week.

Analysis areas include:

- Pickup activity in 10-minute intervals.
- Booking activity by hour.
- Weekday patterns.
- Hour-by-weekday comparisons, such as a matrix or heatmap.
- Dynamic metric selection for supported visuals.

**Interactions:** Date and city filters and dynamic metric selection.

![Time_Analysis Dashboard](Screenshots/02_Time_Analysis.png)

## 3. Details

**Purpose:** Provide a record-level view for examining individual trips.

Fields may include Trip ID, Pickup Date/Time, Passenger Count, Vehicle Type, Payment Type, Trip Distance, Booking Value and Pickup Location. Confirm the exact columns shown in the final report.

**Interactions:** Drill-through from summary pages, back navigation and a bookmark/action to return to the full record view where implemented.

![Details Dashboard](Screenshots/03_Details.png)

## 4. Page Information Panels

Each page can include an Info button that opens a short explanation of the page's purpose, metrics and filters. Keep the wording concise and make sure the panel describes only visuals and functionality present on that page.

## 5. Final Screenshot Checklist

- [ ] Overview page at default filter state.
- [ ] Time Analysis page at default filter state.
- [ ] Details page with readable table content.
- [ ] At least one example of an interactive filter or metric selector.
- [ ] Example of drill-through or bookmark interaction, if included.
