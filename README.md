# Life-Insurance-Mortality-Pricing-Reserving-Analysis

## Project Overview

This project explores the actuarial principles and practical calculations of individual term life insurance using Irish mortality data.

Using mortality data from the Human Mortality Database (HMD) for Ireland (2022), I am developing a Python-based actuarial analysis covering mortality investigation, life table construction and validation, term life insurance pricing, synthetic portfolio analysis and prospective reserving.

The project aims to apply actuarial concepts to practical life insurance calculations, connecting theoretical knowledge with the modelling of insurance premiums and liabilities.

**Project status**: Core mortality, life table and pricing analysis completed. Portfolio analysis and reserving work completed to an initial stage, with final review and documentation ongoing.

## Project Objectives

- Analyse mortality patterns by age and sex.
- Construct and validate actuarial life table calculations.
- Apply mortality assumptions to a synthetic term life insurance portfolio.
- Calculate survival probabilities and expected death benefits.
- Derive annual net premiums using the equivalence principle.
- Calculate prospective policy reserves and analyse portfolio liabilities.
- Present findings through Python visualisations and Power BI.

## Data Sources

Human Mortality Database [(HMD)](https://www.mortality.org/Home/Index)

Country: Ireland

Data year: 2022

- Mortality rates and life table information
- Female and male mortality experience

Synthetic Insurance Portfolio

- A synthetic portfolio of 1,000 term life insurance policies was created for pricing and reserving exercises.
- The portfolio includes policy characteristics such as age at entry, sex, policy term and sum assured.

## Project Methodology

### Phase 1 – Mortality Analysis

- Explore Irish mortality data.
- Compare mortality rates between males and females.
- Investigate age-specific mortality patterns and life expectancy.

### Phase 2 – Life Table Construction & Validation

- Examine female and male life tables.
- Reconstruct mortality and survival calculations.
- Validate key actuarial functions, including qx, lx, dx, Lx, Tx and ex.

### Phase 3 – Term Life Insurance Pricing

- Generate a synthetic insurance portfolio.

- Apply age- and sex-specific mortality assumptions.
- Calculate annual death probabilities and survival probabilities.
- Calculate expected present values of benefits and premium annuities.
- Derive annual net premiums using the equivalence principle.
- Analyse premium differences by sex and policy term.

### Phase 4 – Life Insurance Reserving

- Project future claims and premium cash flows.
- Calculate prospective policy-level reserves.
- Analyse reserve development over policy duration.
- Aggregate and validate portfolio-level reserves.

## Tools & Technologies

- Python

  - Pandas and NumPy: data processing
  - Matplotlib: visualization
  - Jupyter Notebook: script

- Excel

- Power BI

**Important Notes**

This is an educational actuarial modelling project using historical mortality data and a synthetic insurance portfolio. The pricing and reserving calculations are based on simplified assumptions and are not intended to represent actual commercial insurance products or regulatory valuation results.

## Project Structure

*Repository structure will be updated as the project develops.*
```
life-insurance-project/
│
├── data/
├── python/
│   ├── 01_mortality_analysis.ipynb
│   ├── 02_life_table.ipynb
│   ├── 03_term_life_pricing.ipynb
│   └── 04_life_portfolio_analysis.ipynb
│   └── 05_life_insurance_reserving.ipynb
│
├── visualisations/
│
└── README.md
```
























