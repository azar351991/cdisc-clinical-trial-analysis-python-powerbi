# SDTM Analysis Summary

## 1. Introduction

This document summarizes the SDTM dataset import, exploration, integration, and validation activities performed as part of the CDISC-Based Clinical Trial Analysis Using Python & Power BI project.

The analysis uses prepared SDTM datasets obtained from the CDISC Pilot 01 project.

## 2. Datasets Used

The following SDTM datasets were imported in XPT format:

| Dataset | Description |
|---|---|
| DM | Demographics |
| AE | Adverse Events |
| EX | Exposure |
| LB | Laboratory |
| VS | Vital Signs |

Python libraries used:
- Pandas
- NumPy
- Pyreadstat

## 3. Dataset Import and Exploration

The XPT files were imported into Python using the Pyreadstat library.

The following activities were performed:

- Imported SDTM datasets.
- Reviewed dataset dimensions.
- Inspected column names and data types.
- Checked missing values.
- Reviewed subject identifiers.
- Explored domain-level records.

## 4. Demographics Analysis – DM

The DM dataset was reviewed to understand the study population.

Key variables included:

- STUDYID
- USUBJID
- SUBJID
- AGE
- SEX
- RACE
- ARM

The dataset was used as the subject-level reference for integrating adverse event records.

## 5. Adverse Event Analysis – AE

The AE dataset was analyzed to understand adverse event distribution.

### Key Results

| Metric | Result |
|---|---:|
| Total AE records | 1,191 |
| Unique subjects with AE | 225 |
| Mild records | 770 |
| Moderate records | 378 |
| Severe records | 43 |
| Serious AE records | 3 |

### Severity Distribution

Adverse events were grouped by AESEV:

- MILD
- MODERATE
- SEVERE

No invalid severity categories were identified in the reviewed records.

## 6. SDTM Dataset Integration

The DM and AE datasets were integrated using:

- STUDYID
- USUBJID

A left join was performed to identify adverse event records with and without matching subject information.

### Merge Results

| Merge Category | Records |
|---|---:|
| Both | 1,191 |
| Left only | 81 |
| Right only | 0 |

The 81 left-only records represent DM subjects without a matching AE record in this merge.

All 1,191 AE records matched a DM subject.

## 7. Data Quality Review

The following validation activities were performed:

- Checked adverse event severity values.
- Reviewed serious adverse event flags.
- Checked subject-level matching between DM and AE.
- Reviewed adverse event records with fatal outcomes.

### Finding Requiring Review

Three records with fatal outcomes were identified with AESER recorded as N.

The source values were retained without modification.

These records were flagged for further data review. This finding does not independently establish that the source data are incorrect.

## 8. Conclusion

The SDTM analysis demonstrated the use of Python for:

- Importing CDISC XPT datasets.
- Exploring standardized clinical trial data.
- Reviewing demographics and adverse events.
- Integrating SDTM domains.
- Performing basic data validation.
- Identifying records requiring additional review.

The resulting findings provide a foundation for the subsequent ADaM analysis.

## 9. Disclaimer

This analysis is intended for educational and portfolio demonstration purposes. It does not replace formal clinical data management, medical review, or regulatory data validation procedures.