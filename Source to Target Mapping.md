# Source to Target Mapping

## Purpose

This page records how observed source fields are expected to move from the 2009 TLC trip file through Silver and into the SQL Server warehouse. The mapping is a working design and must be revalidated against newer source periods.

## Initial profiling snapshot: January 2009

The statistics below describe only the January 2009 Yellow Taxi file that was profiled. They are not assumed to represent every month, taxi product, or historical year. Row counts, missingness, code values, and data-quality patterns must be recalculated for each source partition during ingestion.

## January 2009 source profile summary

| Observation | Result |
|---|---:|
| Rows | 14,092,413 |
| Columns | 18 |
| Duplicate full rows | 31 |
| Fully missing fields | `Rate_Code`, `mta_tax` |
| Mostly missing field | `store_and_forward`: 14,091,189 missing (99.99%) |
| Invalid pickup timestamps | 0 |
| Invalid drop-off timestamps | 0 |
| Negative durations | 175,082 |
| Zero-minute trips | 84,667 |
| Zero distances | 115,926 |
| Negative distances | 0 |
| Invalid pickup coordinates | 4 longitude, 3 latitude |
| Invalid drop-off coordinates | 4 longitude, 3 latitude |

## Provisional field mapping

This mapping is based on the January 2009 schema. It is a starting point for the canonical Silver design, not a final mapping for all years. A source-period mapping should be maintained when a later file has different fields or meanings.

| Source field | Silver canonical field | Gold/warehouse target | Initial handling |
|---|---|---|---|
| `vendor_name` | `VendorName` | `DimVendor.VendorName` and `FactTrip.VendorKey` | Preserve source value; map distinct values |
| `Trip_Pickup_DateTime` | `PickupDateTime` | `FactTrip.PickupDateKey`, `PickupTimeKey` | Parse to datetime |
| `Trip_Dropoff_DateTime` | `DropoffDateTime` | `FactTrip.DropoffDateKey`, `DropoffTimeKey` | Parse to datetime |
| `Passenger_Count` | `PassengerCount` | `FactTrip.PassengerCount` | Profile zero and extreme counts |
| `Trip_Distance` | `TripDistance` | `FactTrip.TripDistance` | Preserve zero values; investigate meaning |
| `Start_Lon` | `PickupLongitude` | `FactTrip.PickupLongitude` | Validate geographic range |
| `Start_Lat` | `PickupLatitude` | `FactTrip.PickupLatitude` | Validate geographic range |
| `End_Lon` | `DropoffLongitude` | `FactTrip.DropoffLongitude` | Validate geographic range |
| `End_Lat` | `DropoffLatitude` | `FactTrip.DropoffLatitude` | Validate geographic range |
| `Payment_Type` | `PaymentType` | `DimPaymentType` and `FactTrip.PaymentTypeKey` | Standardise casing after confirming meanings |
| `Fare_Amt` | `FareAmount` | `FactTrip.FareAmount` | Decimal monetary field |
| `surcharge` | `SurchargeAmount` | `FactTrip.SurchargeAmount` | Decimal monetary field |
| `mta_tax` | `MtaTaxAmount` | `FactTrip.MtaTaxAmount` | Nullable; unavailable in this period |
| `Tip_Amt` | `TipAmount` | `FactTrip.TipAmount` | Decimal monetary field |
| `Tolls_Amt` | `TollsAmount` | `FactTrip.TollsAmount` | Decimal monetary field |
| `Total_Amt` | `TotalAmount` | `FactTrip.TotalAmount` | Decimal monetary field |
| `Rate_Code` | `RateCode` | `DimRateCode` and `FactTrip.RateCodeKey` | Nullable; unavailable in this period |
| `store_and_forward` | `StoreAndForwardFlag` | Nullable fact attribute initially | Keep nulls; investigate source definition |

## Lookup and reference mappings

Lookup documentation and source mappings are required for every source that contains codes or identifiers, but they should be created when each source is profiled.

### Payment type

The 2009 file contains inconsistent casing and labels:

```text
CASH, Cash, Credit, CREDIT, No Charge, Dispute
```

Create a mapping table that preserves the original value and adds a canonical description. For example, `CASH` and `Cash` may map to `Cash`, but the official data dictionary must confirm the meaning before the mapping is accepted.

### Vendor

Observed values are `VTS`, `CMT`, and `DDS`. These should become distinct members of `DimVendor`, while preserving the original source value.

### Taxi zones

The 2009 trip file contains coordinates rather than pickup/drop-off location IDs. The taxi-zone CSV therefore cannot be joined directly by a simple key. A later spatial join using the taxi-zone polygon/shapefile may derive zone keys. Until then, preserve coordinates in the fact or Silver data.

### Rate codes and MTA tax

No lookup mapping can be created for `Rate_Code` or `mta_tax` for this 2009 file because every value is missing. Profile a newer period before deciding whether these become populated canonical fields.

## Mapping rules

- Bronze retains the original field names and values.
- Silver standardises names and types but retains source fields needed for traceability.
- Gold uses descriptive dimensions and surrogate keys where a reliable mapping exists.
- Unknown or unavailable dimension members must be explicit, not silently fabricated.
- Each mapping should record its source, effective period, and evidence.

## Required comparison before finalising the model

Profile at least one newer TLC period and compare it with January 2009. Record differences in a separate source-period section rather than overwriting this snapshot. Final validation rules and the canonical schema should be approved only after the comparison.
