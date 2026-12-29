# Monthly Facilities Report Automation

A Python notebook that turns a month's worth of messy site files into a ready-to-share KPI report in under a minute.

> **Note:** "Northgate Facility Services" and its three sites are fictional. The work-order files are sample data generated for practice.

## Problem
Each office site sends a work-order Excel file every month (HVAC, electrical, plumbing, cleaning, security, lifts). Before the monthly review, someone has to:
- copy all the files into one sheet
- fix columns and site names that don't match
- remove duplicate tickets
- calculate KPIs by site
- write a summary for managers

Done by hand, this is slow and easy to get wrong.

## What the notebook does
1. **Reads** every file named `work_orders_*.xlsx`. A new month just needs a new file; the code does not change.
2. **Standardises columns.** The October file used different names (`Site Name`, `Cost`, `Opened Date`), so a rename map fixes them.
3. **Cleans the data:** fixes site-name typos (lower case, extra spaces), removes 4 duplicate tickets and skips any file uploaded twice by mistake.
4. **Adds KPI columns:** month, resolution hours, closed within SLA, still open.
5. **Calculates KPIs by site and month:** tickets, open tickets, average resolution hours, SLA compliance %, total cost.
6. **Draws a chart** of SLA compliance by site.
7. **Writes a plain-English summary** with the numbers filled in automatically.
8. **Saves one Excel report** with 4 sheets: Summary (with chart), KPIs by Site, Monthly Trend, Clean Data.
9. **Saves and downloads all outputs automatically:** the report, the chart and a text summary, zipped into one file.

## Data
| File | Rows | Problem built in |
|---|---|---|
| `work_orders_2026_09.xlsx` | 178 | None |
| `work_orders_2026_10.xlsx` | 209 | Different column names |
| `work_orders_2026_11.xlsx` | 219 | 4 duplicate tickets, site-name typos |
| `work_orders_2026_12.xlsx` | 185 | 14 tickets still open |

791 rows in, 787 clean tickets out.

## Results (December 2026 report)
- Total work orders: 185 (-14% vs November)
- SLA compliance across all sites: 64.3% (up from 60.9% in November)
- Lowest SLA compliance: Mumbai BKC Office at 59.6%
- Open tickets at month end: 14
- Highest-cost category: HVAC (INR 156,110)

![SLA compliance by site](sla_by_site.png)

**Insight:** Mumbai BKC Office had the lowest SLA compliance of the three sites in both November and December, so it is the site to review first.

## Time saved
| Method | Time |
|---|---|
| By hand in Excel (combine, clean, pivot, write summary) | To be added |
| This notebook | 1.8 seconds |

*Notebook time measured in Google Colab (reading, cleaning, KPIs, chart and Excel report; upload time not included). Manual time will be measured by doing the same steps once by hand with a timer.*

## How to run
1. Open `Monthly_Report_Automation.ipynb` in Google Colab.
2. Click **Runtime → Run all**.
3. When asked, upload the 4 `work_orders_*.xlsx` files.
4. All outputs are saved in an `outputs` folder and downloaded automatically: one zip with everything, plus the report and chart on their own. If the browser asks to allow multiple downloads, click **Allow**.

## Tools
Python, Pandas, Matplotlib, OpenPyXL, Google Colab

## Files
| File | What it is |
|---|---|
| `Monthly_Report_Automation.ipynb` | The notebook, with an explanation above every step |
| `work_orders_2026_*.xlsx` | 4 monthly sample input files |
| `Monthly_Facilities_Report_2026-12.xlsx` | The generated report |
| `sla_by_site.png` | SLA compliance chart |
| `Summary_2026-12.txt` | Plain-text summary, ready to paste into an email |

## Limitations and next steps
- The sample data is fictional; real files may have other problems (missing sites, wrong date formats).
- Next step: schedule the notebook to run automatically on the 1st of each month and email the report.
