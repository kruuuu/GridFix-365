# GridFix 365 – Data Source and Validation Plan

**Document status:** All three selected public datasets downloaded and initially validated; known data-quality limitations documented for FMI and Fingrid.  
**Project:** GridFix 365 – Energy & Smart-Building Maintenance Hub  
**Data approach:** Public-data-informed synthetic operational dataset  
**Geographical context:** Finland  
**Last updated:** 30 December 2026

## 1. Purpose

This document defines the data sources, data-generation approach and validation rules for GridFix 365.

The objective is to ensure that the project uses credible Finnish reference information while clearly distinguishing actual public observations from simulated operational records.

GridFix 365 will not claim that its fictional buildings, equipment, maintenance activities or building-level energy readings represent actual properties or organisations.

## 2. Selected public data sources

### 2.1 Finnish Meteorological Institute – Historical observations

- Provider: Finnish Meteorological Institute (FMI).
- Source: https://en.ilmatieteenlaitos.fi/download-observations
- Data: Historical outdoor temperature observations.
- Selected observation station: Tampere Härmälä.
- Downloaded period: 1 January–31 December 2025.
- Measurement: Average temperature.
- Time interval: Hourly.
- Time zone: UTC.
- Unit: Degrees Celsius (°C).
- Format: CSV.
- Download date: 30 December 2026.
- Licence: Creative Commons Attribution 4.0 International, as identified in the original source plan; verify applicable attribution and reuse terms before redistribution.

**Intended use:**

- Provide actual historical weather context.
- Support weather-informed simulated heating-demand scenarios.
- Demonstrate time-series analysis in Power BI.

**Initial download and validation results**

The hourly observation CSV was downloaded for Tampere Härmälä and copied into the GridFix repository.

| Validation item | Result |
|---|---:|
| Expected hourly observations | 8,760 |
| Actual data records | 8,757 |
| Missing hourly observations | 3 |
| Duplicate timestamps | 0 |
| Empty temperature values | 0 |
| Successfully parsed numeric temperatures | 8,757 |
| Minimum observed temperature | −16.9 °C |
| Maximum observed temperature | 30.2 °C |
| Mean of available observations | Approximately 7.03 °C |
| Values outside the screening range of −60 °C to +50 °C | 0 |

**Missing observations identified**

The following timestamps are absent from the downloaded CSV:

| Date (UTC) | Missing time |
|---|---|
| 13 May 2025 | 08:00 |
| 13 May 2025 | 09:00 |
| 13 May 2025 | 10:00 |

The CSV contains the expected first timestamp (1 January 2025, 00:00 UTC) and last timestamp (31 December 2025, 23:00 UTC).

The three missing hours have not been filled or interpolated. The original source file remains unchanged.

**File integrity**

The original download and repository copy were compared using SHA256.

- Verification result: Identical.
- SHA256:

`BE38100A6469C7241D7EE0999FAE39770F7167BBCD8793108D16B99E0D4FED14`

**Repository location**

`Data/Reference-Data/FMI-Weather/`

The original CSV is preserved in this folder.

**Initial validation assessment**

The dataset passed the initial checks for CSV readability, expected columns, timestamp uniqueness, empty values, numeric temperature parsing and the project's broad temperature screening range.

The three missing hourly observations are documented as known limitations.

These checks do not independently certify every observation against FMI's source systems. The reason for the missing observations has not been established.

**Limitations**

- Weather observations are not building-level energy readings.
- The station location may not represent the exact weather conditions at every fictional GridFix site.
- Three hourly observations are missing.
- The average temperature is calculated from available observations only.
- Simulated energy values must not be presented as measured consumption.
- Any weather-informed synthetic energy formula must be documented separately.

### 2.2 Statistics Finland – Building stock

