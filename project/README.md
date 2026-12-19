# Household Electricity Consumption: Hypothesis Testing and Monte Carlo Simulation

**Course:** CSE 413 — Simulation & Modeling Lab  
**Dataset:** [240,000+ Household Electricity Consumption Records (Kaggle)](https://www.kaggle.com/datasets/thedevastator/240000-household-electricity-consumption-records) (derived from the UCI Individual Household Electric Power Consumption dataset)

## Overview

This project investigates temporal patterns in residential electricity demand using minute-by-minute smart-meter data (260,640 raw rows; 153,229 clean rows aggregated to 106 complete days and 2,553 complete hours). Classical statistical inference methods taught in CSE 413 are paired with 10,000-iteration Monte Carlo simulations for cross-validation and monthly electricity bill modeling.

## Research Questions & Summary of Findings

| ID | Method | Finding | p-value | Decision ($\alpha = 0.05$) |
|---|---|---|---|---|
| **RQ1** | One-Sample t-Test ($\mu_0 = 1.0\text{ kW}$) | Sample mean daily power is `1.1397 kW` ($t = 2.675, df = 105$, 95% CI `[1.0361, 1.2432] kW`) | `0.00867` | **Reject $H_0$** |
| **RQ2** | Two-Sample Welch t-Test (Levene $F = 11.414, p = 0.0010$) | Weekend mean (`1.4270 kW`) exceeds weekday mean (`1.0315 kW`) by `0.3955 kW` ($t = 2.865, df = 35.96$, Cohen's $d = 0.775$) | `0.00691` | **Reject $H_0$** |
| **RQ3a** | Chi-Square Goodness-of-Fit (Weekdays) | High-consumption days (> median) are spread across weekdays as expected by chance ($\chi^2 = 5.785, df = 6$) | `0.448` | **Fail to reject $H_0$** |
| **RQ3b** | Chi-Square Goodness-of-Fit (Period of Day) | High-consumption hours (> 75th pct `1.687 kW`) concentrate in evening `18–24` ($\chi^2 = 225.874, df = 3$) | `1.08e-48` | **Reject $H_0$** |
| **RQ4** | Monte Carlo Verification & Bill Model | Permutation ($p = 0.00060$), Bootstrap 95% CI (`[0.1317, 0.6624] kW`), and Multinomial $\chi^2$ agree with classical tests; 30-day bill mean = `122.88` (90% range `[106.85, 139.38]`) at `0.15/kWh` | – | **Confirmed** |

## Files in `project/`

- `SIM_Project_Household_Electricity_Hypothesis_Testing.ipynb` — Complete executable analysis notebook
- `Project_Report_Household_Electricity_Hypothesis_Testing.docx` — Formal project report with theory, pseudocode, colored snippets, diagrams, and output screenshots
- `requirements.txt` — Python dependencies

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook SIM_Project_Household_Electricity_Hypothesis_Testing.ipynb
```

Set `DATA_PATH` in Cell 6 if using a local CSV, or let `kagglehub` download the dataset automatically.
