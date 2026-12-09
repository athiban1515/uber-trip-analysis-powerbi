# Data Dictionary

The project uses two source tables: **Trip Details** and **Locations**.

## 1. Trip Details

The trip table contains the transactional, trip-level records and acts as the fact table in the model.

| Field | Description |
|---|---|
| Trip ID | Unique identifier for a trip record |
| Pickup Time | Date and time when the trip started |
| Drop-off Time | Date and time when the trip ended |
| Passenger Count | Number of passengers recorded |
| Trip Distance | Recorded trip distance |
| Pickup Location ID | Identifier for the pickup location |
| Drop-off Location ID | Identifier for the drop-off location |
| Fare Amount | Fare amount recorded for the trip |
| Search Fee | Search fee recorded for the trip |
| Vehicle Type | Vehicle category associated with the trip |
| Payment Type | Payment method recorded for the trip |

## 2. Locations

The Locations table provides descriptive information for location identifiers and acts as a lookup/dimension table.

| Field | Description |
|---|---|
| Location ID | Location identifier used by Trip Details |
| Location | Location name or description |
| City | City associated with the location |

## 3. Derived Fields

The report/tutorial derives additional fields for analysis. Confirm which are present in the final PBIX.

| Derived field | Purpose |
|---|---|
| Pickup Date | Date portion of Pickup Time; used to relate trips to the calendar |
| Pickup Hour | Hour component of pickup time for hourly analysis |
| Pickup Time (time) | Time-only value for intraday analysis |
| Trip Type (Day/Night) | Groups trips using the project's pickup-hour rule |
| 10-minute Pickup Time Bin | Groups pickup times into 10-minute intervals |
| Calendar attributes | Day Name and Day Number for weekday analysis |

## Notes

- Check source column types and null/error counts in Power Query.
- Confirm units for Trip Distance and Fare Amount from the supplied dataset/source documentation before interpreting values.
- The approximate source row count is not a substitute for validating the exact imported row count.
