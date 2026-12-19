[Leia esta análise em Português (BR)](README_PT.md)

# An Inflationary and Tax Analysis of Nominal Yield and Ex-Post Real Interest Rates in Brazil (2016-2026)

## 1. Overview
The current study is aimed at analyzing how Brazil's benchmark overnight policy interest rate (Selic), the Extended National Consumer Price Index (IPCA) and the statutory withholding income tax (IR) applied to investment returns in the country's sovereign debt market have impacted the real purchasing power of Brazilian investors in the last 10 years, from December 2016 to November 2026.


![Ex-Post Real Interest Rates in Brazil](brazil_real_interest_rates_2016_2026_en.png)

## 2. Economic Motivation
- **Money Illusion:** The nominal yield over government bonds is prone to overshadowing the actual result after maturity dates associated to an investor's principal, particularly in scenarios of elevated inflation, and specifically from an economic standpoint (as opposed to an accounting one). In such circumstances, bondholders are subject to the risk of real losses, in spite of positive and potentially substantial nominal returns. Therefore, in terms of allocation of resources, under the aforementioned conditions, it is evidenced that the real purchasing power of individual economic agents is exposed to the continuous, generalized and comprehensive price oscillations that define inflationary dynamics, which in turn cause such agents to become susceptible to the inherent phenomenon referred to as money illusion.
- **Nominal Tax Base:** Additionally, in Brazil, the modeling of post-tax yields for holding periods that exceed 720 days is governed by a regressive fixed-income tax schedule, under which the terminal marginal tax rate of 15% is applied to the nominal returns in their entirety, and thusly amounts to an underlying lack of monetary adjustment in taxation. Consequently, the effective tax burden over real gains noticeably increases amid elevations of inflationary pressure, translating into significant impact.

## 3. Data & Methodology
- **Data Sources:** Official time series from the Central Bank of Brazil (SGS), retrieving monthly Selic (`code 4390`) and monthly IPCA (`code 433`) from January 2016 to November 2026 via the `python-bcb` API. Selic is the benchmark interest rate in the country, functionally equivalent, for instance, to the U.S. Federal Funds Rate, and set by the Monetary Policy Committee (Copom) of the above-mentioned Central Bank of Brazil. IPCA is officially the Extended National Consumer Price Index, and is monthly computed by the Brazilian Institute of Geography and Statistics (IBGE).
- **Compounding & Equations:** The Selic rate and IPCA inflation are measured by compounding monthly rates over 12-month rolling windows, and the former is subsequently deflated via the Fisher equation:

1. **12-Month Rolling Compounding:**
$$R_{12m} = \left[ \prod_{k=0}^{11} (1 + r_{t-k}) \right] - 1$$

2. **Gross Ex-Post Real Rate (Fisher Equation):**
$$r_{\text{gross}} = \left( \frac{1 + i_{12m}}{1 + \pi_{12m}} \right) - 1$$

3. **Net Ex-Post Real Rate ($\tau = 15\%$ Income Tax):**
$$r_{\text{net}} = \left( \frac{1 + i_{12m}(1 - \tau)}{1 + \pi_{12m}} \right) - 1$$

*(Note: This study evaluates realized **ex-post** rates rather than forward-looking **ex-ante** market expectations.)*

## 4. Key Empirical Findings
- **Negative Real Returns (2020-2022):** Despite the nominal Selic's consistent, strictly positive nature throughout the ten-year period in question, net investor realized returns reached negative values between 2020 and 2022, as well as a minimum of **-7.07% per annum** within this almost two-year-long trend, leading to real purchasing power loss.
- **Recent Monetary Tightening (Nov/2026):** As of November 2026, 12-month compounding points to the Selic rate at **14.14%**, while the IPCA, as Brazil's official Extended National Consumer Price Index, stands at **4.82%**. The gross and net real yield rates associated, respectively, to pre-tax values and post-tax modeling, are **+8.89%** and **+6.87% per annum**.
- **Tax Impact:** The constant spread between the orange and dotted green curves reflects the tax wedge differential between the real yields before and after the application of the 15% withholding income tax, which inherently and invariably reduces these returns, a trend from which the current national macroeconomic landscape is evidently not exempt.

## 5. Repository Structure & Tech Stack
- `brazil_real_interest_rates_analysis.ipynb`: Complete Python notebook with data ingestion, modeling, and visualization.
- `juro_real_brasil_2016_2026_pt.png`: High-resolution (300 dpi) output chart.
- `brazil_real_interest_rates_2016_2026_en.png`: High-resolution (300 dpi) output chart.
- **Libraries used:** `python-bcb`, `pandas`, `numpy`, `matplotlib`, `seaborn`.
