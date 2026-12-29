# GridFix 365 – Data Source and Validation Plan

**Document status:** Proposed – to be confirmed during data collection  
**Project:** GridFix 365 – Energy & Smart-Building Maintenance Hub  
**Data approach:** Public-data-informed synthetic operational dataset  
**Geographical context:** Finland

## 1. Purpose

This document defines the data sources, data-generation approach and validation rules for GridFix 365.

The objective is to ensure that the project uses credible Finnish reference information while clearly distinguishing actual public observations from simulated operational records.

GridFix 365 will not claim that its fictional buildings, equipment, maintenance activities or building-level energy readings represent actual properties or organisations.

## 2. Selected public data sources

### 2.1 Finnish Meteorological Institute – Historical observations

- Provider: Finnish Meteorological Institute (FMI).
- Source: https://en.ilmatieteenlaitos.fi/download-observations
- Data: Historical outdoor temperature observations.
- Planned geographical focus: Tampere-area observation station, subject to availability.
- Planned period: 1 January–31 December 2025, subject to data availability.
- Format: CSV or another supported downloadable format.
- Licence: Creative Commons Attribution 4.0 International.
- Intended use:
  - Provide actual historical weather context.
  - Support weather-informed simulated heating-demand scenarios.
  - Demonstrate time-series analysis in Power BI.

Limitations:
- Weather observations are not building-level energy readings.
- Station location and missing observations must be documented.
- Simulated energy values must not be presented as measured consumption.

### 2.2 Statistics Finland – Building stock

- Provider: Statistics Finland.
- Dataset: Table 15er – Buildings by intended use, year of construction and heat source, 2025.
- Source: https://pxdata.stat.fi/PxWeb/pxweb/en/StatFin/StatFin__raku/15er.px/
- Data:
  - Number of buildings.
  - Building floor area.
  - Intended use of buildings.
  - Year-of-construction groups.
  - Heating-source categories.
  - Regional information.
- Planned geographical focus: Tampere and Pirkanmaa, where available.
- Intended use:
  - Establish realistic Finnish building classifications.
  - Inform fictional site categories.
  - Inform heating-system assumptions.
  - Provide regional statistical context in Power BI.

Limitations:
- Statistics describe groups of buildings, not our fictional individual properties.
- Aggregated statistics cannot be treated as individual building records.
- Reuse and copyright conditions must be checked before publishing extracts.

### 2.3 Fingrid – Electricity consumption in Finland

- Provider: Fingrid.
- Dataset ID: 124.
- Dataset: Electricity consumption in Finland.
- Source: https://data.fingrid.fi/en/datasets/124
- Data: National electricity consumption observations.
- Resolution: 15-minute data for recent observations; earlier data has hourly resolution.
- Unit: MWh/h.
- Historical availability: From 2014.
- Licence: Creative Commons Attribution 4.0 International.
- Intended use:
  - Provide national electricity-demand context.
  - Demonstrate time-series visualisations.
  - Compare broad seasonal patterns.

Limitations:
- This dataset represents national electricity consumption.
- It does not represent individual buildings or local building meters.
- It must not be used as a direct replacement for building-level meter readings.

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
- Preserve original source files.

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

Original public downloads will be preserved separately from cleaned and transformed datasets.

## 7. Data storage structure

GridFix-365/Data/

- Reference-Data/
  - FMI-Weather/
  - Statistics-Finland-Building-Stock/
  - Fingrid-Electricity/
- Synthetic-Data/
  - Sites/
  - Assets/
  - Work-Orders/
  - Meter-Readings/
  - Approval-Audit/
  - Technicians/
- Import-Templates/
- Data-Dictionary/

## 8. Expected outcome

GridFix 365 will use a transparent hybrid data strategy:

- Public observations provide real-world reference information.
- Derived values provide documented calculations from public observations.
- Synthetic records provide realistic operational scenarios for application development and testing.

The approach will support Dataverse development, Power Apps, Power Automate and Power BI while maintaining a clear distinction between actual data and simulated demonstration data.

**Important:** Final record volumes, selected observation stations, downloaded periods and data-generation formulas will be confirmed during implementation and documented with the resulting datasets.