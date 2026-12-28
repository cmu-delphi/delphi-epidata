---
title: Glossary
parent: Introduction
nav_order: 3
---

# Glossary
{: .no_toc}

Core terms used throughout this documentation. A more comprehensive
[Epidata glossary](https://docs.google.com/document/d/17tJSp43lNZdZHCzza9_6ZT2gun0gJD_6zlgllmPTg-E/edit?usp=sharing)
is maintained as a Google Doc; parts of it are still evolving.

## Table of contents
{: .no_toc .text-delta}

1. TOC
{:toc}

## Data and API terms

Source
: A dataset from one provider, such as `nhsn` or `nssp`. Selected with the
  `source` parameter in V5 (`data_source` in the legacy COVIDcast endpoint).

Signal (indicator)
: One quantity reported by or derived from a source and tracked over time, such as
  `confirmed_admissions_covid_ew`. Selected with the `signal` parameter.

Geographic type and value
: The geographic resolution (`geo_type`, such as `state` or `county`) and a
  specific location at that resolution (`geo_value`, such as `pa`). Both are V5
  query parameters. The [metadata endpoints](v5_meta.md) list what is available for each source.

Reference time
: The date or period that a value describes (`reference_time` in V5;
  `time_value` or `epiweek` in the legacy API). In V5, weekly data is labeled by
  a single date, usually the Saturday that marks the end of the epiweek; each
  source's page provides details.

Report time
: When a value was published or received (`report_time` in V5; `issue` in the
  legacy API).

Lag
: The time between a value's reference time and its report time. V5 does not
  return it; compute it as the number of days from `reference_time` to the date
  of `report_time` (which V5 returns as a timestamp).

Revision (backfill)
: A change to a value for a past reference time, published in a later report.
  Many sources revise recent values as more data arrives.

Snapshot
: The data as it was known at a given report time (V5 `/snapshot/`, or `as_of`
  in the legacy COVIDcast endpoint).

Archive
: The full revision history of a signal (V5 `/archive/`, or `issues` in the
  legacy COVIDcast endpoint).

Epiweek
: A week as defined by the U.S. CDC (MMWR week), running Sunday through
  Saturday. The legacy API writes epiweeks as `YYYYWW`; see
  [Date Formats](date_formats.md).

Extra keys
: Additional dimensions that some sources break their data down by, such as
  `age_group`. Filtered with the `extra_keys` parameter in V5.

Fill method
: How missing values in smaller areas are handled when V5 aggregates them to a
  larger geography (`fill_method`). See
  [Imputation](v5_api_queries.md#imputation-fill-methods).

## Epidemiological terms

Incidence
: The number of people who newly acquire a condition during a period, such as
  new hospital admissions in a week.

Prevalence
: The number of people who have a condition at a point in time, such as
  occupied hospital beds on a day.

Case
: An infection that has come to the attention of public health authorities. A
  *confirmed* case is verified by a laboratory test; a *probable* or *suspected*
  case is based on clinical criteria. Definitions vary by jurisdiction.

Case ascertainment rate
: The fraction of all infections that are documented as cases. It can vary
  widely across time and place, for example with testing availability.

Population rate
: A count scaled to a standard population size, such as admissions per 100,000
  people.

Hospital admissions
: An incidence measure: the number of people admitted to hospital with a
  condition during a period. "Hospitalizations" is ambiguous (it can mean
  admissions or occupied beds), though it usually means admissions; check each
  source's page for its definition.
