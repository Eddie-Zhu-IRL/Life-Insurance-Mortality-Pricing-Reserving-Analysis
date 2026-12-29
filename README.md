# Life-Insurance-Mortality-Pricing-Reserving-Analysis

## 1. Project Overview

This project explores the actuarial principles and practical calculations of individual term life insurance using Irish mortality data.

Using mortality data from the Human Mortality Database (HMD) for Ireland (2022), I am developing a Python-based actuarial analysis covering mortality investigation, life table construction and validation, term life insurance pricing, synthetic portfolio analysis and prospective reserving.

The project applies actuarial concepts to practical life insurance calculations, connecting theoretical knowledge with the modelling of insurance premiums and liabilities.

**Project status**: Core mortality analysis, life table construction and validation, term life pricing, synthetic portfolio analysis and prospective reserving have been completed. The project demonstrates an end-to-end educational actuarial modelling workflow using Irish mortality data and a synthetic life insurance portfolio.

## 2. Project Objectives

- Analyze Irish mortality patterns by age and sex.
- Construct and validate actuarial life table calculations.
- Calculate age-specific survival and death probabilities.
- Apply mortality assumptions to a synthetic term life insurance portfolio.
- Derive annual net premium using the equivalence principle.
- Calculate prospective policy reserves.
- Analyze premium and reserve development across a portfolio.
- Present findings through Python visualisations.

## 3. Data Sources

Human Mortality Database [(HMD)](https://www.mortality.org/Home/Index)

Country: Ireland

Data year: 2022

- Mortality rates and life table information
- Female and male mortality experience

Synthetic Insurance Portfolio

- A synthetic portfolio of 1,000 individual term life insurance policies was generated for pricing and reserving exercises.
- The portfolio includes policy characteristics such as age at entry, sex, policy term and sum assured.

*The portfolio is illustrative and does not represent actual policyholder or insurer data.*

## 4. Project Methodology

### Phase 1 – Mortality Analysis

- Explore Irish mortality data.
- Examine age-specific mortality patterns.
- Compare mortality rates between males and females.
- Investigate age-specific mortality trends and life expectancy.

### Phase 2 – Life Table Construction & Validation

- Examine female and male life tables.
- Reconstruct key actuarial life table calculations.
- Validate key actuarial functions, including
  - q_x: Probability of death between ages x and x+1
  - l_x: Number of survivors at exact age x, assuming l(0) = 100,000
  - d_x: Number of deaths between ages x and x+1
  - L_x: Number of person-years lived between ages x and x+1
  - T_x: Number of person-years remaining after exact age x
  - e_x: Life expectancy at exact age x (in years)

### Phase 3 – Term Life Insurance Pricing

- Establish pricing assumptions for individual term life insurance.
- Calculate annual death probabilities and survival probabilities.
- Calculate expected present values of future death benefits and future premium annuities.
- Derive annual net premium using the equivalence principle.
- Examine premium differences by age, sex, policy term and interest rate.

### Phase 4 – Synthetic Portfolio Analysis

- Generate a synthetic insurance portfolio of 1,000 term life insurance policies.
- Apply age- and sex-specific mortality assumptions.
- Calculate annual net premium at policy level.
- Analyse premium differences by sex and policy term.

### Phase 5 – Life Insurance Reserving

- Project future claims and premium cash flows.
- Calculate expected present values of future death benefits.
- Calculate expected present values of future premium.
- Calculate prospective policy-level reserves.
- Analyse reserve development over policy duration.
- Aggregate and validate portfolio-level reserves.
- Perform validation checks on the reserve calculations.

## 5. Preliminary Results

The following results are based on the current modelling assumptions and completed calculations.

**Term Life Insurance Pricing Example**

For a 20-year term life insurance policy with:

- Entry age: 40
- Sum assured: €100,000
- Annual interest rate: 3%
- Death benefit payable at the end of the year of death
- Annual premium payable in advance

The calculated annual net premiums are:

| | Female | Male |
| :--- | ---: | ---: |
| Net Single Premium | €2,548.72 | €3,965.27 |
| Annual Net Premium | €168.17 | €263.22 |

*These are illustrative annual net premium calculated using the equivalence principle, without allowances for expenses, profit margins or other commercial pricing adjustments.*

**Portfolio Analysis**

Parameters used at synthetic data generation:

- Portfolio size: 1,000 synthetic policies.
- Entry ages: 25–65.
- Policy terms: 10, 15, 20, 25 and 30 years.
- Sum assured: €50,000–€500,000.

Individual policy premiums are calculated using the relevant sex-specific mortality rates at each attained age.

**Reserving Analysis**

Prospective reserves have been calculated at policy level using the difference between the present value of future benefits and the present value of future premiums.

$$
\text{Prospective Reserve} = \text{EPV of Future Benefits} - \text{EPV of Future Premiums}
$$

The calculations reflect the remaining policy term, attained age, mortality assumptions and future premium payments at each valuation duration.

Portfolio-level results are used to examine how expected reserves develop over the duration of the policies.

## 6. Tools & Technologies

- Python

  - Pandas and NumPy: Data manipulation and actuarial calculations
  - Matplotlib: Data visualization
  - Jupyter Notebook: Analysis and documentation
  - Seaborn: Visualization

**Important Notes**

This is an educational actuarial modelling project using historical mortality data and a synthetic insurance portfolio. The pricing and reserving calculations are based on simplified assumptions and are not intended to represent actual commercial insurance products or regulatory valuation results.

## 7. Project Structure

Current repository structure

```
life-insurance-project/
│
├── data/
├── python/
│   ├── 01_mortality_analysis.ipynb
│   ├── 02_life_table.ipynb
│   ├── 03_term_life_pricing.ipynb
│   ├── 04_life_portfolio_analysis.ipynb
│   └── 05_life_insurance_reserving.ipynb
│
├── visualizations/
│
└── README.md
```

## 8. Assumptions & Limitations

This is an educational actuarial modelling project based on historical Irish mortality data and a synthetic insurance portfolio.

The pricing and reserving calculations use simplified assumptions, including:

- Historical 2022 mortality rates as the basis for mortality assumptions.
- Deterministic mortality and interest rate assumptions.
- A fixed annual interest rate of 3% in the main pricing and reserving examples.
- Simplified individual term life insurance cash flows.
- No allowance for expenses, commissions, profit margins, policy lapses, reinsurance or capital requirements.

The results are intended to demonstrate actuarial methodologies and are not representative of actual commercial insurance pricing or regulatory valuation results.

## 9. Future Development

Planned improvements include:

- Final review and documentation of portfolio-level reserving results.
- Refine the interpretation of portfolio-level pricing and reserving results.
- Improved visualisations of premium and reserve development.
- Power BI portfolio dashboard.
- Identify potential extensions to the assumptions and modelling approach.




















