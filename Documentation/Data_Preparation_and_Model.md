# Data Preparation and Data Model

## 1. Data Preparation

Power Query is used to connect to and inspect the source tables.

Recommended validation steps:

1. Confirm that the expected Trip Details and Locations tables are loaded.
2. Check data types for IDs, timestamps, numeric measures and descriptive fields.
3. Review column quality, distribution and profile indicators.
4. Check for nulls, errors, duplicate identifiers and unexpected values.
5. Confirm that pickup/drop-off timestamps and numeric fields are valid for analysis.
6. Apply only the transformations required by the actual source data.

The tutorial reports that no major cleaning was required, but this should be verified against the files used in the final PBIX rather than assumed.

## 2. Model Design

The model follows a simple dimensional structure:

- **Fact table:** Trip Details – one row per trip record.
- **Location dimension:** Locations – descriptive attributes for location IDs.
- **Calendar dimension:** Calendar – date attributes used for time-based analysis.

## 3. Relationships

The intended relationship design is:

- Calendar[Date] to Trip Details[Pickup Date] – active relationship.
- Locations[Location ID] to Trip Details[Pickup Location ID] – active relationship.
- Locations[Location ID] to Trip Details[Drop-off Location ID] – inactive relationship.

The two location roles use the same lookup table. Measures that analyse drop-off locations need to activate the inactive relationship (for example, with DAX `USERELATIONSHIP`). Verify relationship cardinality, filter direction and active/inactive status in Model view.

## 4. Calendar Table

A calendar table is created over the minimum and maximum pickup dates. It includes date attributes such as Day Name and Day Number. Day Name should be sorted by Day Number so weekday visuals follow calendar order rather than alphabetical order.

## 5. Model Validation Checklist

- [ ] Trip ID uniqueness and expected fact-table grain confirmed.
- [ ] Relationship cardinality and filter direction checked.
- [ ] Pickup location relationship active.
- [ ] Drop-off location relationship inactive.
- [ ] Calendar relationship uses the intended pickup date.
- [ ] Day Name sorted by Day Number.
- [ ] Measures respond correctly to date, city and other report filters.