- **Provider:** Statistics Finland.
- **Dataset:** Table 15er – Buildings by intended use, year of construction and heat source, 2025.
- **Source:** https://statfin.stat.fi/PxWeb/pxweb/en/StatFin/StatFin__raku/15er.px/
- **Dataset ID:** 15er.
- **Download date:** 30 December 2026.
- **Reference year:** 2025.
- **Selected geographical area:** Tampere municipality.
- **Selected building classification:** Total (all building types).
- **Selected construction year:** Total (all construction periods).
- **Selected heating source:** Total (all heating sources).
- **Selected information:** Buildings and Building floor area.
- **Format:** CSV (comma-delimited with heading).
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0). Statistics Finland must be acknowledged as the source when redistributing the data.

**Downloaded dataset results**

The selected Statistics Finland table returned the following aggregate figures:

| Measure | Value | Unit |
|---|---:|---|
| Number of buildings | 30,487 | Buildings |
| Building floor area | 20,531,370 | m² |

The downloaded extract contains one data record for Tampere in 2025. This is expected because the query selected the total category for building classification, construction year and heating source.

**File information**

- Original downloaded filename: `15er_20261230-160831.csv`
- Repository filename: `Tampere_Building_Stock_2025.csv`
- Repository location: `Data/Reference-Data/Statistics-Finland-Building-Stock/`
- Original download and repository copy were compared using SHA256.
- **SHA256:** `6CEA70040DE3DA4EA53350C6E10EE4F84DFEA7FFA92F286ECAFDCA27A9FCB7D3`
- **File integrity result:** Original and copied files have identical SHA256 hashes.

**Initial download and validation results**

| Validation item | Result |
|---|---|
| Source and table identifier | Verified – Statistics Finland, Table 15er |
| Geographic selection | Tampere |
| Reference year | 2025 |
| CSV readability | Passed |
| CSV headers | Identified and verified |
| Actual data records | 1 |
| Region value | Tampere |
| Building classification | Total |
| Construction year | Total |
| Heating source | Total |
| Buildings value | 30,487 |
| Building floor area | 20,531,370 m² |
| Numeric conversion | Both numerical values successfully converted |
| Original and copied file integrity | Passed – matching SHA256 hashes |

The downloaded CSV contains a dataset-title line followed by a blank line, then the actual column headings and data record. During validation, the first two lines were skipped to correctly import the CSV data using PowerShell.

CSV imports initially represent values as strings. Both numerical fields were successfully converted to numeric values for validation.

**Statistics Finland table revision notes**

The source table displayed the following revision information when downloaded:

- 22 September 2026: The heating-source category of approximately 16,000 buildings was corrected from solar energy to other or unknown.
- 14 August 2026: Excessively large floor areas recorded for residential buildings were corrected.
- 12 June 2026: The table was corrected because technical issues had caused some table sum data to be duplicated.

These source revision notes are retained as part of the dataset's documentation.

**Intended use in GridFix 365**

- Provide real-world Finnish building-stock context.
- Support documentation of the scale and characteristics of the Finnish building sector.
- Provide an aggregate reference figure for a Power BI contextual dashboard.
- Help establish a realistic background for fictional GridFix sites and facilities.

**Limitations**

- The downloaded extract contains aggregate municipality-level statistics, not individual building records.
- It does not identify individual properties, addresses, equipment or building owners.
- The total building floor area must not be interpreted as the floor area of any individual GridFix site.
- It does not provide individual building energy consumption or meter readings.
- It must not be used to claim that our synthetic buildings represent actual Tampere properties.
- The selected extract contains only the overall totals, not detailed breakdowns by building type, construction period or heating source.
- Statistics Finland's figures are subject to the revisions and definitions published by the provider.

**Initial validation assessment**

The dataset passed the initial checks for file integrity, CSV readability, column identification, geographic selection, reference year, record count and numerical value conversion.

The downloaded data is suitable as an aggregate reference dataset for GridFix 365 documentation and contextual analysis. It is not suitable for creating individual Dataverse building records or actual building-level energy readings.

### 2.3 Fingrid – Electricity consumption in Finland

