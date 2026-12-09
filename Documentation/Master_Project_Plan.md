# Master Project Plan

Use this checklist to review the project build, validate the report and prepare to explain it in interviews.

## Phase 1 – Understand the Business Problem

- [ ] Define the goal: analyse trip activity, booking value, vehicle usage, payment preferences, locations and time patterns.
- [ ] Confirm the dataset scope: New York City, June 2024.
- [ ] Identify the questions each report page should answer.

## Phase 2 – Understand the Data

- [ ] Inspect Trip Details and Locations.
- [ ] Understand the grain of the trip table.
- [ ] Review field meanings and data types.
- [ ] Confirm units for distance and monetary fields.
- [ ] Validate row counts, nulls, errors and duplicate IDs.

## Phase 3 – Prepare Data in Power Query

- [ ] Connect to source files.
- [ ] Review column quality, distribution and profiles.
- [ ] Correct data types where required.
- [ ] Handle only verified data-quality issues.
- [ ] Apply and document required transformations.

## Phase 4 – Build the Data Model

- [ ] Use Trip Details as the fact table.
- [ ] Use Locations as the location dimension.
- [ ] Create a Calendar table.
- [ ] Derive Pickup Date from Pickup Time.
- [ ] Create the active pickup-location relationship.
- [ ] Create the inactive drop-off-location relationship.
- [ ] Validate cardinality and filter direction.
- [ ] Sort weekday names by weekday number.

## Phase 5 – Create DAX

- [ ] Total Bookings.
- [ ] Total Booking Value.
- [ ] Average Booking Value.
- [ ] Total and Average Trip Distance.
- [ ] Average Trip Time.
- [ ] Pickup hour, Day/Night and 10-minute time-bin fields.
- [ ] Dynamic metric selector and dynamic titles.
- [ ] Pickup and drop-off location measures.
- [ ] Farthest trip details, if shown.
- [ ] Validate calculations under slicers and compare with source totals.

## Phase 6 – Build Report Pages

- [ ] Overview: KPIs, payment, day/night, vehicle, daily trends and location analysis.
- [ ] Time Analysis: time bins, hourly patterns, weekday patterns and heatmap.
- [ ] Details: trip-level table.
- [ ] Add and test slicers.
- [ ] Add page information panels.
- [ ] Test bookmarks, reset actions and page navigation.
- [ ] Test drill-through and back navigation.

## Phase 7 – Validate and Document

- [ ] Check totals and filter behaviour.
- [ ] Confirm every visual has a clear title and unit.
- [ ] Capture clean screenshots of all three pages.
- [ ] Record only verified business insights.
- [ ] Compare documentation with the final PBIX; remove any feature not implemented.
- [ ] Add the PBIX and source data only if licensing, file size and privacy permit.
- [ ] Add screenshots under a suitable repository folder and link them from README.

## Interview Revision Checklist

Be ready to explain:

- Why Trip Details is the fact table and Locations/Calendar are dimensions.
- The grain of the fact table and how relationships affect filter context.
- Why the drop-off relationship is inactive and how `USERELATIONSHIP` is used.
- Measures versus calculated columns.
- How average trip duration is calculated and validated.
- How the dynamic metric selector works.
- How bookmarks, drill-through and slicers improve report usability.
- Two or three business findings supported by actual report values.
- Limitations of the dataset and the definition of Booking Value.
