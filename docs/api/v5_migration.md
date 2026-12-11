---
title: Migration to V5 Guide
parent: Delphi V5 API
nav_order: 4
---

# Migration to V5 Guide

The legacy Epidata APIs, including the [COVIDcast V4 endpoint](covidcast.md) and [V3 other endpoints](README.md), are transitioning to the [V5 API](v5.md). V3 covers source-specific endpoints with custom schemas, V4 is the unified `covidcast` endpoint, and V5 is the current `/epidata/v5/` API with a streamlined schema (see [API Versions (V3, V4, and V5)](../index.md#api-versions-v3-v4-and-v5)).

This transition is occurring source by source. All V3 and V4 sources will continue to operate until the migration is complete (tentatively scheduled for October 2026), and endpoints that are no longer updated will remain accessible on V3 and V4. For new integrations, start directly on V5 and fall back to legacy endpoints only for sources that are not yet supported. To see which legacy V3 and V4 sources have moved to V5 and their V5 names, check the live-updated [V5 Sources](v5_signals.md#v5-sources) table.

## Endpoint mapping

In V3, each dataset has its own endpoint path, such as `/epidata/fluview/` or `/epidata/flusurv/`. In V4, datasets share a single `/epidata/covidcast/` endpoint and are selected with the `data_source` parameter. In V5, endpoints are organized by operation type instead, and you pass the `source` parameter to select the Epidata API dataset.

The table below maps common tasks across V3, V4, and V5:

| Task | V3 (Source-Specific Endpoints) | V4 (`covidcast`) | V5 (`/epidata/v5/`) |
| :--- | :--- | :--- | :--- |
| Fetch latest data | Per-source endpoint, such as `/epidata/fluview/` or `/epidata/flusurv/` | `/epidata/covidcast/` (omit `as_of`) | [`/epidata/v5/snapshot/`](v5_api_queries.md#snapshot-parameters) (omit `snapshot_date`) |
| Fetch snapshot as of a past date | Not supported (use `issues` where available) | `/epidata/covidcast/` with `as_of` | [`/epidata/v5/snapshot/`](v5_api_queries.md#snapshot-parameters) with `snapshot_date` |
| Fetch revision history | Per-source endpoint with `issues` (supported by some, such as `fluview` and `flusurv`) | `/epidata/covidcast/` with `issues` | [`/epidata/v5/archive/`](v5_api_queries.md#archive-parameters) (with optional `report_time_query`) |
| Discover sources, signals, geo types, and date ranges | [`meta`](01meta.md), [`fluview_meta`](fluview_meta.md), or [`meta_norostat`](norostat_meta.md) (varies by endpoint) | [`/epidata/covidcast_meta/`](covidcast_meta.md) | [`/epidata/v5/metadata/`](v5_api_queries.md#metadata) |
| Access source-specific auxiliary tables | Not supported | Not supported | [`/epidata/v5/aux_data/`](v5_api_queries.md#auxiliary-data-parameters) |

## Parameter changes

Most `covidcast` query parameters carry over to V5 with the same name, but some have been renamed, dropped, or added. Historical endpoints do not share parameter names with `covidcast`. Parameters for `fluview` are shown below as an example, but consult each endpoint's documentation for details:

| V4 Parameter (`covidcast`) | V3 (Other Endpoints, e.g. `fluview`) | V5 Equivalent | Notes |
| :--- | :--- | :--- | :--- |
| `data_source` | not exposed (identified by the endpoint URL, e.g. `/fluview/`) | `source` | Identifies the Epidata API source dataset in V5 (replaces V4 `data_source` and V3 endpoint names). |
| `signal` | none | `signal` | Identifies the specific signal name within the source. |
| `geo_type` | not exposed (`fluview` supports only `regions`) | `geo_type` | Specifies geographic resolution (e.g., `state`, `county`). |
| `geo_value` | `regions` for `fluview` | `geo_value` | Optional in V5. Accepts a single code or comma-separated list (e.g., `pa` or `pa,ny`). Omitting it returns all locations. |
| `time_type` | not exposed (`fluview` is always `epiweeks`) | none | Removed in V5. Temporal granularity (daily vs weekly) is defined by the signal itself rather than a query parameter. |
| `time_values` | `epiweeks` for `fluview` | `reference_times` | Optional in V5. Accepts comparison operators or date ranges (e.g., `2024-01-01:2024-03-31`). Omitting it returns all dates. |
| `as_of` | none (`fluview` has no `as_of`) | `snapshot_date` | In V5, used only in `/snapshot/` to fetch data known as of a past date. Omit to return the latest data. |
| `issues` | `issues` (where supported) | `report_time_query` | In V5, used in `/archive/`, `/aux_data/`, and `/metadata/counts/`. Accepts comparisons (e.g., `<2025-10-16`) or ranges. |
| `lag` | `lag` (where supported) | none | Removed in V5. Compute client-side as `report_time - reference_time`. |
| none | none | `fill_method` | New in V5. Selects the imputation method when aggregating sub-geographies (`source`, `ave`, or `zero`). See [Imputation](v5_api_queries.md#imputation-fill-methods). |
| none | none | `extra_keys` | New in V5. Filters on source-specific dimensions (such as `age_group:18-49`). |

## Response field changes

Response fields follow a similar pattern. In the table below, `fluview` serves as an example of an endpoint with custom fields. Field names vary by legacy endpoint (for example, `wiki` returns `article`, `count`, and `hour`):

| V4 Field (`covidcast`) | V3 (Other Endpoints, e.g. `fluview`) | V5 Field | Notes |
| :--- | :--- | :--- | :--- |
| `source` | not returned (identified by endpoint name) | dropped | Omitted in V5 responses because the source is already specified in the request. |
| `signal` | none (implicit from endpoint) | `signal` | Identifies the signal name in V5. |
| `value` | Endpoint-specific columns (e.g. `num_ili`, `wili`, `ili`) | `value` | Standardized metric value column across all V5 sources. |
| not returned (implicit from query) | not returned (implicit from endpoint) | `geo_type` | Explicitly included in V5 responses to identify geographic resolution. |
| `geo_value` | `region` for `fluview` | `geo_value` | Standardized location identifier across all V5 responses. |
| `time_value` | `epiweek` for `fluview` | `reference_time` | Standardized date in `YYYY-MM-DD` format representing the observation period. |
| `issue` | `issue` (where returned) | `report_time` | Standardized ISO 8601 UTC timestamp (`YYYY-MM-DDTHH:MM:SSZ`) representing when the data point was published (returned in `/archive/`). |
| `lag` | `lag` (where returned) | dropped | Omitted in V5 responses. Calculate client-side as `report_time - reference_time`. |
| `direction` | none | dropped | Deprecated in V4 and removed in V5. |
| `stderr`, `sample_size` | none | `ci_lower`, `ci_upper` | Expresses uncertainty as explicit confidence interval bounds on `value` when provided by the data source. |
| `missing_value`, `missing_stderr`, `missing_sample_size` | none | dropped | Replaced in V5 by `fill_method` variants and standard null values in `value`. |
| none | none | `fill_method` | Indicates which null-handling imputation method was applied (`source`, `ave`, or `zero`). |

Some sources also include extra columns, such as `age_group` for pophive and `nwss_source`, `sample_index`, and `pcr_target` for nwss.

## A query, before and after

Here is the same request fetching NHSN COVID admissions as known on 2024-12-07 for every state in both APIs:

V4:

```url
https://api.delphi.cmu.edu/epidata/covidcast/?data_source=nhsn&signal=confirmed_admissions_covid_ew&time_type=week&geo_type=state&geo_value=*&as_of=20241207
```

V5:

```url
https://delphi.cmu.edu/epidata/v5/snapshot/?source=nhsn&signal=confirmed_admissions_covid_ew&geo_type=state&snapshot_date=2024-12-07
```

The V5 query omits `geo_value` because omitting it returns all locations for the requested `geo_type`. You can pass `geo_value` (e.g. `geo_value=pa`) to filter to specific locations directly or filter client-side after downloading.

## Revision history queries

Where you previously passed `issues` to `covidcast`, use [`/epidata/v5/archive/`](v5_api_queries.md#archive-parameters) with `report_time_query` instead:

```url
https://delphi.cmu.edu/epidata/v5/archive/?source=nssp&signal=pct_ed_visits_influenza&geo_type=state&report_time_query=<2025-10-16
```

## Updating your client

Both [`epidatr`](https://cmu-delphi.github.io/epidatr/) (R) and [`epidatpy`](https://cmu-delphi.github.io/epidatpy/) (Python) natively support V5 queries.

- **R users**. Update to the latest `epidatr` release and consult the [`epidatr` migration guide](https://cmu-delphi.github.io/epidatr/articles/migration-guide.html) for function mappings.
- **Python users**. Migrate to `epidatpy` using the [`epidatpy` migration guide](https://cmu-delphi.github.io/epidatpy/migration-guide.html). The legacy Python client (see [Client Libraries](client_libraries.md)) only supports V4 and will not receive V5 updates.

## Checking whether a source has moved

Query [`/epidata/v5/metadata/?source=<name>`](v5_meta.md) to check whether a source is available in V5. It returns available signals, geo types, and date ranges for `reference_time` and `report_time`. The `report_times` and `reference_times` sub-endpoints list full date histories when needed. New sources are announced on the [Delphi mailing list](https://lists.andrew.cmu.edu/mailman/listinfo/delphi-covidcast-api) as they are migrated.