- **Provider:** Fingrid.
- **Dataset ID:** 124.
- **Dataset:** Electricity consumption in Finland.
- **Source:** https://data.fingrid.fi/en/datasets/124
- **Data:** National electricity consumption observations.
- **Selected period:** 1 January–31 December 2025.
- **Resolution:** 15-minute observations.
- **Unit:** MWh/h.
- **Time zone:** UTC in the downloaded timestamps.
- **Download format:** CSV, with each time period on its own row.
- **Download date:** 30 December 2026.
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0), as displayed on the Fingrid dataset page.

**Intended use:**

- Provide national electricity-demand context.
- Demonstrate time-series visualisations.
- Compare broad seasonal patterns.
- Provide national reference information alongside synthetic building-level energy scenarios.

**File information**

- Original downloaded filename: `124_2025-01-01T0000_2025-12-31T2359.csv`
- Repository filename: `Finland_Electricity_Consumption_2025.csv`
- Repository location: `Data/Reference-Data/Fingrid-Electricity/`
- File format: Semicolon-delimited CSV with UTF-8 encoding.
- Repository copy and original download were compared using SHA256.
- **SHA256:** `EB9A2D945BF33A1E4121FA237C53A6E0B423A00C1DDA93251D5ADB09D878568B`
- **File integrity result:** Original and repository copies have identical SHA256 hashes.

**Initial download and validation results**

The selected date range represents 365 days in 2025, with 96 expected quarter-hour intervals per day.

| Validation item | Result |
|---|---:|
| Expected quarter-hour intervals | 35,040 |
| Actual downloaded records | 35,009 |
| Missing expected timestamps | 32 |
| Actual timestamps aligned to expected quarter-hour grid | 35,008 |
| Misaligned timestamps | 1 |
| Records with 15-minute duration | 35,008 |
| Records with 30-minute duration | 1 |
| Continuity issues between consecutive records | 28 |
| Duplicate start timestamps | 0 |
| Empty consumption values | 0 |
| Invalid numeric consumption values | 0 |
| Records outside the selected period boundaries | 0 |

The expected timestamp-grid coverage is approximately 99.91% (35,008 of 35,040 expected timestamps). This is a timestamp coverage measure and does not mean that all downloaded intervals are valid or complete.

**Identified data-quality issues**

1. **Missing expected timestamps:** 32 expected quarter-hour start timestamps are absent from the downloaded data.
2. **Timestamp misalignment:** One record starts at `2025-03-30T10:45:02.000Z` instead of the expected `2025-03-30T10:45:00.000Z`. Its end time is also shifted by two seconds, resulting in a two-second gap and overlap with neighbouring records.
3. **Incorrect interval duration:** One record, from `2025-05-08T11:30:00.000Z` to `2025-05-08T12:00:00.000Z`, has a duration of 30 minutes rather than 15 minutes. Its consumption value cannot be reliably divided into two separate quarter-hour measurements using the downloaded information.
4. **Continuity issues:** The comparison of each record's end timestamp with the following record's start timestamp identified 28 non-contiguous transitions. These include gaps and the two-second timestamp misalignment. They are not 28 additional missing records.

The original downloaded data has not been corrected, interpolated, split or otherwise modified.

**Repeat-download comparison**

The same Fingrid dataset and date range were downloaded a second time to check whether the identified issues were reproducible.

| Comparison item | Result |
|---|---|
| First download record count | 35,009 |
| Second download record count | 35,009 |
| First download file size | 2,165,142 bytes |
| Second download file size | 2,165,142 bytes |
| SHA256 comparison | Identical |
| Record comparison using PowerShell Compare-Object | 0 differences |

The second download was byte-for-byte identical to the first download. The identified data-quality issues were therefore reproducible in the repeated export.

Only one copy of the CSV is retained in the GridFix repository. The duplicate second download is not required.

**Initial validation assessment**

The dataset passed the initial checks for CSV readability, expected columns, numeric consumption values, duplicate start timestamps and selected-period boundaries.

However, the missing timestamps, one two-second timestamp misalignment, one 30-minute interval and continuity issues are documented limitations.

The dataset is retained as a national electricity-consumption reference source because its intended use is contextual analysis rather than individual-building measurement.

