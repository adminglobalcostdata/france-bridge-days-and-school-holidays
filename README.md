# France Bridge Days, Leave Windows and School Holidays

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/france-bridge-days-and-school-holidays) ![Licence](https://img.shields.io/badge/licence-Open_Licence_2.0-blue) ![Records](https://img.shields.io/badge/records-1%2C000-green)

French long weekends, bridge days (ponts) and the longest breaks for 1 to 10 days of leave, 2020-2030, with overlap against school vacations of zones A, B and C and the term-time days a parent would miss. Public holidays x school calendar. Pay per record.

## What you get
- **1,000 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [France Bridge Days, Leave Windows and School Holidays on Apify](https://apify.com/phonic_lily/france-bridge-days-and-school-holidays).

## One record
```json
{
  "record_id": "alsace-moselle-2020-01-01-2020-01-05-k2",
  "record_type": "break_window",
  "year": 2020,
  "calendar": "alsace-moselle",
  "kind": "extended_break",
  "start_date": "2020-01-01",
  "end_date": "2020-01-05",
  "start_weekday": "Wednesday",
  "end_weekday": "Sunday",
  "length_days": 5,
  "leave_days": 2,
  "leave_dates": [
    "2020-01-02",
    "2020-01-03"
  ]
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/france-bridge-days-and-school-holidays').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~france-bridge-days-and-school-holidays/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `record_id` | Unique key: for a window regime, first day, last day and leave days (e.g. metropole-2025-05-29-2025-06-01-k1); for a vacation school-zone-first day-name. |
| `record_type` | break_window (leave window around public holidays) or school_vacation (one vacation of one zone). |
| `year` | Calendar year of the first day. |
| `calendar` | Public-holiday regime of a break_window: metropole or alsace-moselle; null for school_vacation. |
| `kind` | long_weekend (0 leave days), bridge (1 leave day) or extended_break (2 to 10); null for school_vacation. |
| `start_date` | First day (ISO date). |
| `end_date` | Last day (ISO date); for a school vacation, the last day before classes resume. |
| `start_weekday` | Weekday of the first day. |
| `end_weekday` | Weekday of the last day. |
| `length_days` | Total length in consecutive days. |
| `leave_days` | Working days to take off inside the window (0 for a long weekend); null for school_vacation. |
| `leave_dates` | ISO dates of the working days to take off; null for school_vacation. |
| `days_off_per_leave_day` | length_days / leave_days; null when no leave is needed or for school_vacation. |
| `is_best_for_leave_days` | True for the longest window of its year, regime and number of leave days (ties all true); null for school_vacation. |
| `holiday_names` | Names of the public holidays inside the record, as published (French). |
| `holiday_dates` | ISO dates of those public holidays. |
| `school_zone` | Zone A, B or C of a school_vacation; null for break_window. |
| `vacation_name` | Name of the school vacation (e.g. Vacances de Printemps, Pont de l'Ascension); null for break_window. |
| `school_year` | School year of the vacation (e.g. 2025-2026); null for break_window. |
| `classes_resume_date` | Date classes resume after the vacation (ISO); null for break_window. |
| `overlap_days_zone_a` | Number of days of the record that fall in zone A school vacations; null when the school calendar does not cover the period. |
| `overlap_days_zone_b` | Same for zone B. |
| `overlap_days_zone_c` | Same for zone C. |
| `term_leave_days_zone_a` | Leave days of the window that fall outside zone A vacations (class days a parent would miss); null for school_vacation or outside school coverage. |
| `term_leave_days_zone_b` | Same for zone B. |
| `term_leave_days_zone_c` | Same for zone C. |
| `school_vacations` | Zone-prefixed names of the school vacations overlapping the window (e.g. 'A: Vacances de Printemps'); null for school_vacation or outside school coverage. |

## Data, licence and attribution
One record per leave window or per school vacation in France, 2020 to 2030. Built from two official open datasets and one calculation that neither provides: for each public-holiday cluster, how many working days you must take off to turn it into a long break, and how that break falls against the school vacations of zones A, B and C. Every figure is computed from the source rows; nothing is typed in by hand.

Calculation. A rest day is a Saturday, a Sunday or a public holiday of the chosen regime (metropole, or alsace-moselle which adds Good Friday and 26 December); every other day is a working day (five-day week, Saturday counted as rest). A leave window is a run of consecutive days that starts and ends on a rest day, is preceded and followed by a working day, and contains at least one public holiday. leave_days is the number of working days inside the window (the days to take off), length_days its total length, days_off_per_leave_day = length_days / leave_days. kind = long_weekend (0 leave days, at least 3 days), bridge (1 leave day, the pont: a working day sandwiched between a holiday and a weekend) or extended_break (2 to 10 leave days). Windows with 1 to 10 leave days are listed when at least 3 of their days are free rest days (length_days minus leave_days is 3 or more); for 1 to 5 leave days all such windows are kept, for 6 to 10 leave days only the longest window of the year. is_best_for_leave_days marks the longest window of each year, regime and number of leave days (ties are all marked). A window belongs to the year of its first day and may run into the next year.

School vacations. A vacation covers the days from its first day up to the day before classes resume (classes_resume_date). Dates come from the Education nationale dataset, pupil rows only (teacher rows ignored), identical across the academies of a zone (checked: no divergence), zero-length markers dropped. 'Pont de l'Ascension' is kept as a school break because the dataset publishes it for the three zones. For every window, overlap_days_zone_a/b/c is the number of its days that fall in that zone's vacations and term_leave_days_zone_a/b/c the number of its leave days that fall outside them (class days a parent would miss). The same overlap columns on school_vacation records give the overlap between zones (the own zone equals length_days).

Scope measured on this snapshot: 1,000 records = 850 leave windows (429 metropole, 421 alsace-moselle; 102 long_weekend, 63 bridge, 685 extended_break) + 150 school vacations (50 per zone, first day from 2020-02-08 to 2028-05-25). School fields are null (never 0) where the dataset has no vacation for the period: the school calendar published so far ends on 2028-05-29, so the 236 windows of 2028 (after that date), 2029 and 2030 carry null school fields. Calendars of later years may be revised by the ministry. Public holidays of overseas territories and school calendars of Corsica and overseas academies are out of scope. Pentecost Monday is returned as a public holiday although many employers make it a solidarity working day; check your own agreement. Informational only: the official texts prevail.

Control sample, recounted by hand from the raw public-holiday files and a calendar: (1) Ascension 2025 falls on Thursday 29 May; Friday 30 May is the only working day to take, Saturday 31 May and Sunday 1 June follow: a 4-day break for 1 leave day (record metropole-2025-05-29-2025-06-01-k1, leave_dates 2025-05-30). (2) 14 July 2026 is a Tuesday; Monday 13 July is the bridge day, preceded by the weekend of 11 and 12 July: 4 days for 1 leave day (metropole-2026-07-11-2026-07-14-k1). (3) In 2024, 8 May (Wednesday) and Ascension (Thursday 9 May) are consecutive holidays; Friday 10 May is the only working day to take: 5 days from Wednesday 8 to Sunday 12 May for 1 leave day (metropole-2024-05-08-2024-05-12-k1). All three are in the data with these exact values.

Sources and licences:
- calendrier.api.gouv.fr (public holidays), Licence Ouverte / Open Licence 2.0.
- Ministère de l'Éducation nationale, data.education.gouv.fr, Le calendrier scolaire (fr-en-calendrier-scolaire), Licence Ouverte / Open Licence 2.0 (Etalab), changes made.

**Licence:** Open Licence 2.0 (Etalab) for both sources: public holidays (calendrier.api.gouv.fr) and the school calendar (data.education.gouv.fr, Ministère de l'Éducation nationale)

**Attribution:** Sources: (1) calendrier.api.gouv.fr, Jours fériés en France (metropole and alsace-moselle regimes, years 2019 to 2031), Licence Ouverte / Open Licence 2.0; (2) Ministère de l'Éducation nationale (DNE), data.education.gouv.fr, dataset « Le calendrier scolaire » (fr-en-calendrier-scolaire, modified 2026-10-01), zones A, B and C, pupils, Licence Ouverte / Open Licence 2.0 (Etalab). Changes made: public holidays and school vacations combined by date; bridge days, leave windows, school-vacation overlap by zone and term-time leave days computed; vacation end dates converted from the resumption date to the last vacation day.

Snapshot date: Public holidays calendrier.api.gouv.fr and school calendar data.education.gouv.fr (modified 2026-10-01), both read 2026-11-16. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/france-bridge-days-and-school-holidays.html](https://adminglobalcostdata.github.io/datasets/france-bridge-days-and-school-holidays.html).
