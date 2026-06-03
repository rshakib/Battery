# Lithium-Ion Battery Performance Analysis

This project analyzes one year of operational data from lithium-ion batteries installed in the field. The analysis focuses on evaluating battery usage behavior, charging/discharging patterns, and overall performance efficiency.

## Objective

The goal of this project is to:

- Validate data quality using daily availability threshold (≥ 80%)
- Analyze charging and discharging behavior per battery
- Detect inter-day multiple charge cycles
- Measure average charging and discharging durations
- Calculate charge/discharge performance ratio
- Estimate Battery State of Health (SOH)
- Compute average daily Ah_in and Ah_out per battery

## Project Structure

```
Battery/
│
│── battery_data_logs.csv
│── data_code_details.csv
│── battery_performance_summary.csv
│── battery_analysis.ipynb
│── README.md
├── .gitignore
```

## Key Analysis Performed

- Data availability analysis (96 records/day expectation, ≥ 80% threshold)
- Battery state classification (charging, discharging, idle) based on battery current
- Charging and discharging event detection using state transitions
- Inter-day multiple charge cycle identification
- Average charging and discharging duration calculation
- Daily Ah_in and Ah_out calculation using cumulative lifetime difference
- Charge/Discharge performance ratio calculation
- Battery State of Health (SOH) estimation

## Key Metrics

| Metric                 | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| Charging Events        | Total number of charging events per battery            |
| Discharging Events     | Total number of discharging events per battery         |
| Multiple Cycle Days    | Days with more than one charge cycle                   |
| Avg Charge Duration    | Average duration of charging events (minutes)          |
| Avg Discharge Duration | Average duration of discharging events (minutes)       |
| Avg Daily Ah_in        | Average daily charge input                             |
| Avg Daily Ah_out       | Average daily charge output                            |
| Charge/Discharge Ratio | Avg Daily Ah_in / Avg Daily Ah_out                     |
| SOH (%)                | Avg Daily Ah_out / Max Observed Avg Daily Ah_out × 100 |

## Dongle List

This analysis covers **119 dongles** as specified in the project requirements.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib

## How to Run

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Place data files inside the `data/` folder
3. Open the notebook from the `notebook/` folder
4. Run all cells step by step

## Deliverables

- Cleaned and validated dataset
- Final performance summary CSV (`battery_performance_summary.csv`)
- Jupyter Notebook with full analysis workflow
- Visualizations for top performing and underperforming batteries
