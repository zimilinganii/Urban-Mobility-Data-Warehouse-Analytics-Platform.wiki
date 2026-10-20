# Schema Evolution

## First observed historical difference

The January 2009 Yellow Taxi Parquet file has 18 fields and uses coordinate-based locations:

```text
Start_Lon, Start_Lat, End_Lon, End_Lat
```

It does not contain modern-style pickup and drop-off location IDs. It also has fully missing `Rate_Code` and `mta_tax` fields, while `store_and_forward` is almost entirely missing.

This confirms that historical files cannot be assumed to share one identical schema.

## Planned canonical approach

```text
Historical source schema
        ↓
Source-period mapping
        ↓
Canonical Silver schema
        ↓
Dimensional warehouse
```

The canonical schema may contain nullable fields that are unavailable in older periods. Source coverage and comparability must be documented for historical analysis.

## Next comparison

Profile a newer TLC period and compare:

- Column names and data types
- Location representation
- Rate code availability
- Tax fields
- Vendor and payment code values
- Timestamp formats

Do not force the 2009 data to look modern without recording what was unavailable and why.

The January 2009 profile is a baseline snapshot, not a general description of all TLC data. Each additional year or month should produce its own profile summary and source-to-target mapping notes before shared transformation rules are introduced.
