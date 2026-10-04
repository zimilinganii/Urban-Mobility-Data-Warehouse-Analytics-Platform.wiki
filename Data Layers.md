# Data Layers and Medallion Architecture

## Architecture decision

This project will use the **Medallion Architecture** as its main data-layer pattern. The layers are Bronze, Silver, and Gold. Each layer has a different responsibility and quality expectation.

```text
Source systems
     ↓
Bronze: raw and source-aligned
     ↓
Silver: cleaned, validated, and canonical
     ↓
Gold: business-ready warehouse and analytics
```

## Bronze

Source-aligned data with minimal modification. Preserve source fidelity and capture source file, ingestion timestamp, pipeline run ID, year, and month.

## Silver

Validated, standardised, deduplicated, and schema-harmonised records using a canonical schema. Quarantine rejected records with reasons and pipeline metadata.

## Gold and warehouse

Business-ready SQL Server dimensional tables plus curated analytics views or marts consumed by Power BI.

The Gold layer is where dimensional modelling is applied. The proposed `FactTrip` and dimension tables belong to the Gold/warehouse layer, not the Bronze or Silver layers.

## Relationship to dimensional modelling

Medallion Architecture describes how data moves through quality layers. Dimensional modelling describes how the curated Gold data is organised for analysis. They are related but not the same decision:

```text
Medallion Architecture: Bronze → Silver → Gold
Dimensional modelling:  Gold → FactTrip + dimensions
```

The first dimensional model is therefore created from validated Silver data and implemented in the Gold SQL Server warehouse.

## Layer rules

- Bronze preserves the source and should not silently correct records.
- Silver applies documented validation, standardisation, deduplication, and schema harmonisation.
- Gold contains trusted analytical structures and should be designed around business questions and fact-table grain.
- Data should not skip directly from a live source into the Gold warehouse without traceability through the earlier layers.
