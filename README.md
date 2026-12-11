# Who Bears the Cost? Trends and Patient Impact of Healthcare Data Breaches in the United States

DATA 512 Final Project, Dae Hyun Lee

**Start here:** [`final_report.ipynb`](final_report.ipynb) (PDF: [`final_report.pdf`](final_report.pdf)) is the full
written report with all analysis code. [`01_data_cleaning.ipynb`](01_data_cleaning.ipynb) (PDF:
[`01_data_cleaning.pdf`](01_data_cleaning.pdf)) is the helper notebook that prepares the data.

## Abstract

Since 2009, U.S. healthcare organizations have had to report every breach of protected health information affecting
500 or more people to HHS, which publishes the reports. Using the complete public record as of 2026-12-07 (8,119
reports, about 1.1 billion notifications) and Census population estimates, this project examines how breaches have
changed, how they happen, the role of third-party vendors (business associates), and state differences. Reported
breaches grew about 11% per year from 2010 to 2025 (negative binomial rate ratio 1.11, 95% CI 1.10-1.13). Hacking
rose from 4% to 81% of reports while theft and loss nearly disappeared. Exposure is extremely concentrated: the
largest 1% of breaches account for 65% of notifications (Gini 0.94). Business associates file 15% of reports but
account for about half of the people affected, yet a typical vendor-involved report is not larger than a comparable
one, so vendor risk lives in rare mega-breaches. After adjusting for population and chance, most states do not
differ. Patients bear the cost mostly through a few giant breaches at organizations they had no part in choosing, and
counting breaches understates that risk.

This project analyzes every healthcare data breach affecting 500 or more people that HIPAA-covered entities reported
to the U.S. Department of Health and Human Services (HHS) from October 2009 to the snapshot date. It asks how often
breaches happen and how large they are, how they happen, what role third-party vendors (business associates) play,
and whether reported breach rates differ across states once population is taken into account.

Results are framed around patient exposure, not organizational blame: organizations are not named or ranked.

## Research questions

| RQ | Question | Hypothesis |
|---|---|---|
| RQ1 | How have the annual number of breaches and individuals affected changed, 2010 to 2025? | H1: the annual breach count has increased |
| RQ2 | Which breach types, locations, and entity types account for most breaches and most individuals? Has the mix shifted? | H2a: hacking share up, theft and loss down. H2b: the largest 1% of breaches hold more than half of all individuals affected |
| RQ3 | What share of breaches involve a business associate, and are those breaches larger? | H3: BA involvement is associated with larger breaches, net of breach type, location, entity type, and year |
| RQ4 | After normalizing by population, do breach rates differ across states? | Exploratory, no directional hypothesis |

## Repository layout

```
Final Project/
├── README.md
├── requirements.txt
├── LICENSE                       MIT license for the code
├── final_report.ipynb / .pdf     MAIN REPORT: written report + all analysis code (RQ1 to RQ4)
├── 01_data_cleaning.ipynb / .pdf helper: raw files -> Data/processed/
├── 02_eda.ipynb                  supplementary: exploratory analysis (superseded by final_report)
├── 03_research_questions.ipynb   supplementary: first version of the RQ analysis (superseded by final_report)
├── output/
│   ├── figures/                  every figure in the report, as PNG (written by final_report)
│   └── tables/                   hypothesis summary, RQ3 models, RQ4 state rates (written by final_report)
├── presentation/                 lightning-talk slides (PPTX and PDF)
└── Data/
    ├── under_investigation_2026-12-07.csv   raw, unmodified
    ├── archive_2026-12-07.csv               raw, unmodified
    ├── sc-est2020int-alldata6.csv           raw, unmodified
    ├── NST-EST2025-ALLDATA.csv              raw, unmodified
    └── processed/
        ├── breaches_clean.csv               one row per breach (written by notebook 01)
        └── state_population.csv             state x year, 2010 to 2025 (written by notebook 01)
```

## Data sources

**Snapshot date: 2026-12-07.** Both OCR tables were exported on this date. Breach counts, especially for recent and
large incidents, are revised after filing, so results describe the data as of this date.

