# Retirement Portfolio Simulator

A Python notebook that projects a household's retirement savings year by year. It combines investment growth with Social Security benefits estimated from each person's actual earnings history, using the Social Security Administration's benefit formula.

Final project for Computing for Engineers (ENGR 2221), Columbus State University, Fall 2025.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DomLaBomb/retirement-portfolio-simulator/blob/main/code/Retirement_Calculator.ipynb)

Click the button to run it in your browser. Nothing to install; it loads fictional sample data automatically.

**Demo:** entering inputs, running the simulation, and viewing the projected fund (sample data).


https://github.com/user-attachments/assets/d66d9376-3cd7-4b0a-92ea-4f5496f43cc7



## What It Does

1. **Estimates Social Security benefits** for you and, if filing jointly, your spouse, from each person's earnings history.
2. **Projects the portfolio** each year from the starting balance, monthly contributions, and expected return.
3. **Draws down the portfolio in retirement** to cover your target income, after Social Security, with the target rising each year with inflation.
4. **Reports the result:** whether the money lasts until the chosen end year, and how much is left in both future and today's dollars.

### Inputs

Filing status, starting balance, monthly contribution, expected annual return, expected inflation, current year, desired retirement date, target annual retirement income, birth date, earliest earning year, and the year the plan should last until. Spouse inputs are included when filing jointly.

## How the Social Security Estimate Works

The notebook follows the SSA's benefit calculation:

1. **Cap each year's earnings** at that year's taxable maximum.
2. **Index earnings for wage growth** using the national Average Wage Index (AWI), indexed to the year the person turns 60 (two years before first eligibility at 62):

$$E_y^{\text{indexed}} = \min(E_y,\ \text{max}_y) \times \frac{\text{AWI}_{\text{index year}}}{\text{AWI}_y}$$

3. **Average the highest 35 years** to get the Average Indexed Monthly Earnings:

$$\text{AIME} = \left\lfloor \frac{\sum_{\text{top 35}} E^{\text{indexed}}}{420} \right\rfloor$$

4. **Apply the bend-point formula** to get the base monthly benefit, where $b_1$ and $b_2$ are the bend points for the year of eligibility:

$$\text{PIA} = 0.90\,\min(\text{AIME}, b_1) + 0.32\,\big[\min(\text{AIME}, b_2) - b_1\big]^+ + 0.15\,\big[\text{AIME} - b_2\big]^+$$

5. **Adjust for claiming age** relative to full retirement age (which depends on birth year), reducing benefits for early claiming and increasing them for delayed claiming.
6. **Apply cost-of-living adjustments (COLA)** for each year after eligibility.

### Purchasing power

Future balances are also shown in today's dollars:

$$F_t^{\text{today}} = \frac{F_t}{(1 + i)^t}$$

where $F_t$ is the balance $t$ years from now and $i$ is expected inflation.

## Using Your Own Data

The notebook runs on fictional sample earnings by default. To use real earnings histories:

1. Download your earnings record from your [my Social Security](https://www.ssa.gov/myaccount/) account.
2. Save it as a one-column CSV with the header `Earnings`, one row per year, starting with your earliest earning year.
3. In the notebook, set `USE_SAMPLE_DATA = False` and run it. It will ask you to upload the file (and your spouse's, if filing jointly).

When run in Colab, uploaded files stay in your session and are not saved to this repository.

## Repository Contents

| Path | Contents |
|---|---|
| [`code/Retirement_Calculator.ipynb`](code/Retirement_Calculator.ipynb) | The simulator |
| `code/SSearnings1.csv`, `code/SSearnings2.csv` | Fictional sample earnings histories |
| `code/SS.csv`, `code/SS2.csv` | SSA reference tables (Average Wage Index, taxable maximums, bend points, COLAs) plus calculation columns the notebook fills in |
| `code/mirror.csv` | Year-by-year portfolio projection written by the notebook |
| `docs/presentation.pdf` | Project presentation |

Built with Python, Pandas, NumPy, Matplotlib, and ipywidgets.

## Disclaimer

This is a student project for learning purposes, not financial advice. Its projections assume a constant return and inflation rate and simplify many real-world factors.

## Contact

Dominic Ballacchino · Aerospace Engineering, Georgia Institute of Technology · [LinkedIn](https://www.linkedin.com/in/dominic-ballacchino)
