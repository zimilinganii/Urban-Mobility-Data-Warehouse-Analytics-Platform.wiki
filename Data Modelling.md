# Data Modelling

Data modelling is the first focused learning area. Learn each concept, apply it to the taxi domain, validate it against real data, and record the decision.

## Conceptual and logical model

Business concepts include Trip, pickup/dropoff location, pickup/dropoff time, Vendor, Payment Type, Rate Code, Taxi Zone, and optional Weather Observation.

## Conceptual model diagram

The conceptual model shows the important business concepts without implementation details such as columns, data types, or SQL schemas.

```mermaid
flowchart LR
    Trip[Taxi Trip]
    Pickup[Pickup Location]
    Dropoff[Drop-off Location]
    Time[Trip Time]
    Vendor[Taxi Vendor]
    Payment[Payment Type]
    Rate[Rate Code]
    Weather[Weather Observation]

    Trip --> Pickup
    Trip --> Dropoff
    Trip --> Time
    Trip --> Vendor
    Trip --> Payment
    Trip --> Rate
    Weather -. optional context .-> Trip
```

The purpose of this model is to answer: what business concepts exist, and how are they related?

## Logical model diagram

The logical model adds attributes, relationships, and the proposed grain while remaining independent of SQL Server implementation details.

```mermaid
erDiagram
    TRIP {
        business_identifier trip_id
        datetime pickup_datetime
        datetime dropoff_datetime
        integer passenger_count
        decimal trip_distance
        decimal fare_amount
        decimal tip_amount
        decimal total_amount
    }
    LOCATION {
        business_identifier location_id
        string borough
        string zone
        string service_zone
    }
    DATE {
        date full_date
        integer month_number
        integer quarter_number
        integer year_number
        boolean weekend_flag
    }
    VENDOR {
        business_identifier vendor_id
        string vendor_name
    }
    PAYMENT_TYPE {
        business_identifier payment_type_id
        string description
    }
    RATE_CODE {
        business_identifier rate_code_id
        string description
    }
    TRIP }o--|| LOCATION : pickup_location
    TRIP }o--|| LOCATION : dropoff_location
    TRIP }o--|| DATE : pickup_date
    TRIP }o--|| DATE : dropoff_date
    TRIP }o--|| VENDOR : vendor
    TRIP }o--|| PAYMENT_TYPE : payment_type
    TRIP }o--|| RATE_CODE : rate_code
```

## Physical model diagram

The physical model shows the proposed SQL Server star schema, including surrogate keys, foreign keys, and table names. It remains a hypothesis until source profiling confirms the available fields and final grain.

```mermaid
erDiagram
    FactTrip {
        bigint TripKey PK
        int PickupDateKey FK
        int DropoffDateKey FK
        int PickupTimeKey FK
        int DropoffTimeKey FK
        int PickupZoneKey FK
        int DropoffZoneKey FK
        int VendorKey FK
        int PaymentTypeKey FK
        int RateCodeKey FK
        decimal TripDistance
        decimal TripDurationMinutes
        decimal FareAmount
        decimal TipAmount
        decimal TollsAmount
        decimal TotalAmount
        uniqueidentifier PipelineRunID
    }
    DimDate {
        int DateKey PK
        date FullDate
        int MonthNumber
        int QuarterNumber
        int YearNumber
        boolean WeekendFlag
    }
    DimTime {
        int TimeKey PK
        int HourNumber
        int MinuteNumber
        string DayPart
    }
    DimZone {
        int ZoneKey PK
        int SourceLocationID
        string Borough
        string ZoneName
        string ServiceZone
    }
    DimVendor {
        int VendorKey PK
        string SourceVendorID
        string VendorName
    }
    DimPaymentType {
        int PaymentTypeKey PK
        string SourcePaymentTypeID
        string PaymentDescription
    }
    DimRateCode {
        int RateCodeKey PK
        string SourceRateCodeID
        string RateCodeDescription
    }
    FactTrip }o--|| DimDate : PickupDateKey
    FactTrip }o--|| DimDate : DropoffDateKey
    FactTrip }o--|| DimTime : PickupTimeKey
    FactTrip }o--|| DimTime : DropoffTimeKey
    FactTrip }o--|| DimZone : PickupZoneKey
    FactTrip }o--|| DimZone : DropoffZoneKey
    FactTrip }o--|| DimVendor : VendorKey
    FactTrip }o--|| DimPaymentType : PaymentTypeKey
    FactTrip }o--|| DimRateCode : RateCodeKey
```

## How the diagrams relate

```text
Conceptual model
    Business concepts
          ↓
Logical model
    Attributes, relationships, and grain
          ↓
Physical model
    SQL Server tables, keys, data types, and constraints
```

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
