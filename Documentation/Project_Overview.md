# Project Overview

## 1. Background

This project analyses New York City Uber trip data for June 2024 using Power BI. The goal is to turn trip-level records into an interactive report that helps explore booking activity, trip value, vehicle usage, payment preferences, location patterns and demand over time.

## 2. Business Objectives

- Monitor booking volume and booking value.
- Understand trip distance and duration patterns.
- Compare performance across vehicle types.
- Examine payment preferences and day/night activity.
- Identify frequently used pickup and drop-off locations.
- Explore how demand changes by hour and day of the week.

## 3. Dataset Scope

- **Geography:** New York City
- **Period:** June 2024
- **Main tables:** Trip Details and Locations
- **Trip records:** approximately 103K in the tutorial dataset; confirm the exact count in the final source file.

This is a time- and location-bounded sample, not a representation of all Uber activity.

## 4. Report Pages

1. **Overview:** headline KPIs and booking, vehicle, payment, day/night and location analysis.
2. **Time Analysis:** pickup activity across 10-minute intervals, hours and weekdays.
3. **Details:** trip-level records for detailed inspection and drill-through.

See [Dashboard Guide](Dashboard_Guide.md) for page-level descriptions.

## 5. Tools and Techniques

Power BI Desktop, Power Query, DAX, dimensional modelling, slicers, field parameters/dynamic metric selection, bookmarks, navigation actions and drill-through.

## 6. Metric Definitions

- **Total Bookings:** count of trip records / Trip IDs.
- **Total Booking Value:** Fare Amount plus Search Fee, aggregated across trips.
- **Average Booking Value:** Total Booking Value divided by Total Bookings.
- **Trip Duration:** elapsed time between pickup and drop-off timestamps.
- **Day/Night:** a custom classification based on pickup hour (Night: 5 PM to before 6 AM).

Metric definitions should be checked against the final PBIX before publication.
