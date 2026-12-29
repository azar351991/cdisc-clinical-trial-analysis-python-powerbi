# CDISC-Based Clinical Trial Analysis Using Python & Power BI

## 1. Project Overview

This project demonstrates clinical trial data analysis using CDISC-standardized SDTM and ADaM datasets.

Python is used for data import, validation, integration, statistical analysis, safety analysis, efficacy analysis, and reporting. Power BI is used to develop interactive clinical trial dashboards.

The project uses publicly available CDISC Pilot 01 datasets.

## 2. Project Objectives

- Import and explore SDTM and ADaM datasets.
- Perform basic SDTM data validation.
- Analyze adverse events and treatment-emergent adverse events.
- Evaluate laboratory abnormalities.
- Perform time-to-event analysis.
- Analyze clinical efficacy endpoints.
- Generate statistical summaries and visualizations.
- Present clinical trial results through Power BI dashboards.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Lifelines
- Pyreadstat
- Jupyter Notebook
- Power BI

## 4. Dataset Source

**CDISC Pilot 01**

Source repository: https://github.com/cdisc-org/sdtm-adam-pilot-project

The project uses prepared CDISC-standardized SDTM and ADaM datasets in XPT format. These are not raw EDC/source datasets.

## 5. Project Structure

```text
cdisc-clinical-trial-analysis-python-powerbi/
│
├── Data/
│   ├── Raw/
│   ├── SDTM/
│   └── ADaM/
│
├── Notebooks/
│
├── Reports/
│   ├── Figures/
│   └── Tables/
│
├── PowerBI/
│
├── Documentation/
│
├── src/
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 6. SDTM Analysis

The following SDTM domains were imported and explored:

- DM – Demographics
- AE – Adverse Events
- EX – Exposure
- LB – Laboratory

### Activities

- Dataset import and inspection.
- Demographic data review.
- Adverse event analysis.
- DM and AE dataset integration.
- Severity validation.
- Identification of records requiring data review.

### Key Results

- 1,191 adverse event records.
- 225 unique subjects with adverse events.
- 770 mild, 378 moderate, and 43 severe adverse event records.
- Three fatal-outcome records were identified for review because their AESER values were recorded as N.

The original source values were retained. The records were flagged as data review findings rather than automatically corrected.

## 7. ADaM Analysis

The following ADaM datasets were imported and analyzed:

- ADSL
- ADAE
- ADLBC
- ADLBH
- ADLBHY
- ADQSADAS
- ADQSCIBC
- ADQSNPIX
- ADTTE
- ADVS

### 7.1 Subject-Level Analysis – ADSL

- 254 subjects.
- Demographic summaries.
- Treatment group distribution.
- Safety population review.

### 7.2 Safety Analysis – ADAE

Treatment-emergent adverse events:

| Treatment Group | Subjects with TEAE | Safety Population | Incidence |
|---|---:|---:|---:|
| Placebo | 65 | 86 | 75.58% |
| Xanomeline High Dose | 76 | 84 | 90.48% |
| Xanomeline Low Dose | 77 | 84 | 91.67% |

Additional analysis included adverse event severity and serious adverse events.

### 7.3 Laboratory Analysis – ADLB

- Laboratory parameter summaries.
- Baseline and post-baseline review.
- High and low laboratory result analysis.
- Treatment-emergent abnormality summaries.

Generated reports:

- ADLB_Abnormality_Summary.csv
- ADLB_Overall_Safety_Summary.csv
- ADLB_Treatment_Emergent_Summary.csv

### 7.4 Time-to-Event Analysis – ADTTE

- Event and censoring summaries.
- Kaplan-Meier analysis.
- Log-rank test.
- Cox proportional hazards regression.
- Proportional hazards assumption checks.

The endpoint definition should be confirmed against the dataset metadata before presenting it as a formally defined clinical endpoint.

### 7.5 Efficacy Analysis – ADQSADAS

- ADAS-Cog total score analysis.
- Baseline and follow-up visit summaries.
- Change from baseline analysis.
- Treatment group comparisons.
- Exploratory one-way ANOVA.

Week 24 exploratory ANOVA:

- F-statistic: 0.7941
- P-value: 0.4532

No statistically significant difference in mean change was observed among the treatment groups in this exploratory comparison.

This analysis is not a substitute for a prespecified clinical trial statistical analysis plan.

## 8. Reports and Visualizations

Generated outputs include:

- ADAS_Cog_Efficacy_Trend.png
- ADLB_Abnormality_Summary.csv
- ADLB_Overall_Safety_Summary.csv
- ADLB_Treatment_Emergent_Summary.csv

## 9. Power BI Dashboards

Planned dashboard pages:

1. Clinical Trial Overview
2. Clinical Trial Safety Dashboard
3. Clinical Trial Efficacy Dashboard

Dashboard screenshots and the Power BI report file can be added to the PowerBI folder when finalized.
## 9.1 Power BI Dashboard Screenshots

### Clinical Trial Overview
![Clinical Trial Overview](PowerBI/Screenshots/Clinical_Trial_Overview.png)

### Clinical Trial Safety Dashboard
![Clinical Trial Safety](PowerBI/Screenshots/Clinical_Trial_Safety.png)

### Clinical Trial Efficacy Dashboard
![Clinical Trial Efficacy](PowerBI/Screenshots/Clinical_Trial_Efficacy.png)
## 10. How to Run the Project

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/cdisc-clinical-trial-analysis-python-powerbi.git
```

Navigate to the project:

```bash
cd cdisc-clinical-trial-analysis-python-powerbi
```

Create and activate a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the project in VS Code and run the Jupyter notebooks.

## 11. Limitations

- The analysis uses publicly available prepared CDISC datasets.
- Findings are exploratory and descriptive.
- Endpoint definitions and analysis flags should be verified against the relevant metadata.
- Statistical results should not be interpreted as evidence of causality.
- The analyses do not replace a formal clinical study report or prespecified statistical analysis plan.

## 12. Disclaimer

This project is intended for educational and portfolio demonstration purposes only. It is not intended for clinical decision-making or regulatory submission.