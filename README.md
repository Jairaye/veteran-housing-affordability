# Veteran Housing Affordability Analysis
## Where Can Disabled Veterans Afford to Live?

An analysis of rental and homeownership affordability for disabled veterans across 4,764 U.S. county markets using HUD Fair Market Rents, VA disability compensation rates, and Zillow home value data.

**Interactive Dashboard:** [From Service to Shelter: Can VA Disability Benefits Cover the Rent?](https://public.tableau.com/views/VeteranHousingAffordabilityAnalysis_17792376347590/FromServicetoShelterCanVADisabilityBenefitsCovertheRent)

---

## Key Findings

- Veterans rated below 100% disability have effectively zero affordable rental options (0.1%–6.5% of counties)
- A 100% rating unlocks affordability in 65.7% of rental markets but only 21.0% of purchase markets
- The jump from 90% to 100% rating adds $1,533/month in benefits and unlocks 59.2 percentage points more of the U.S. rental market — the single largest affordability event in the entire rating scale
- States with zero affordable rental counties even at 100% rating: CT, DC, HI, MA, NJ, RI

![Overview Chart](output/veteran_rent_overview_v4.png)

---

## Data Sources

| Source | Dataset | Coverage |
|--------|---------|----------|
| HUD | Fair Market Rents FY2026 | 4,764 counties |
| VA | Disability Compensation Rates 2026 | 60%–100% ratings, single veteran no dependents |
| Zillow | Home Value Index (ZHVI) March 2026 | 4,175 counties |

---

## Methodology

Housing affordability is defined using the standard HUD/Census 30% threshold — a household is cost-burdened when housing costs exceed 30% of gross income. VA monthly compensation by disability rating serves as the income benchmark.

**VA Compensation Rates Used (2026, single veteran, no dependents):**

| Rating | Monthly Benefit | Affordable Rent Threshold (30%) |
|:------:|----------------:|--------------------------------:|
| 60% | $1,395.93 | $418.78 |
| 70% | $1,759.19 | $527.76 |
| 80% | $2,044.89 | $613.47 |
| 90% | $2,297.96 | $689.39 |
| 100% | $3,831.30 | $1,149.39 |

Mortgage affordability assumes VA loan terms: 0% down payment, no PMI, 30-year fixed rate at 6.8%.

---

## Project Structure

```
veteran-housing-affordability/
├── data/
│   ├── tableau_county_detail_v6.csv   # 3,177 counties × 5 rating tiers
│   └── tableau_state_summary.csv      # State-level affordability summary
├── database/
│   └── veteran_housing.db             # SQLite: counties, va_rates, rental & mortgage affordability
├── notebooks/
│   └── 01_veteran_housing_affordability.ipynb
├── output/
│   └── veteran_rent_overview_v4.png
└── README.md
```

---

## Pipeline Overview

The notebook (`01_veteran_housing_affordability.ipynb`) walks through the full analysis end to end:

1. **Load source data** — HUD FMR FY2026, VA compensation rates, Zillow ZHVI
2. **Build SQLite database** — four tables: counties, va_rates, rental_affordability, mortgage_affordability
3. **Rental affordability** — cross-join 4,764 counties × 5 rating tiers; apply 30% threshold
4. **Mortgage affordability** — VA loan payment calculation on Zillow ZHVI; 4,175-county match
5. **Export Tableau files** — county detail and state summary CSVs
6. **Overview chart** — state median rents vs. VA benefit thresholds by rating

---

## Tools

- Python (pandas, numpy, matplotlib, sqlite3)
- SQLite
- Tableau Public

---

## About the Analyst

**Joshua Adams** — Business Intelligence Analyst  
[Tableau Public](https://public.tableau.com/app/profile/joshua.adams) · [GitHub](https://github.com/Jairaye)