| File | Source | Content | License |
|---|---|---|---|
| `under_investigation_2026-12-07.csv` | [HHS OCR Breach Portal](https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf), "Under Investigation" tab, CSV export | 681 open breach reports from roughly the last 24 months | U.S. government work, public domain (17 U.S.C. §105) |
| `archive_2026-12-07.csv` | Same portal, "Archive" tab, CSV export | 7,442 resolved breach reports since October 2009, with narrative descriptions | Public domain |
| `sc-est2020int-alldata6.csv` | [Census Bureau, Vintage 2020 intercensal state estimates](https://www2.census.gov/programs-surveys/popest/datasets/2010-2020/intercensal/state/asrh/) | State population by sex, Hispanic origin, race, and age, 2010 to 2020 | Public domain |
| `NST-EST2025-ALLDATA.csv` | [Census Bureau, Vintage 2025 state totals](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/state/totals/) | State population totals, 2020 to 2025 | Public domain |

Each breach record contains: entity name, state, covered entity type, individuals affected, breach submission date,
type of breach, location of breached information, whether a business associate was present, and (archive only) a
narrative description.

### Getting the data again

The OCR portal is an interactive web app with no stable download URL. To re-export:

1. Open the portal, choose **View HIPAA Breach Reports**.
2. On the **Under Investigation** tab, click the CSV export icon. Switch to the **Archive** tab and click it again.
3. Save the files as `Data/under_investigation_<date>.csv` and `Data/archive_<date>.csv`, then update `SNAPSHOT` at the top of each notebook.

A new export will not exactly reproduce these results, because OCR adds cases, moves cases from Under Investigation
to Archive, and revises counts. The committed 2026-12-07 files are the basis for every number reported here.

The Census files can be downloaded directly from the links above.

## How to reproduce

Requires Python 3.11.

```bash
python3 -m venv .venv
```

```bash
.venv/bin/pip install -r requirements.txt
```

Then run the helper and the report, in this order, with the `.venv` kernel:

```bash
.venv/bin/jupyter nbconvert --to notebook --execute --inplace 01_data_cleaning.ipynb final_report.ipynb
```

The helper must run first, because the report reads from `Data/processed/`. All figures in the report are static
matplotlib images (the state maps are tile-grid maps), so they render in the PDF and on GitHub. The supplementary
notebooks 02 and 03 also read `Data/processed/`; 03 uses interactive Plotly maps that may not render on GitHub.

The PDFs were made by exporting each notebook to HTML (`jupyter nbconvert --to html`) and printing it with headless
Chromium.

## Cleaning decisions

All of these are implemented and printed in `01_data_cleaning.ipynb`.

1. **Header repair.** The portal's CSV export writes two broken header names (`javax.faces.component.UIPanel@...`).
   Columns are renamed by position; the broken ones are *Name of Covered Entity* and *Business Associate Present*.
2. **Stacking.** The two OCR tables are stacked with a `source_table` flag (8,123 rows).
3. **Descriptions.** Whitespace in narrative descriptions is collapsed to single spaces, because one record contained a
   carriage return and trailing backslash that broke CSV round-trips.
4. **Duplicates.** 4 rows identical to another row in every reported field are dropped (8,119 rows remain).
   130 rows share a normalized name, state, and submission date with another row. On inspection these are mostly one
   vendor filing separate reports with different counts, types, or locations, so they are kept and flagged as
   `possible_duplicate`.
5. **Study window.** Year-level trend models use submission years 2010 to 2025 (`in_trend_window`). 2009 starts in
   October and 2026 is incomplete, so both appear in descriptive output only.
6. **Multi-valued fields.** Breach type and location can list several values. Each value becomes a 0/1 indicator
   (`type_*`, `loc_*`). `breach_type_main` and `location_main` hold the single value, or `Multiple` when several are listed.
7. **Business associate involvement.** `ba_involved = 1` if the entity type is Business Associate or the Business
   Associate Present flag is Yes, matching Ignatovski (2026).
8. **Missing values.** Blank entity type (5 rows) becomes `Unknown`. Blank state (23 rows, mostly U.S. territories) is
   left blank. One record has no individuals count; it counts as a breach but drops out of size analyses.
9. **Placeholder counts.** 213 records report exactly 500 or 501 individuals and are flagged `placeholder_count`.
   Their share rises from 1% to 3% before 2025 to 5.4% in 2025 and 10.2% in 2026, consistent with recent filings that
   have not yet been revised. Key analyses are rerun without them.
10. **Outcome transform.** Individuals affected ranges from 500 to 192.7 million, so models use `log10_individuals`.
11. **Entity names** are normalized (lowercase, no punctuation or corporate suffixes) only to detect duplicates. They are
    never used to rank organizations.
12. **Population.** 2010 to 2019 state totals are built from the intercensal file by keeping `SEX == 0` and
    `ORIGIN == 0` and summing over race and age. (`alldata5` was rejected because its "alone or in combination" race
    groups double count people.) 2020 to 2025 come from the Vintage 2025 file (`SUMLEV == 40`). RQ4 covers the 50
    states and DC; Puerto Rico is excluded because the intercensal file does not include it.

## Methods

| RQ | Main method | Robustness |
|---|---|---|
| RQ1 | Poisson regression of annual counts on year; negative binomial when overdispersed (it was: dispersion 7.5) | Mann-Kendall trend test; period comparison 2010-2013, 2014-2019, 2020-2025 |
| RQ2 | Stacked shares by type and location, weighted by breaches and by individuals; logistic regression of hacking (and of theft or loss) on year; Lorenz curve, Gini, top 1% share, CCDF | Excluding placeholders; excluding the single largest breach |
| RQ3 | Chi-square tests with Cramér's V; OLS of log10(individuals) on BA involvement with type, location, entity type, and year fixed effects, HC3 standard errors | Median regression; excluding the 10 largest breaches; excluding placeholders; model without entity-type control |
| RQ4 | Breaches per million resident-years, pooled 2010 to 2025; tile-grid map; funnel plot with 95% and 99.8% Poisson limits | Excluding BA-involved breaches and breaches over 1 million individuals |

Figures use the Okabe-Ito colorblind-safe palette, label log axes, and carry the snapshot date in their captions.

## Main findings (snapshot 2026-12-07)

- **H1 supported.** Reported breaches grew about 11% per year (negative binomial rate ratio 1.112, 95% CI 1.098 to
  1.126), from about 220 a year in 2010 to 2013 to about 730 a year in 2020 to 2025.
- **H2a supported.** Hacking/IT incidents went from 4% of breaches in 2010 to 81% in 2025 (odds ratio 1.38 per year),
  while theft or loss fell from 76% to 1%.
- **H2b supported.** The largest 1% of breaches account for 65% of all individuals affected (57% without Change
  Healthcare); Gini coefficient 0.94.
- **H3 not supported per report.** Unadjusted, BA-involved breaches are slightly larger at the median (4,479 vs 3,855).
  The gap disappears after controlling for breach type, location, and year (0.92x, not significant), and turns negative
  when entity type is also controlled (0.56x). A likely reason is fragmented reporting: one vendor breach can generate
  many smaller reports, one per client. Business associates still matter for patient exposure: reports filed by
  business associates are 15% of breaches but about half of all individuals affected, driven by a few very large incidents.
- **RQ4 (exploratory).** The national rate is 1.41 breaches per million resident-years. Nine states fall outside the
  99.8% funnel limits; five (CA, CT, LA, SC, VA) remain outside after removing BA-involved and very large breaches.
  Individuals affected per resident mostly reflects where large national organizations are headquartered.

## Limitations

- **Only breaches of 500+ people** are listed, and only those that were detected and reported. Smaller and undetected
  breaches are missing.
- **"Individuals affected" counts people notified,** not confirmed harm, and the same person can be counted in many
  breaches. Totals are notifications, not unique people.
- **Self-reported and revised counts.** Counts for large, recent incidents can change by orders of magnitude after
  filing (Change Healthcare went from 500 to 192.7 million). 2025 and 2026 should be treated as provisional.
- **Submission date is not breach date.** Trends describe when breaches were reported.
- **State means the reporting organization's location,** not where affected patients live. RQ4 results describe where
  breached organizations are located and do not show that residents of a state were more exposed.
- **Possible double filings.** Some incidents are filed more than once (for example, one organization filed the same
  incident as both a Health Plan and a Healthcare Provider). These are kept to stay faithful to the source.
- **Ransomware mentions** come from a keyword search of narrative descriptions, which exist only for resolved cases,
  so recent years are undercounted.

## Ethical considerations

The data contains no patient-level records, so there is no re-identification risk. Every reporting organization is
named in the source, and many are small clinics that were themselves victims of crime. This project reports aggregate
patterns only and does not single out or rank organizations.

## License

Code: [MIT License](LICENSE) ([license text](https://opensource.org/license/mit)). Data: the OCR breach list and Census
population estimates are works of the U.S. federal government and not subject to copyright in the United States
([17 U.S.C. §105](https://www.law.cornell.edu/uscode/text/17/105)). The raw files are redistributed here unmodified,
with attribution.

## Resources

**Data providers and terms**
- HHS OCR Breach Portal (data source): https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf
- HHS website disclaimers (terms for the portal): https://www.hhs.gov/digital/policies/disclaimers/index.html
- HHS Breach Notification Rule (what must be reported, and the 500-person threshold): https://www.hhs.gov/hipaa/for-professionals/breach-notification/index.html
- U.S. Census Bureau, State Intercensal Population Estimates 2010-2020 (documentation page): https://www.census.gov/data/datasets/time-series/demo/popest/intercensal-2010-2020-state-detail.html
- U.S. Census Bureau, State Population Totals 2020-2025, Vintage 2025 (documentation page): https://www.census.gov/data/tables/time-series/demo/popest/2020s-state-total.html
- Census Bureau terms of service: https://www.census.gov/data/developers/about/terms-of-service.html

**License deeds**
- 17 U.S.C. §105 (U.S. government works): https://www.law.cornell.edu/uscode/text/17/105
- MIT License: https://opensource.org/license/mit

**Software documentation**
- pandas: https://pandas.pydata.org/docs/
- statsmodels: https://www.statsmodels.org/stable/index.html
- SciPy: https://docs.scipy.org/doc/scipy/
- matplotlib: https://matplotlib.org/stable/
- pymannkendall: https://pypi.org/project/pymannkendall/

The OCR portal has no public API; the data was obtained through its CSV export button (see "Getting the data again"). 

## References

1. McCoy TH Jr, Perlis RH. Temporal trends and characteristics of reportable health data breaches, 2010-2017. *JAMA*. 2018;320(12):1282-1284. https://doi.org/10.1001/jama.2018.9222
2. Jiang JX, Bai G. Evaluation of causes of protected health information breaches. *JAMA Intern Med*. 2019;179(2):265-267. https://doi.org/10.1001/jamainternmed.2018.5295
3. Neprash HT, McGlave CC, Cross DA, et al. Trends in ransomware attacks on US hospitals, clinics, and other health care delivery organizations, 2016-2021. *JAMA Health Forum*. 2022;3(12):e224873. https://doi.org/10.1001/jamahealthforum.2022.4873
4. Jiang JX, Ross JS, Bai G. Ransomware attacks and data breaches in US health care systems. *JAMA Netw Open*. 2025;8(5):e2510180. https://pmc.ncbi.nlm.nih.gov/articles/PMC12079295
5. Ignatovski M. Business associates' involvement in US health care data breaches: longitudinal analysis. *JMIR Med Inform*. 2026;14:e93588. https://medinform.jmir.org/2026/1/e93588
6. Dolezel D, Kruse CS, Pradhan R. Cybersecurity in healthcare: ensuring patient safety and data privacy. *J Multidiscip Healthc*. 2026;19. https://www.dovepress.com/cybersecurity-in-healthcare-ensuring-patient-safety-and-data-privacy-peer-reviewed-fulltext-article-JMDH
7. Kanter GP, Rekowski JR, Kannarkat JT. Lessons from the Change Healthcare ransomware attack. *JAMA Health Forum*. 2024;5(9):e242764.
8. HIPAA Journal. Healthcare data breach statistics (updated for 2026). https://www.hipaajournal.com/healthcare-data-breach-statistics/
9. Rosanes M. Vendors caused most of June's biggest health data breaches. *Insurance Business*. 2026. https://www.insurancebusinessmag.com/us/news/benefits/vendors-caused-most-of-junes-biggest-health-data-breaches-589010.aspx
10. Maryland Health Care Commission. Health care data breaches: an assessment of breach trends in Maryland and the nation, 2010-2019. 2020. https://mhcc.maryland.gov/sites/default/files/pdfs/Ag6a_Breach_Information_Report.pdf
11. HIPAA Journal. Change Healthcare responding to cyberattack (updated August 6, 2025). https://www.hipaajournal.com/change-healthcare-responding-to-cyberattack/
