# NY-16 Data Journalism Final — December 4 workshop kit

**Project:** The Bronx's shrinking share of NY-16's Democratic electorate  
**By:** Jelani White  
**Class:** Fundamentals of Data Journalism (JOUR 71105), Nigel Chiwaya  
**Workshop:** Friday, December 4, 2026  
**Final submission / presentation:** Friday, December 11, 2026

## Quick start

1. Unzip the folder. Keep `index.html` and `style.css` next to one another.
2. Double-click `index.html` to open the draft site in a browser — no server, npm, or network connection is required for the local page (external source links need internet).
3. Edit article text in `index.html` and styling in `style.css`.
4. The CSS-only stacked bars are already populated with verified 2020, 2024, and 2026 data; no chart library or JavaScript is needed.
5. Before final publication, replace the **expert quote placeholder**, remove the two workshop notices, insert the final publication date, verify the 250-word cap, and push the files to GitHub Pages.

## Folder map

```
NY16_Data_Journalism_Workshop_Dec4/
├── index.html                        main responsive story and chart
├── style.css                         all visuals / mobile styles
├── README.md                         this guide
├── ARTICLE_OUTLINE.md                short story plan and word budget
├── WORKSHOP_CHECKLIST.md             questions for December 4
├── data/
│   ├── raw/                          original uploaded NYS workbooks and primary election results
│   ├── derived/                      normalized verified enrollment and primary county CSVs
│   └── supplemental/                 other research files, NOT primary election inputs
├── research/
│   ├── notes/                        saved NY-16 research outline and media coding worksheet
│   └── boundary-references/          two reference screenshots (not GIS-accurate overlays)
└── reference/
    └── Syllabus_Fundamentals_of_Data_Journalism_Fall_2026.pdf
```

## What the article can support now

- Active Democratic enrollment within the boundaries in force for each year: Bronx share **40.7% (2020)**, **13.2% (2024)**, **13.2% (2026)**.
- Primary ballots from the Bronx portion of NY-16: **39.7% (2020)** vs. **10.5% (2024)**.
- Bowman won **83.5%** of the **two-candidate** vote within the Bronx portion of NY-16 in the **2024 Democratic primary**.
- NY-16's boundaries changed between election years. The November enrollment totals are **after** the June primaries and must not be described as election-day turnout or as direct proof of what caused the election result.

## Critical distinctions

1. **Enrollment is not turnout.** The chart uses November 1 *active registered Democrats*, not the number who voted in June.
2. **Changing geography.** The comparison uses each year's contemporaneous NY-16 boundaries, not one fixed geographic footprint. It describes representation within NY-16; it does **not** isolate the causal effect of one map, calculate racial vote dilution, or measure public opinion.
3. **Primary vs general election.** `data/raw/877_table.csv` and `data/raw/5580_table.csv` are Democratic primaries. The long file in `data/supplemental` is a **November 2024 general-election recap** and must not be used for Bowman-vs.-Latimer primary counts. `George_Latimer_votes.csv` concerns later roll calls in Congress.
4. **2022, 2024 changes.** Co-op City left the district under the 2022 map and rejoined NY-16 in 2024; the 2024 map also moved part of Wakefield out. The big enrollment change between 2020 and 2024 is **not** proof that the February 2024 map caused Bowman's loss.
5. **Polling bias and motive.** Mellman poll for DMFI PAC was commissioned by a group supporting Latimer. Its 52–35% reported lead is a survey result, not a measurement of persuaded voters.
6. **No invented quotes.** Interview a real subject expert; do not publish the placeholder.

## Files and provenance

| Local file | Role | Original source |
|---|---|---|
| `data/raw/congress_nov20(1).xlsx` | Nov. 1, 2020 NY-16 active Democratic enrollment | https://elections.ny.gov/enrollment-congressional-district-november-1-2020 |
| `data/raw/congress_nov24(1).xlsx` | Nov. 1, 2024 same measure | https://elections.ny.gov/enrollment-congressional-district-november-1-2024 |
| `data/raw/congress_nov26.xlsx` | Nov. 1, 2026 same measure | https://elections.ny.gov/enrollment-congressional-district-november-1-2026 |
| `data/raw/877_table.csv` | June 2020 NY-16 Democratic primary, district/county rows | https://results.elections.ny.gov/contest/877 |
| `data/raw/5580_table.csv` | June 2024 NY-16 Democratic primary, district/county rows | https://results.elections.ny.gov/contest/5580 |
| `data/derived/ny16_enrollment_summary.csv` | 3-year county totals and shares; transcribed from district/county rows in the uploaded workbooks | The raw workbooks above |
| `data/derived/ny16_primary_county_comparison.csv` | County-level primary results and share calculations | The two raw primary files above |

**Reproduce the enrollment calculation:** Filter the original workbook to `DISTRICT = 16`, `STATUS = Active`, `COUNTY = Bronx` and `Westchester`; select `DEM` counts. For each year calculate `Bronx DEM / (Bronx DEM + Westchester DEM) * 100`. Two county totals match each year's recorded active Democratic `District Total` in the raw source. E.g. 2024: 35,126 / (35,126 + 230,116) = 13.2430% -> 13.2%.

**Reproduce the ballot share:** For the primary files, `County / Bronx / Total Votes` divided by `Congressional District / 16 / Total Votes`. These totals include blank and scattering votes where reported; they are **not two-candidate vote share**. Two-candidate Bowman share is `Bowman / (Bowman + Engel or Latimer)` for the named county.

## Why one chart?

The syllabus requires a **hand-coded web page**, **one chart with a caption**, original dataset link, **maximum 250 words including an expert quote**, headline, subhead, byline, and dateline. Publication on GitHub is required. This prototype deliberately keeps the primary graphic simple and responsive. The bigger media/PAC analysis stays in the reporting files for workshop discussion or a future capstone.

## GitHub Pages (after workshop)

1. Create a GitHub repo (e.g. `ny16-bronx-electorate`).
2. Upload `index.html`, `style.css`, and optionally the derived CSVs / README. Do **not** need to upload the large research/reference files to publish the site.
3. In repo settings > Pages, deploy from the main branch / root. Wait for the generated URL; open it on desktop and phone.
4. Check link targets, source captions, quote accuracy, word count, accessibility and chart values before handing it in.

**State:** workshop prototype, not final/submission-ready until the expert quote and final editorial review are completed.
