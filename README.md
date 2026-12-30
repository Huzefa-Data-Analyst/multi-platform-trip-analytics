# Multi-Platform Trip Analytics

**Oracle SQL · Data Engineering · Data Quality · Analytical Data Modeling**

A portfolio case study on designing a read-only analytical layer that standardizes trip data from multiple mobility platforms and enriches it with reference data, historical assignments, and data-quality diagnostics.

> This is a generalized, documentation-only case study. It uses illustrative identifiers and examples, not production data or deployable company SQL. Employer details, internal schemas, proprietary mapping rules, operational metrics and infrastructure details are intentionally excluded.

## The challenge

Trip feeds from different platforms may use different driver identifiers, timestamp formats and field names. Combining those feeds without validating identity and time-dependent assignments can introduce duplicate rows, incorrect vehicle attribution and misleading reporting metrics.

The goal is to develop a consistent reporting interface while keeping source ingestion separate from analytical transformations.

## Architecture

```mermaid
flowchart TD
    A[Platform A trip feed] --> D[Platform A reporting view]
    B[Platform B trip feed] --> E[Platform B reporting view]
    C[Platform C trip feed] --> F[Platform C reporting view]
    R[Identity and assignment reference data] --> D
    R --> E
    R --> F
    D --> G[Consolidated trip view]
    E --> G
    F --> G
    G --> H[Reporting and data quality monitoring]
```

Independent platform views isolate feed-specific differences. A consolidated view combines compatible outputs using `UNION ALL`. This preserves source records rather than silently deduplicating them.

## Methodology

| Stage | Analytical approach |
| --- | --- |
| Standardization | Align output columns and data types across trip feeds. |
| Identity resolution | Associate platform identifiers with internal analytical identifiers using validated reference mappings. |
| Historical enrichment | Evaluate time-dependent assignments against the relevant trip date. |
| Conflict handling | Apply documented selection criteria; retain ambiguous records for review when a unique match cannot be established. |
| Reference enrichment | Attach vehicle and category attributes from reference data. |
| Exception reporting | Expose a reason field instead of silently dropping incomplete records. |
| Consolidation | Combine the standardized views into a single reporting interface. |

## Illustrative data contract

| Field | Description |
| --- | --- |
| platform | Originating trip feed |
| external_driver_key | Platform-specific driver identifier |
| trip_date | Reporting calendar date |
| trip_start / trip_end | Trip interval |
| duration_hours | Reported trip duration |
| driver_key | Resolved analytical driver identifier |
| vehicle_key | Resolved analytical vehicle identifier |
| vehicle_category | Reference classification |
| mapping_reason | Explanation when enrichment is incomplete |

Illustrative records (fictional):

| platform | external_driver_key | driver_key | vehicle_key | mapping_reason |
| --- | --- | --- | --- | --- |
| A | EXAMPLE-01 | D-001 | V-001 | — |
| B | EXAMPLE-02 | D-002 | — | ASSIGNMENT_NOT_FOUND |
| C | EXAMPLE-03 | — | — | IDENTITY_NOT_FOUND |

## Data quality and reconciliation

Validation is part of the design, not an afterthought. Key checks include source-to-output row counts, mapping coverage, master-data completeness, platform totals and explicit exception classification. Unmapped records remain visible for investigation rather than disappearing from reporting.

Example validation SQL using a fictional reporting view:

```sql
SELECT platform,
       COUNT(*) AS total_trips,
       COUNT(driver_key) AS mapped_drivers,
       COUNT(vehicle_key) AS mapped_vehicles,
       COUNT(mapping_reason) AS exception_trips,
       ROUND(100 * COUNT(vehicle_key) /
             NULLIF(COUNT(*), 0), 2) AS vehicle_mapping_pct
FROM demo_trip_reporting
GROUP BY platform;
```

This is an illustrative query only; no database objects or sample dataset are supplied in this repository yet.

## Engineering decisions

- Prefer analytical views when a reporting transformation does not require modifying the source table.
- Preserve source row grain and check join cardinality before deploying enrichment logic.
- Use calendar-based or other bounded temporal joins where appropriate, and verify actual execution plans.
- Evaluate materialization only when repeated query costs justify the storage, refresh and operational overhead.
- Maintain documented mapping assumptions and reconcile after changes.

## Limitations and next steps

- Benchmark query execution with representative data volumes before BI deployment.
- Confirm source timestamp conventions before comparing trip intervals.
- Merge overlapping intervals before interpreting trip hours as actual productive utilization.
- Add a reproducible synthetic dataset and independently authored demonstration SQL if the repository is extended.

## Skills demonstrated

Oracle SQL, common table expressions, analytical functions, temporal joins, data standardization, relational modeling, data reconciliation, exception monitoring, and maintainable reporting architecture.

**Repository status:** Documentation-only portfolio case study. No production code, data extracts, credentials or internal system information are included.
