# Data Dictionary

## 1. Purpose

This document describes the data retrieved from the Elexon BMRS API for the `predict-power` electricity demand forecasting project.

The initial focus is the **Initial National Demand Outturn (INDO)** dataset.

The purpose of maintaining this dictionary is to:
- Document the meaning of each data field.
- Record units and timestamp conventions.
- Identify how fields will be used in the forecasting project.
- Document assumptions and data quality considerations.

## 2. Data source

| Property | Value |
|---|---|
| Provider | Elexon |
| API | BMRS API |
| Base URL | https://data.elexon.co.uk/bmrs/api/v1 |
| Dataset | INDO |
| Dataset description | Initial National Demand Outturn |
| Data frequency | Half-hourly |
| Demand unit | MW |
| Timestamp convention | UTC |

The dataset is currently being investigated as a potential source of historical training data and ongoing demand observations.

## 3. Data fields

The following fields have been observed in the INDO API response.

| Field | Description | Data type | Unit |
|---|---|---|---|
| `dataset` | Identifier of the dataset | String | — |
| `startTime` | Start of the half-hourly demand interval | Timestamp | UTC |
| `publishTime` | Time the record was published | Timestamp | UTC |
| `settlementDate` | Settlement date associated with the interval | Date | — |
| `settlementPeriod` | Sequential interval number within the settlement day | Integer | — |
| `demand` | Initial National Demand Outturn | Number | MW |

### 3.1 Field observations

An example record retrieved from the API:

```json
{
  "dataset": "INDO",
  "publishTime": "2016-11-02T23:00:00Z",
  "startTime": "2016-11-02T22:30:00Z",
  "settlementDate": "2016-11-02",
  "settlementPeriod": 46,
  "demand": 32104
}
```

Interpretation:

- The demand interval starts at 22:30 UTC.
- The interval covers 22:30–23:00 UTC.
- The record was published at 23:00 UTC.
- The settlement date is 2 November 2016.
- The settlement period is 46.
- The recorded demand is 32,104 MW.

The publication time in this example is 30 minutes after the interval start.

This relationship has been observed in the sample but should be verified across a wider range of records.

## 4. Timestamp conventions

The API timestamps observed so far end in `Z`, indicating UTC.

All timestamps should be stored internally in UTC.

This is important because British local time changes between:
- Greenwich Mean Time (GMT) in winter.
- British Summer Time (BST) in summer.

Using UTC internally avoids ambiguity when the clocks change.

Local time can be calculated when presenting data to users.

### Event time and publication time

Two different concepts must be distinguished:

**Event time (`startTime`)**

The time at which the demand interval begins.

**Publication time (`publishTime`)**

The time at which the corresponding demand observation becomes available through the dataset.

This distinction is important for forecasting. A model must not use observations that were published after the time at which its forecast is supposed to have been made.

## 5. Settlement periods

Settlement periods identify half-hourly intervals within a settlement day.

A normal 48-period day follows this pattern:

| Settlement period | Interval start (UTC) |
|---:|---|
| 1 | 00:00 |
| 2 | 00:30 |
| 3 | 01:00 |
| ... | ... |
| 48 | 23:30 |

The number of settlement periods can differ on daylight-saving transition days. This must be handled when validating and processing historical data.

## 6. Demand measurement

The `demand` field represents demand in megawatts (MW).

MW measures the average rate of electricity demand during the half-hourly interval.

It is different from megawatt-hours (MWh), which measures energy over a period.

For a half-hour interval:

Energy (MWh) = Average demand (MW) × 0.5

For example:

30,000 MW × 0.5 hours = 15,000 MWh.

The initial forecasting target is expected to be half-hourly demand in MW.

## 7. API retrieval observations

The following observations have been made during initial manual testing.

| Observation | Result |
|---|---|
| Two-day request | Successfully returned 96 records |
| Settlement periods | 1–48 on the tested normal days |
| Timestamp frequency | 30-minute intervals |
| Timestamp format | UTC timestamps ending in Z |
| Historical data | November 2016 successfully retrieved |
| January 2016 test | No data returned for the tested dates |
| Maximum dataset request range | 28 days inclusive |

The dataset endpoint tested is:

`/datasets/INDO`

Requests use publication-time filters:
- `publishDateTimeFrom`
- `publishDateTimeTo`

A request covering more than 28 days returns HTTP 400.

Historical coverage still needs further investigation.

## 8. Data quality considerations

The ingestion and processing pipeline must eventually account for:

- Missing settlement periods.
- Duplicate records.
- Corrected or republished observations.
- Daylight-saving transitions.
- Unexpected timestamp formats.
- Missing or invalid demand values.
- Differences between event time and publication time.

Original downloaded data should be retained separately from cleaned and transformed data.

## 9. Outstanding questions

The following items remain under investigation:

1. How far back does the INDO dataset provide historical records?
2. Are there gaps in the historical archive?
3. Can historical data be retrieved efficiently in consecutive 28-day batches?
4. How are corrected or republished observations represented?
5. What is the exact formal definition of the INDO demand measure?
6. Is INDO the most suitable demand measure for the forecasting objective?

## 10. Document status

**Status:** Initial draft

This document will be updated as the API is investigated and the ingestion pipeline is developed.

It is not yet a complete specification of the final forecasting dataset.