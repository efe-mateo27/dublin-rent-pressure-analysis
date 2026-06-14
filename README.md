# Dublin Rent Pressure Analysis — EDA on Rental Affordability Trends

This project explores rent pressure across Dublin, the Greater Dublin Area, and Outside the Greater Dublin Area using quarterly RTB rent data.

The goal is to understand how rents have changed over time, where rent pressure is highest, and whether pressure has spread beyond Dublin.

---

## Business / policy question
How have average monthly rents changed across Dublin and surrounding regions, and what does this suggest for renters, employers, policymakers, and housing planners?

---

## Dataset
Dataset: Dublin Economic Monitor — RTB rents  
Source page: `https://data.smartdublin.ie/dataset/dublin-economic-monitor/resource/7f6284cc-b37b-4eea-b72f-b84d0af1c6b0`

Local dataset file:
`dublin_rtb_rents.csv`

Time range:
- Q3 2007 to Q2 2025

Cleaned dataset:
- 72 rows
- 11 cleaned columns

---

## Data cleaning
The original CSV contained extra empty/helper columns and rent values stored as text strings.

Cleaning steps:
- Removed empty/helper columns such as `Column2`, `Column4`, and unnamed columns.
- Standardized column names by stripping spaces.
- Converted rent columns from euro-formatted strings to numeric values.
- Converted YoY and QoQ percentage columns to numeric values.
- Parsed quarter labels such as `Q3 07` into proper dates.
- Saved cleaned output to `cleaned_dublin_rents.csv`.

---

## Key visuals

### Average monthly rent over time
![Average monthly rent over time](rent_trend_over_time.png)

### Latest rent comparison
![Latest rent comparison](latest_rent_comparison.png)

### Rent increase from lowest point
![Rent increase from lowest point](rent_increase_from_lowest_point.png)

### Year-on-year rent growth over time
![YoY rent growth over time](yoy_rent_growth_over_time.png)

### Average YoY growth: pre-2020 vs 2020 onward
![Average YoY growth pre vs post 2020](avg_yoy_growth_pre_post_2020.png)

### Dublin rent premium over time
![Dublin rent premium over time](dublin_rent_premium_over_time.png)

---

## Key findings

### 1. Dublin remains the most expensive region
In Q2 2025:
- Dublin average monthly rent: **€2,142**
- Greater Dublin Area: **€1,647**
- Outside GDA: **€1,203**

Dublin’s rent premium remains large:
- Dublin vs GDA gap: **€495**
- Dublin vs Outside GDA gap: **€939**

---

### 2. Rent pressure has spread beyond Dublin
From the lowest point in each region to Q2 2025:
- Dublin increased by **106.56%**
- Greater Dublin Area increased by **117.00%**
- Outside GDA increased by **123.19%**

This suggests that while Dublin is still the most expensive region, the fastest percentage growth has occurred outside the GDA.

---

### 3. Post-2020 rent growth accelerated strongly outside Dublin
Average YoY rent growth:

| Region | Pre-2020 | 2020 onward |
|---|---:|---:|
| Dublin | 2.27% | 4.55% |
| Greater Dublin | 1.35% | 6.27% |
| Outside GDA | 0.43% | 8.48% |

Outside GDA had the strongest post-2020 acceleration.

---

### 4. Dublin’s rent premium is still large, but outward pressure is rising
The Dublin rent premium over Outside GDA remained close to **€939** in Q2 2025, but faster rent growth outside the GDA suggests affordability pressure is becoming more widespread.

---

## Saved outputs

Key files included in this repository:
- `Dublin_Rent_Pressure.ipynb`
- `dublin_rtb_rents.csv`
- `cleaned_dublin_rents.csv`
- `final_insights_summary.csv`
- `rent_trend_over_time.png`
- `latest_rent_comparison.png`
- `rent_increase_from_lowest_point.png`
- `yoy_rent_growth_over_time.png`
- `avg_yoy_growth_pre_post_2020.png`
- `dublin_rent_premium_over_time.png`

---

## How to run
1) Install dependencies:

```bash
pip install -r requirements.txt

2) Run the notebook:

- `Dublin_Rent_Pressure.ipynb`