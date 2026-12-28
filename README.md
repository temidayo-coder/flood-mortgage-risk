# When a Flood Hits, Do Mortgages Suffer?

After Hurricane Harvey, credit records showed **fewer** late mortgage payments in the counties that flooded. I checked that against records from the companies that collect the payments, and they showed the opposite: **late payments about tripled**.

![Late mortgage payments after Hurricane Harvey in credit records and in servicer records](figures/step3_two_records.png)

## Main findings

Mortgages 30 or more days late in the areas Harvey hit:

| Records | July 2017 | After Harvey |
|---|---|---|
| Credit records (CFPB) | 4.6% | **1.6%** (November 2017) |
| Servicer records (Freddie Mac sample) | 2.1% | **6.2%** (October 2017) |

- **The storm's effect was real.** Compared with Texas metro areas outside the Harvey declaration, serious late payments (90 days or more) rose by 1.4 points in the first year (95% range: 1.0 to 1.8). Before the storm, the two groups were moving together on this measure.
- **The records disagree because of how loans are reported.** In October 2017, servicers marked 64% of the late loans in the hit areas as late because of a disaster, and 49% as having paused payments. Credit records can show such loans as up to date.
- **Most of the effect was gone by June 2018.**

**Why it matters:** a risk model trained only on credit records from a disaster period could learn that floods are harmless. Disaster months should be flagged, or checked against servicer records.

*The two records cover different loans, so compare the direction of the change, not the exact rates.*

## How it works

1. **Group the counties.** FEMA's disaster records show which Texas counties were hit by Harvey, partly affected, or not in the declaration.
2. **Check the credit records.** Compare late payments before and after the storm in hit and comparison counties (difference-in-differences), then test the result against 10,000 random groups of counties.
3. **Check the servicer records.** Repeat the comparison with monthly payment data (about 7,300 of the loans were still being paid in July 2017), and look at how servicers marked the late ones.

![Texas counties used in the study](figures/step1_county_groups.png)

## Data

| Data | Source |
|---|---|
| Late mortgage payments by county, from credit records | [CFPB Mortgage Performance Trends](https://www.consumerfinance.gov/data-research/mortgage-performance-trends/download-the-data/) |
| Monthly payment status of individual loans, from servicers | [Freddie Mac Single-Family Loan-Level Dataset](https://www.freddiemac.com/research/datasets/sf-loanlevel-dataset), sample files |
| Counties in the Harvey disaster declaration | [OpenFEMA](https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2) |
| County boundaries | [U.S. Census Bureau](https://www.census.gov/geographies/mapping-files/time-series/geo/cartographic-boundary.html) |

No data is stored here. Freddie Mac's terms do not allow its loan files to be shared, so this project shows only totals for groups of loans.

## Run it yourself

You need [Anaconda or Miniconda](https://www.anaconda.com/download).

```
conda env create -f environment.yml
conda activate flood-mortgage
jupyter lab
```

1. Create a free [Freddie Mac](https://www.freddiemac.com/research/datasets/sf-loanlevel-dataset) account and download the **sample files** for 1999 to 2017.
2. Put the zip files in `data/freddie`. Do not unzip them.
3. Open `Flood_Mortgage_Risk.ipynb` and choose **Run > Run All Cells**. The rest of the data downloads by itself.

The first run reads all the loan files and takes several minutes. Later runs are fast.

## Limits

- One storm in one state. Other disasters may look different.
- CFPB publishes only counties with enough loans, so small coastal counties near the landfall are missing.
- FEMA records show which counties were affected, not which homes flooded.
- The Freddie Mac files hold only loans that Freddie Mac bought. The rates describe its sample files, not all mortgages.
- Loans 30 to 89 days late were already rising a little faster in the hit areas before the storm, so part of that increase may not be due to Harvey.

## Related work

Researchers at [Fannie Mae and the Wharton Risk Center](https://www.fanniemae.com/research-and-insights/publications/flood-damage-mortgage-credit-risk-hurricane-harvey) studied Harvey using home inspections and loan records. The [Chicago Fed](https://www.chicagofed.org/publications/chicago-fed-letter/2019/415) and the [CFPB](https://files.consumerfinance.gov/f/documents/bcfp_quarterly-consumer-credit-trends_report_2018-11_natural-disaster-reporting.pdf) also described the gap in credit reporting. This project shows it with data anyone can get.

## Author

**Temidayo Popoola**, climate risk scientist and meteorologist, PhD candidate at Texas Tech University<br>
[Website](https://temidayo-coder.github.io) | [LinkedIn](https://www.linkedin.com/in/popoola-temidayo-israel) | [ORCID](https://orcid.org/0000-0001-5487-5580)
