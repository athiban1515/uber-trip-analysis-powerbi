# DAX Measures and Calculated Fields

This document describes the main calculations used in the project. Treat the formulas below as implementation patterns, not a verbatim export of the PBIX. Compare them with the actual measures and calculated columns in your model before publishing exact code.

## 1. Core Measures

| Measure | Logic |
|---|---|
| Total Bookings | Count the Trip ID records |
| Total Booking Value | Sum Fare Amount plus sum Search Fee |
| Average Booking Value | Total Booking Value divided by Total Bookings |
| Total Trip Distance | Sum Trip Distance |
| Average Trip Distance | Average Trip Distance per booking |
| Average Trip Time | Average elapsed time between pickup and drop-off |

Illustrative patterns:

```dax
Total Bookings =
COUNT('Trip Details'[Trip ID])

Total Booking Value =
SUM('Trip Details'[Fare Amount]) +
SUM('Trip Details'[Search Fee])

Average Booking Value =
DIVIDE([Total Booking Value], [Total Bookings])

Total Trip Distance =
SUM('Trip Details'[Trip Distance])
```

Average trip time can be calculated by iterating over trips and using `DATEDIFF` between pickup and drop-off timestamps. Confirm the chosen time unit and treatment of invalid or negative durations.

## 2. Calculated Columns

The report logic includes fields derived from pickup timestamps:

- Pickup Date – date portion of Pickup Time.
- Pickup Hour – hour component of Pickup Time.
- Pickup Time – time-only component for intraday visuals.
- Trip Type – Day/Night classification.
- Pickup Time Bin – 10-minute intervals.

The project rule classifies pickup hours from 17:00 through 05:59 as Night and 06:00 through 16:59 as Day.

## 3. Calendar Attributes

The calendar table spans the minimum and maximum Pickup Date values. It includes Day Name and Day Number. Use Day Number to sort Day Name in weekday visuals.

## 4. Dynamic Metric Selection

A field parameter or equivalent selector allows the report user to switch the metric displayed in selected visuals (for example, bookings, booking value or trip distance). Dynamic titles reflect the selected metric.

## 5. Location Analysis

Pickup and drop-off location analysis uses the location dimension and, for drop-off calculations, activates the inactive relationship with `USERELATIONSHIP`. Ranking and top-location calculations may use functions such as `TOPN`, `RANKX`, `SUMMARIZE`, `FILTER` and `CONCATENATEX`.

## 6. Validation

Before documenting exact formulas, compare each measure with the final PBIX and test it under different slicer selections. Check totals against source data and confirm that pickup and drop-off measures use the correct relationship.