Any future analysis requiring complete quarter-hour intervals must explicitly handle or exclude incomplete and invalid intervals. Missing values must not be silently interpolated, and the 30-minute observation must not be treated as two independent 15-minute measurements.

**Limitations**

- The dataset represents national Finnish electricity consumption, not individual buildings or local building meters.
- It must not be used as a direct replacement for building-level meter readings.
- The export contains missing expected timestamps and documented interval anomalies.
- A repeat download returned exactly the same data and did not resolve these issues.
- Any aggregation, filtering or transformation must be documented separately.
- The original CSV remains unchanged in the repository.

## 3. Synthetic operational data

The following records will be created specifically for GridFix 365.

| Dataset | Description |
|---|---|
| Sites | Fictional Finnish facilities and buildings. |
| Assets | Fictional heating, ventilation, water and other equipment. |
| Work orders | Simulated fault reports, priorities, assignments and repairs. |
| Meter readings | Simulated individual-building energy and utility readings. |
| Approval audit | Simulated approval requests, decisions and history. |
| Technicians | Fictional staff records and assignments. |

Synthetic records will be clearly identified in the project documentation and data dictionary.

## 4. Data generation principles

1. Use public Finnish classifications and reference observations wherever relevant.
2. Do not invent public-source statistics or present assumptions as facts.
3. Keep actual observations separate from generated records.
4. Document every formula used to generate simulated readings.
5. Use consistent units and timestamps.
6. Maintain valid relationships between sites, assets, work orders and readings.
7. Make demonstration business rules configurable.
8. Avoid personal or confidential information.

## 5. Data validation strategy

### Public data validation

- Verify the source and dataset identifier.
- Record download date and historical period.
- Check licence and attribution requirements.
- Verify measurement units.
- Identify missing and duplicate observations.
- Check timestamp and time-zone handling.
- Check empty and non-numeric measurement values.
- Apply documented plausibility screening.
- Preserve original source files.
- Record file-integrity hashes where appropriate.
- Document any cleaning, transformation or exclusions.

### Synthetic data validation

- Check unique record identifiers and codes.
- Validate required fields.
- Check that lookup references point to existing records.
- Verify that dates and status transitions are logical.
- Verify that SLA deadlines follow configured business rules.
- Verify that approval decisions follow the configured threshold.
- Validate meter-reading units and generated values.
- Test known scenarios, including deliberately simulated anomalies.

## 6. Data lineage and documentation

Each dataset will have a record of:

- Dataset name.
- Provider.
- Original URL.
- Licence and attribution.
- Download date.
- Data period.
- Geographic coverage.
- Measurement units.
- Transformation and cleaning steps.
- Known limitations.
- Validation results.
- File-integrity hash, where applicable.

Original public downloads will be preserved separately from cleaned and transformed datasets.

## 7. Data storage structure

`GridFix-365/Data/`

- `Reference-Data/`
  - `FMI-Weather/`
  - `Statistics-Finland-Building-Stock/`
  - `Fingrid-Electricity/`
- `Synthetic-Data/`
  - `Sites/`
  - `Assets/`
  - `Work-Orders/`
  - `Meter-Readings/`
  - `Approval-Audit/`
  - `Technicians/`
- `Import-Templates/`
- `Data-Dictionary/`

## 8. Expected outcome

GridFix 365 will use a transparent hybrid data strategy:

- Public observations provide real-world reference information.
- Derived values provide documented calculations from public observations.
- Synthetic records provide realistic operational scenarios for application development and testing.

The approach will support Dataverse development, Power Apps, Power Automate and Power BI while maintaining a clear distinction between actual data and simulated demonstration data.

**Important:** All three selected public datasets have now been downloaded and initially validated. The FMI dataset has three missing hourly observations. The Fingrid dataset has missing timestamps and interval anomalies, which were reproduced in a second identical download. Statistics Finland's dataset contains one aggregate record for Tampere. These limitations are documented above. Final record volumes, selected periods and data-generation formulas will be confirmed during implementation and documented with the resulting datasets.