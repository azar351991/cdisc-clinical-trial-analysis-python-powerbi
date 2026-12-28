# ADaM Analysis Summary

## 1. Introduction

This document summarizes the ADaM dataset analysis performed using Python as part of the CDISC-Based Clinical Trial Analysis project.

The analysis covers subject-level information, safety, laboratory results, time-to-event outcomes, and clinical efficacy.

## 2. ADaM Datasets Used

| Dataset | Description | Records |
|---|---|---:|
| ADSL | Subject-Level Analysis | 254 |
| ADAE | Adverse Events Analysis | 1,191 |
| ADLBC | Laboratory Analysis | 74,264 |
| ADLBH | Laboratory Analysis | 49,932 |
| ADLBHY | Laboratory Analysis | 9,954 |
| ADQSADAS | ADAS-Cog Analysis | 12,463 |
| ADQSCIBC | Clinical Assessment | 730 |
| ADQSNPIX | Clinical Assessment | 31,140 |
| ADTTE | Time-to-Event Analysis | 254 |
| ADVS | Vital Signs Analysis | 32,139 |

## 3. Subject-Level Analysis – ADSL

The ADSL dataset was analyzed to understand the study population.

### Key Results

- Total subjects: 254
- Female subjects: 143
- Male subjects: 111
- Mean age: 75.09 years
- Safety population: 254 subjects

### Treatment Distribution

| Treatment Group | Subjects |
|---|---:|
| Placebo | 86 |
| Xanomeline High Dose | 84 |
| Xanomeline Low Dose | 84 |

## 4. Safety Analysis – ADAE

The ADAE dataset was used to analyze adverse events and treatment-emergent adverse events.

### Treatment-Emergent Adverse Events

| Treatment Group | Subjects with TEAE | Safety Population | Incidence |
|---|---:|---:|---:|
| Placebo | 65 | 86 | 75.58% |
| Xanomeline High Dose | 76 | 84 | 90.48% |
| Xanomeline Low Dose | 77 | 84 | 91.67% |

### Serious Adverse Events

| Treatment Group | SAE Records | Subjects |
|---|---:|---:|
| Placebo | 0 | 0 |
| Xanomeline High Dose | 2 | 2 |
| Xanomeline Low Dose | 1 | 1 |

The results are descriptive and should not be interpreted as establishing treatment causality.

## 5. Laboratory Analysis – ADLB

Laboratory datasets were reviewed to understand baseline and post-baseline laboratory results.

### Activities

- Laboratory parameter review.
- Baseline and post-baseline analysis.
- Normal, high, and low result distribution.
- ALT and AST abnormality analysis.
- Treatment-emergent laboratory abnormality review.

### Overall Treatment-Emergent ALT/AST Abnormalities

| Treatment Group | Subjects | Safety Population | Percentage |
|---|---:|---:|---:|
| Placebo | 3 | 86 | 3.49% |
| Xanomeline High Dose | 0 | 84 | 0.00% |
| Xanomeline Low Dose | 1 | 84 | 1.19% |

These summaries are exploratory and depend on the dataset's ANRIND and AENTMTFL definitions.

## 6. Time-to-Event Analysis – ADTTE

The ADTTE dataset was used to demonstrate time-to-event statistical analysis.

### Analysis Performed

- Event and censoring summaries.
- Kaplan-Meier analysis.
- Log-rank test.
- Cox proportional hazards regression.
- Proportional hazards assumption assessment.

### Event Summary

| Treatment Group | Total Subjects | Events | Censored |
|---|---:|---:|---:|
| Placebo | 86 | 29 | 57 |
| Xanomeline High Dose | 84 | 61 | 23 |
| Xanomeline Low Dose | 84 | 62 | 22 |

### Log-Rank Test

- Test statistic: 60.27
- P-value: 8.18 × 10⁻¹⁴

The overall test indicated a statistically significant difference between at least two treatment-group event-time distributions.

### Cox Regression

| Comparison | Hazard Ratio | 95% Confidence Interval | P-value |
|---|---:|---|---:|
| High Dose vs Placebo | 5.13 | 3.24–8.13 | <0.005 |
| Low Dose vs Placebo | 4.47 | 2.84–7.06 | <0.005 |
| Male vs Female | 1.46 | 1.06–2.02 | 0.02 |

The endpoint definition must be verified against the ADTTE metadata before interpreting these estimates clinically.

## 7. Efficacy Analysis – ADQSADAS

The ADQSADAS dataset was used to demonstrate clinical efficacy analysis using ADAS-Cog total scores.

### Analysis Activities

- Reviewed treatment groups.
- Reviewed baseline and follow-up visits.
- Calculated change from baseline.
- Compared treatment groups.
- Performed exploratory Week 24 ANOVA.

### Week 24 ANOVA Results

| Metric | Result |
|---|---:|
| F-statistic | 0.7941 |
| P-value | 0.4532 |

No statistically significant difference in mean change was observed among treatment groups in this exploratory comparison.

This result does not establish equivalence between treatment groups.

## 8. Reports and Visualizations

Generated analysis outputs include:

- ADAS_Cog_Efficacy_Trend.png
- ADLB_Abnormality_Summary.csv
- ADLB_Overall_Safety_Summary.csv
- ADLB_Treatment_Emergent_Summary.csv

## 9. Conclusion

The ADaM analysis demonstrated the use of Python for:

- Subject-level analysis.
- Adverse event and safety analysis.
- Laboratory abnormality analysis.
- Time-to-event statistical analysis.
- Clinical efficacy analysis.
- Statistical reporting and visualization.

The project demonstrates practical use of ADaM datasets for clinical trial analysis.

## 10. Limitations and Disclaimer

This project is intended for educational and portfolio demonstration purposes.

The analyses are exploratory and do not replace a prespecified statistical analysis plan, formal clinical study report, or regulatory review.

Endpoint definitions, analysis flags, and dataset metadata should be verified before drawing formal clinical conclusions.