# Data Modelling

Data modelling is the first focused learning area. Learn each concept, apply it to the taxi domain, validate it against real data, and record the decision.

## Conceptual and logical model

Business concepts include Trip, pickup/dropoff location, pickup/dropoff time, Vendor, Payment Type, Rate Code, Taxi Zone, and optional Weather Observation.

## Physical model hypothesis

`FactTrip`, `DimDate`, `DimTime`, `DimZone`, `DimVendor`, `DimPaymentType`, and `DimRateCode`, with audit tables for pipeline runs, load control, and rejected records.

## Initial grain hypothesis

One `FactTrip` row represents one completed taxi trip. Pickup and dropoff dates, times, and zones are role-playing references to shared dimensions.

## Topics to validate

- Grain and additive measures
- Natural versus surrogate keys
- Star versus snowflake schema
- Role-playing and conformed dimensions
- Slowly changing dimensions
- Cardinality and referential integrity
