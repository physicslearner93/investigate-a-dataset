# Why Patients Miss Medical Appointments: No-Show Analysis

Which patient and booking characteristics are linked to missing a scheduled appointment at public clinics in Vitoria, Brazil?

## Key findings

- 20.19% of 110,521 appointments were missed, about one in five.
- Waiting time had the strongest link. The no-show rate rose from 4.65% for same-day appointments to 33.00% for waits of more than 30 days.
- Teenagers (26.64%) and adults aged 18 to 34 (23.97%) missed most often. Patients aged 55 and over missed least, at about 16%.
- Patients who got an SMS reminder missed more often overall (27.57% vs 16.70%). The reason is that no same-day appointment got a reminder. Within the 8 to 30 day and 31+ day bands, reminded patients missed less (29.13% vs 35.55%, and 30.20% vs 37.53%).
- The notebook states that the data cannot show cause, and lists limits such as six weeks of data from one city.

## What I did

- Loaded the Kaggle no-show dataset (110,527 rows, 14 columns) and checked for missing values, duplicates and impossible values.
- Cleaned it: renamed columns, converted dates, calculated waiting time in days, and removed six invalid rows.
- Grouped waiting time and age into bands and compared no-show rates for each.
- Checked the reminder result by waiting-time band after the overall comparison looked misleading.

## Tools

Python, pandas, NumPy, Matplotlib, Jupyter Notebook.

## Files

| File | What it is |
|---|---|
| `workspace/Investigate_a_Dataset.ipynb` | The full analysis, with code, charts and written conclusions |
| `workspace/Investigate_a_Dataset.html` | The same notebook exported to HTML for reading in a browser |

The raw datasets are NOT included in this public repo. The no-show data is a public Kaggle dataset, provided through Udacity.

## How to run

1. Place the no-show CSV in a `Database_No_show_appointments` folder next to the notebook.
2. Install Python with pandas, NumPy, Matplotlib and Jupyter.
3. Open `workspace/Investigate_a_Dataset.ipynb` and run all cells.

## About this project

Completed for the Udacity Data Analyst Nanodegree (passed project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.
