# Wind Speed Data for GSWAI

This repository accompanies *Adaptive Point–Interval Forecasting of Wind Speed via Global Weight Sharing*.

## Workbook

Download [Original Wind Speed Data.xlsx](./Original%20Wind%20Speed%20Data.xlsx) and open the worksheet `十分钟风速`. `PCTimeStamp` is the timestamp field. Columns prefixed `WTG01` through `WTG30` contain 10-minute average wind speeds in m/s for individual turbines. Blank cells are missing observations, not zeros. Timestamps are shown as recorded in the workbook.

## Four study series

| Paper label | Turbine | Start (inclusive) | End (inclusive) | Scenario |
| --- | --- | --- | --- | --- |
| Data 1 | WTG09 | 2011-02-28 12:00 | 2011-05-08 22:30 | Stable |
| Data 2 | WTG24 | 2011-03-16 15:00 | 2011-05-25 01:30 | Low volatility |
| Data 3 | WTG05 | 2011-03-22 12:40 | 2011-05-30 23:10 | High volatility |
| Data 4 | WTG08 | 2011-04-11 16:20 | 2011-06-20 02:50 | Distribution shift |

For each series, select the indicated turbine column. Find the stated start time in `PCTimeStamp`, then take 10,000 consecutive rows including that starting row. The four selected windows contain no missing wind-speed values and have a 10-minute interval between consecutive timestamps.

## Forecasting setup

Each input uses six consecutive observations to predict the next 10-minute wind-speed value. Across each 10,000-observation series, this construction yields 9,994 possible input–target pairs. The study uses a chronological training/validation/test split with proportions of 60%/20%/20%.
