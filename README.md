# Hotel Booking Analysis

This project prepares the H1 dataset for a Tableau analysis of how booking lead time, season, and customer segment relate to resort-hotel cancellations. H1 covers intended arrivals at a Portuguese resort hotel from July 2015 through August 2017. The first and last years are partial, so compare periods with equivalent coverage when interpreting annual or pooled calendar-month totals.

The dataset is from António, de Almeida, and Nunes (2019), [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126). The local copy’s download or mirror URL is unrecorded in the project.

## Running the notebook

Open `notebooks/01_data_preparation.ipynb` in VS Code or a Jupyter-compatible editor. Use a Python 3 kernel with `pandas` and `ipykernel` installed. The notebook was verified with Python 3.12, pandas 2.3.3, and ipykernel 7.0.1. Restart the kernel and run all cells from the project root or the `notebooks/` folder.

## Finding the data

| File | Contents |
| --- | --- |
| `data/raw/H1.csv` | Original input with 40,060 rows and 31 columns |
| `data/cleaned/resort_bookings_prepared.csv` | 40,060 bookings and 37 columns, including dates, totals, and quality flags |
| `data/cleaned/resort_bookings_monthly.csv` | 26 arrival months and 7 columns, including ValidADRCount |
| `data/cleaned/cleaning_audit.csv` | 19 checks with counts, treatments, and results |

The booking export keeps exact repeats because there is no reliable booking ID. ArrivalDate provides the year, month, and day removed from the export. ArrivalDateWeekNumber preserves the source convention. Country NULL values become Unknown, structural Agent and Company NULL values become Not applicable, and Meal Undefined and SC become No meal package.

The cancellation rate is 27.76% across all bookings and 23.48% after excluding the 6,092 exact repeats beyond the first, a difference of 4.28 percentage points. Identical records can represent separate bookings. The difference limits confidence in the reported rate because the data cannot establish which repeats, if any, are errors. Both exports use all bookings.

All cancellation flags agree with the final reservation status. One No-Show status was recorded before its intended arrival date. The export preserves its original flag, status, and status date.

## Continuing in Tableau

- Use the booking-level file to explore cancellations by lead time, arrival season, and customer segment. Set ArrivalDate to Date and Agent and Company to String. ArrivalDate is the intended arrival date.
- Calculate cancellation rate as `SUM([IsCanceled]) / COUNT([IsCanceled])` and format it as a percentage. Recompute the ratio for each view. The monthly export’s CancellationRatePct already uses a 0–100 scale.
- Use the monthly file for arrival trends. Its seven fields are ArrivalMonth, TotalBookings, CanceledBookings, CancellationRatePct, MeanADR, MedianADR, and ValidADRCount. ValidADRCount counts non-missing ADRForAnalysis values within each arrival month, including canceled bookings with valid rates.
- ADR describes booked rates in these exports. Estimating realized revenue, profit, or occupancy requires additional data.
