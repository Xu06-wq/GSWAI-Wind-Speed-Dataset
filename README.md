# Wind Speed Data for GSWAI

This repository contains the wind-speed observations used in *Adaptive Point–Interval Forecasting of Wind Speed via Global Weight Sharing*.

## Files

- `Original Wind Speed Data.xlsx`: timestamps (`PCTimeStamp`) and 10-minute average wind speeds (m/s) for 30 turbines in Shandong, China.

Use the WTG prefix in each column name to identify the turbine. Blank cells indicate missing observations and should not be interpreted as zero.

## Four main scenarios

Each scenario uses 10,000 consecutive observations from the specified turbine, beginning at the timestamp below (inclusive). Timestamps are those recorded in the workbook.

| Paper label | Turbine | Start | Scenario |
|---|---|---|---|
| Data 1 | WTG09 | 2011-02-28 12:00 | Stable |
| Data 2 | WTG24 | 2011-03-16 15:00 | Low volatility |
| Data 3 | WTG05 | 2011-03-22 12:40 | High volatility |
| Data 4 | WTG08 | 2011-04-11 16:20 | Distribution shift |

The forecasting input consists of the six preceding observations, and the chronological training/validation/test split is 60%/20%/20%. 
