# Resort Hotel Booking Analysis

Exploring booking patterns, cancellations, and booked room rates using Python and Power BI.

| Team member | CMS ID |
|---|---|
| Muskan Ejaz | 522695 |
| Zainab Hashmi | 501868 |

## Project overview

This project examines bookings from one resort hotel to understand how lead time, arrival period, and customer or market segment relate to cancellations. Python was used to prepare and check the data. Power BI was used to explore relationships and present interactive findings.

**Research question:** How do booking lead time, season, and customer segment relate to resort-hotel cancellations?

The project follows a complete workflow: inspecting the original data, documenting cleaning decisions, creating useful fields, reducing data through monthly aggregation, validating exports, and building visual explanations.

## Dataset and source

The project uses **H1 (Resort Hotel)** from *Hotel booking demand datasets* by Nuno Antonio, Ana de Almeida, and Luis Nunes.

- **Original records:** 40,060 bookings.
- **Original variables:** 31.
- **Intended arrival dates:** 1 July 2015–31 August 2017.
- **Unit of observation:** one booking record, including canceled bookings.
- **Original publication:** [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126).
- **Download mirror used:** [H1.csv](https://raw.githubusercontent.com/MGCodesandStats/hotel-modelling/master/H1.csv).

The source publication should be cited when reusing the data. A booking is not necessarily a completed stay. The dataset has no reliable unique booking identifier for establishing whether identical records are accidental duplicates.

### Variable types

| Type | Examples | Purpose |
|---|---|---|
| Quantitative | LeadTime, ADR, Adults, Children, stay nights | Comparing timing, prices, party size, and stay duration |
| Categorical | Country, Meal, MarketSegment, CustomerType, DepositType | Comparing booking groups |
| Temporal | ArrivalDate, ReservationStatusDate | Examining arrival periods and reservation status dates |
| Binary | IsCanceled, IsRepeatedGuest | Summarizing cancellation and repeat-guest patterns |

Agent and Company are identifiers. Although some identifiers contain digits, they are not continuous measurements.

## Repository contents

| Path | Purpose |
|---|---|
| [data/raw/H1.csv](data/raw/H1.csv) | Unchanged original resort-hotel dataset |
| [notebooks/01_data_preparation.ipynb](notebooks/01_data_preparation.ipynb) | Inspection, cleaning, transformation, reduction, and export checks |
| [notebooks/02_analysis_checks.ipynb](notebooks/02_analysis_checks.ipynb) | Numerical checks supporting the visual analysis |
| [data/cleaned/resort_bookings_prepared.csv](data/cleaned/resort_bookings_prepared.csv) | Booking-level prepared dataset |
| [data/cleaned/resort_bookings_monthly.csv](data/cleaned/resort_bookings_monthly.csv) | Monthly aggregated dataset |
| [data/cleaned/cleaning_audit.csv](data/cleaned/cleaning_audit.csv) | Documented data-quality issues and treatments |
| [powerbi/Resort_Booking_Analysis.pbix](powerbi/Resort_Booking_Analysis.pbix) | Editable Power BI report |
| [powerbi/measures.dax](powerbi/measures.dax) | Supporting DAX measure definitions |
| [visuals/powerbi/](visuals/powerbi/) | Screenshots of report pages and interactive states |
| [report/](report/) | Technical report in Word and PDF |
| [presentation/](presentation/) | Six-slide presentation, PDF, and presentation notes |
| [docs/Project_Information.pdf](docs/Project_Information.pdf) | Project information and usage instructions |

## 1. Inspecting the original data

Initial inspection checked dimensions, column types, missing values, category frequencies, numeric ranges, and exact repeated rows. Text representations were examined to reveal spaces and padded NULL labels that ordinary missing-value counts did not detect.

The original CSV was preserved. Transformations were performed on a separate working copy so before-and-after evidence remained available.

## 2. Cleaning and preparing the data

### Missing values and text labels

| Issue | Observed count | Treatment |
|---|---:|---|
| Missing Country | 464 | Assigned an explicit Unknown category rather than guessing nationality |
| Padded NULL labels in Agent | 8,209 | Trimmed spaces and labelled Not applicable, following the source dictionary |
| Padded NULL labels in Company | 36,952 | Trimmed spaces and labelled Not applicable, following the source dictionary |
| Spaces around category values | Checked across text fields | Trimmed surrounding whitespace |

The final export labels structural Agent/Company NULL values **Not applicable** and retains identifiers as text. Missing country information remains **Unknown** rather than being guessed.

Following the authors’ dictionary, Meal **Undefined** (1,169 records) and **SC** (86 records) were combined as **No meal package**, affecting 1,255 records. These codes indicate no meal package rather than unresolved missing data.

Whitespace cleanup identified **204,232 padded text cells** across the original data. No whitespace-only labels remained after trimming. The final cleaning audit contains **19 checks**.

### Reviewing unusual values

| Check | Observed count | Treatment |
|---|---:|---|
| ADR below zero | 1 | Preserved original ADR; excluded its rate from pricing calculations through ADRForAnalysis |
| ADR equal to zero | 751 | Retained and flagged; zero rates were not automatically classified as errors |
| Total guests equal to zero | 13 | Retained and flagged for review |
| Total nights equal to zero | 384 | Retained and flagged for review |
| More than 10 adults | 12 | Retained and flagged; large groups may be genuine |
| Exact repeated rows beyond first occurrence | 6,092 | Retained in the main dataset; assessed through a sensitivity comparison |

High lead times and long stays were examined rather than automatically removed. Statistical screening identifies unusual records; it does not prove that they are incorrect. Pricing summaries use ADRForAnalysis so the negative rate is blank rather than replaced with an invented value. Retained zero rates remain part of those summaries unless an analysis explicitly states a different filter.

### Creating and converting fields

- **TotalGuests:** Adults + Children + Babies.
- **TotalNights:** StaysInWeekNights + StaysInWeekendNights.
- **ArrivalDate:** constructed from the original arrival year, month, and day.
- **ReservationStatusDate:** converted from text to a date.
- **ADRForAnalysis:** original ADR where non-negative; missing for the negative rate.
- **Quality flags:** negative ADR, zero ADR, zero guests, zero nights, and large groups.

Both date conversions produced zero missing or failed dates in the recorded checks. One No-Show status date preceded intended arrival by one day. Its original values were preserved and documented.

### Reviewing redundant information

The original arrival year, month, and day-of-month columns were removed from the prepared export after ArrivalDate was validated, because they can be derived from that date. Raw fields remain available in the original CSV.

ArrivalDateWeekNumber differed from ISO weeks on **21,365 rows** and also differed from the two calendar conventions tested, so its original values were retained. IsCanceled and ReservationStatus were retained for their different analytical uses. Guest and stay components were retained because totals do not replace composition information.

### Preserving repeated records

Identical booking attributes do not establish that a row was recorded twice by mistake. Therefore, all 40,060 bookings remain in the main prepared dataset.

| Sensitivity scenario | Cancellation rate |
|---|---:|
| All booking records | 27.763355% |
| Excluding exact repeats beyond the first | 23.480923% |
| Difference | 4.282432 percentage points |

This difference is material. The main rate describes the supplied records, while the sensitivity comparison shows that repeated records affect the result. Neither scenario proves the true rate for unique real-world bookings.

## 3. Reducing the data through monthly aggregation

**The data reduction technique is aggregation.** Booking-level records were grouped by arrival year-month to create a smaller summary table.

| Dataset | Rows | Grain |
|---|---:|---|
| Prepared bookings | 40,060 | One booking record |
| Monthly summary | 26 | One arrival year-month |

**Reduction:** `(1 - 26 / 40060) × 100 = 99.9351%`, approximately **99.94%**.

The monthly export contains:

| Field | Meaning |
|---|---|
| ArrivalMonth | Arrival year-month |
| TotalBookings | Booking count in the month |
| CanceledBookings | Sum of cancellation flags |
| CancellationRatePct | Canceled bookings divided by total bookings, expressed on a 0–100 scale |
| MeanADR | Mean non-missing ADRForAnalysis |
| MedianADR | Median non-missing ADRForAnalysis |
| ValidADRCount | Number of non-missing ADRForAnalysis observations |

Aggregation makes monthly trends easier to inspect and reduces the number of records needed for summary views. It loses individual-booking detail, within-month variation, and the ability to apply arbitrary booking-level filters. The full prepared data was retained for those tasks.

This is a deliberate reduction of analytical detail, not deletion of allegedly bad records. PCA or sampling was not required in addition: the assignment permits aggregation as a reduction method.

## 4. Exploring the data in Power BI

The booking-level prepared file is the primary report source. Monthly summaries are not joined onto every booking because this would risk repeating totals.

The screenshot portfolio documents these nine chart views:

| Visual | Analytical purpose |
|---|---|
| Monthly bookings by outcome | Comparing booking volume and outcomes over time |
| Monthly cancellation rate | Tracking changing cancellation proportions |
| Cancellation by lead-time band | Comparing advance-booking groups |
| Cancellation by market segment | Comparing booking channels/segments |
| Monthly rate and lead time | Exploring concurrent timing patterns |
| Segment-by-lead-time heatmap | Examining differences within combinations of groups |
| ADR distribution | Showing the spread of booked rates |
| Monthly mean and median ADR | Comparing price level and skew over time |
| Cancellation by deposit type | Comparing deposit categories with appropriate caution |

The report covers booking trends, lead-time differences, segment comparisons, pricing, and limitations. Slicers and chart selections support exploration across arrival periods and booking groups. The technical report and saved screenshots document the implemented chart portfolio and tested interaction states.

### Core numeric measures

```dax
Total Bookings = COUNTROWS(Bookings)

Canceled Bookings = SUM(Bookings[IsCanceled])

Cancellation Rate = DIVIDE([Canceled Bookings], [Total Bookings])

Mean ADR = AVERAGE(Bookings[ADRForAnalysis])

Median ADR = MEDIAN(Bookings[ADRForAnalysis])

Valid ADR Count = COUNT(Bookings[ADRForAnalysis])
```

Cancellation Rate returns a fraction and is formatted as a percentage. It is not multiplied by 100 again. The monthly CSV's CancellationRatePct already uses a 0–100 scale and must be interpreted accordingly.

Text Display measures are used only for card formatting. Numeric measures are used in calculations and charts. Group cancellation rates use each group's booking count as the denominator; subgroup percentages are not averaged to obtain the overall rate.

### Baseline checks

| Metric | Full-data value |
|---|---:|
| Total bookings | 40,060 |
| Canceled bookings, including No-Shows under the source flag | 11,122 |
| Source status: Canceled | 10,831 |
| Source status: No-Show | 291 |
| Cancellation rate | 27.76% |

The visual analysis identified a notable lead-time association: approximately **6.5%** cancellations among bookings made 0–7 days ahead, compared with **41.3%** for 181–365 days. These are descriptive comparisons, not causal effects. Exact group definitions and denominators are available in the analysis checks and report.

The analysis-check notebook also compares September 2015–August 2017, giving each calendar month equal two-year coverage. It examines seasonal rates under a common lead-time mix and compares Online TA with Direct within lead-time bands. This goes beyond comparing raw totals, while still leaving possible segment/deposit confounding.

Very small groups require caution. For example, a displayed 100% rate for Groups in August represents only 6 of 6 bookings in the recorded check.

## 5. Designing and testing the visuals

Design choices include readable labels, consistent colors, explicit units, chronological date ordering, and counts alongside rates. Monthly lines use straight segments rather than smoothed curves that imply unsupported bends between observations.

Interactivity checks covered the 2016 arrival-period filter, synchronized selections where configured, Online TA, Groups, the 0–7-day lead-time group, and reset behavior. The recorded full-data reset returned 40,060 bookings and approximately 27.8% cancellation.

The saved report should be used to verify interactions. Screenshots illustrate states but cannot replace an interactive PBIX. KPI cards and slicers are supporting elements, not substitutes for the required substantive charts.

## 6. Ethics and limitations

- **Coverage:** one historical resort hotel does not represent all hotels or current tourism conditions.
- **Unequal periods:** 2015 and 2017 are partial years. Raw annual totals and pooled month-name totals are not directly comparable measures of demand.
- **Causation:** lead time, segment, and deposit associations may reflect other booking characteristics.
- **Revenue:** ADR is a booked rate, not profit or confirmed realized revenue. Booking counts do not establish occupancy.
- **Repeated records:** the 4.28-percentage-point sensitivity must accompany interpretation of the overall rate.
- **Pricing quality:** the negative ADR is excluded from rate statistics; retained zeros and flagged records require transparent interpretation.
- **Privacy:** the source removed identifying hotel/customer details. Identifiers should not be used to identify people.
- **Accessibility:** labels, contrast, and non-color cues support readability. No screen-reader test was reported, so full accessibility compliance is not claimed.
- **Small groups:** extreme percentages can arise from very few bookings and should be shown with counts.

Two fixed chart subtitles were identified in the final project review as describing the unfiltered data. Interpret them as baseline context when applying filters. Some wide report figures may be easier to read in the interactive report or at higher PDF zoom.

## 7. Checking reproducibility

The final repository contains a **40,060 × 37** prepared dataset, a **26 × 7** monthly dataset, and a **19 × 5** audit. File dimensions and document page counts were checked against the published files.

The project completion review recorded successful fresh-kernel notebook runs, CSV reload checks, preserved original-data checksum, and reconciliation of monthly booking/cancellation totals with the booking-level dataset.

The final review also recorded reopening the saved PBIX and comparing interactive results with Python. These checks support consistency; they do not eliminate source-data limitations.

To rerun:

1. Download this repository or clone it.
2. Use a Python environment with Jupyter support and the dependencies listed in the notebooks/project information.
3. Run `notebooks/01_data_preparation.ipynb` from a fresh kernel.
4. Run `notebooks/02_analysis_checks.ipynb`.
5. Review the resulting audit and exported CSVs before refreshing Power BI.

Avoid changing the original CSV. Outputs are written to `data/cleaned`.

## 8. Opening the Power BI report

1. Open [powerbi/Resort_Booking_Analysis.pbix](powerbi/Resort_Booking_Analysis.pbix) in Power BI Desktop.
2. If the original computer's CSV path cannot be found, open **Transform data → Data source settings → Change Source**.
3. Select the local `data/cleaned/resort_bookings_prepared.csv` file. Update any other configured sources as needed.
4. Apply changes and refresh.
5. Clear filters and confirm the baseline of 40,060 bookings and 27.76% cancellation.
6. Try date/segment filters and chart selections, then clear them to restore the full-data view.

A public Power BI Service link is not required to open the local PBIX. GitHub previews do not run Power BI interactivity.

## 9. Deliverables

- **Technical report:** Word and PDF; the PDF contains 19 pages.
- **Presentation:** editable PowerPoint and PDF, exactly six slides.
- **Presentation notes:** Word and PDF, with demonstration steps and fallback screenshots.
- **Power BI report:** editable PBIX and DAX definitions.
- **Reproducible preparation:** notebooks, raw data, cleaned data, monthly summaries, and cleaning audit.
- **Project information:** setup, file guide, and usage instructions.

The planned presentation allocation is Muskan Ejaz on slides 1–3 and Zainab Hashmi on slides 4–6. Notes estimate approximately 13.5 minutes overall; actual timing must be confirmed by rehearsal. This allocation is a presentation plan, not evidence of completed work contributions.

## 10. Requirement coverage

| Requirement | Evidence |
|---|---|
| At least 10,000 records | 40,060 original bookings |
| Numeric, categorical, temporal variables | Dataset fields and validated dates |
| Documented cleaning | Preparation notebook and cleaning audit |
| Missing/category/outlier/redundancy decisions | Before/after evidence and documented treatments |
| At least one reduction technique | Monthly aggregation: 40,060 → 26 records |
| Six or more substantive visuals | Nine chart screenshot views in the final portfolio; PBIX and report provide the context |
| Two or more interactive visuals | PBIX controls and recorded interaction examples |
| Analytical depth and narrative | Report findings, comparisons, and sensitivity analysis |
| Ethics and accessible design | Report and design limitations |
| 15–20-page report | PDF contains 19 pages |
| 12–15-minute presentation | Six-slide deck with estimated 13.5-minute notes; rehearsal still needed |
| Team presentation | Named speakers and proposed equal time allocation |

The rubric is an assessment standard, not a guarantee of marks. Final submission checks should include opening the files, counting substantive charts, testing interactions, confirming readable figures, rehearsing the timing, and following the course's attribution and assistance requirements.
