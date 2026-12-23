# DFW Rental Underwriting Model: Single-Family Rental Screen & 10-Year Pro Forma

A screen-then-underwrite study of the Dallas–Fort Worth single-family rental market, built in Excel and Power Query. The model ranks DFW ZIP codes on rental economics, then underwrites my selected ZIP, **76110 (Fort Worth)**, over a full 10-year hold. The question it answers is whether buying a rental at today's prices with a 7% mortgage earns a return. The workbook is dynamic: pick any screened ZIP from a dropdown and the whole model updates, and one refresh pulls Zillow's latest month.

**[View the project website →](https://ajaaypatil0108.github.io/dfw-rental-underwriting/)**  ·  [Read the case study (PDF, June 2026 data)](DFW_Rental_Underwriting_Model.pdf)  ·  [Download the workbook (Excel)](DFW_Rental_Underwriting_Model.xlsx)

Ajay Patil · MS Finance, The University of Texas at Dallas · Data: Zillow ZHVI & ZORI (November 2026)

## Key findings

**Verdict: pass at 7%.** Even my pick from the screen doesn't clear the bar.

| Metric | Result |
|---|---|
| Entry cap rate | **4.5%** |
| Levered IRR (10-yr) | **3.3%** |
| Unlevered IRR (10-yr) | **5.7%** |
| Equity multiple (shortfalls counted as equity) | **1.35x** |
| Cash-on-cash, Year 1 | **–5.3%** |
| DSCR, Year 1 → Year 10 | **0.75 → 0.98** |
| Year-1 cash flow | **–$3,056** |
| Breakeven rent (Year-1 cash flow = 0) | **~$2,052/mo** vs. $1,723 actual (~19% gap) |

1. **Negative leverage.** The asset yields about 4.5% unlevered, but the debt costs 7%, so borrowing lowers the return. The levered IRR (3.3%) comes in below the unlevered IRR (5.7%).
2. **The mortgage is never covered.** DSCR stays below 1.0 for all ten years, and cash flow is negative every year.
3. **Property tax drives the gap.** At the 2.23% non-homestead rate, Year-1 tax is $4,625. That is about 49% of NOI, and it is the biggest single reason a 10.0% gross yield becomes a 4.5% cap rate.
4. **What would have to change.** To reach an 8% levered IRR, the price would need to fall to about $191K (–8%) at a 7% mortgage, about $197K (–5%) at 6%, or about $204K (–2%) at 5%.

## What's in this repository

| File | Description |
|---|---|
| [`DFW_Rental_Underwriting_Model.xlsx`](DFW_Rental_Underwriting_Model.xlsx) | The full workbook: ZIP screen, ZIP selector, assumptions, sensitivity tables, 360-month amortization, 10-year pro forma, and the Zillow data |
| [`DFW_Rental_Underwriting_Model.pdf`](DFW_Rental_Underwriting_Model.pdf) | 11-page case study deck covering the screen, the pro forma, charts, sensitivities, and the verdict (based on the June 2026 data) |
| [`docs/`](docs/) | Source for the project website (GitHub Pages) |

**Workbook sheets**

| Sheet | Purpose |
|---|---|
| `Screen` | Ranks every DFW ZIP on gross yield (70%) and 3-year rent CAGR (30%) |
| `Assumptions` | Named inputs, the ZIP selector, and two live Data Tables: exit cap × rent growth, and price change × mortgage rate |
| `Amortization` | 360-month loan schedule that pays down to $0 |
| `ProForma` | 10-year income, expenses, NOI, debt service, cash flow, exit, IRR, DSCR |
| `ZORI Data`, `ZHVI Data` | Zillow rent and home-value series for the DFW metro, loaded and unpivoted with Power Query |

## How the model works

1. **ETL.** Power Query loads Zillow's national ZHVI (home value) and ZORI (rent) CSVs straight from Zillow's website, filters them to the Dallas–Fort Worth–Arlington metro, and unpivots the wide monthly columns into a long table (ZIP · City · County · Date · Value). New months are picked up automatically.
2. **Screen.** In the November 2026 data, 256 ZIPs have home values and 214 have rents. 210 have both, and 166 have the 3-year rent history needed to rank them. The composite score weights gross yield 70% and 3-year rent CAGR 30%. The rank formulas use structured table references, so they adjust when a refresh changes the number of ZIPs.
3. **Deliberate override.** When I first ran the screen on June 2026 data, the top three ZIPs (South Dallas and Lancaster, 10–12% "yields") showed a pattern that can signal risks the data can't see, so I selected 76110, then rank #4. On the November 2026 refresh, four of the top five are still South Dallas and Lancaster ZIPs, and 76110 ranks #11: its yield rose to 10.0% as its home value dipped, but its 3-year rent CAGR fell from 6.2% (June 2026 data) to 1.9%. I kept 76110 as the underwriting case.
4. **ZIP selector.** A dropdown on the Assumptions sheet (`Zip_sel`) looks up the selected ZIP's latest price and rent from the screen, so the pro forma, sensitivities and breakeven rent update for any ZIP. A `Price_adj` input models buying above or below Zillow's typical value.
5. **Underwriting.** Gross rent → vacancy → EGI → five escalating expense lines → NOI → debt service → cash flow. The exit applies a terminal cap to forward NOI, net of 7% selling costs and the loan payoff.
6. **Stress testing.** Two Data Tables, plus breakeven rent solved directly with a formula.

**Base-case assumptions:** $207,677 price (the ZIP's November 2026 ZHVI), 25% down, 3% closing costs, 7.0% 30-year fixed mortgage, $1,723/mo rent (November 2026 ZORI), 3% rent growth, 5% vacancy, 2.23% property tax, $2,000/yr insurance, 8% management, 5% maintenance, 5% CapEx reserve, 3% expense growth, 5.0% exit cap, 7% selling costs.

**Assumptions to read with care:**
- **Insurance.** $2,000/yr is below Fort Worth homeowners-insurance averages (about $5,500/yr for $300K of dwelling coverage). Each additional $1,000/yr lowers the levered IRR by about 5 points or more, so a higher figure only strengthens the pass.
- **Exit cap.** The 5.0% exit cap is about 50bp above the 4.5% entry cap, which is conservative. Exiting at the entry cap gives a levered IRR of about 5.8%, still below the hurdle.
- **Rent growth.** The 3% assumption is above 76110's latest 3-year rent CAGR (1.9%). At 2% growth, the levered IRR falls to about –2.9%, which also strengthens the pass.
- **Rent data.** ZORI covers all rental types, including apartments, so actual single-family rents in 76110 may differ.
- **Property tax.** 2.23% is the 2026 adopted rate for a City of Fort Worth / Fort Worth ISD address. When you select a ZIP in another city or school district, update `Tax_rate` on the Assumptions sheet.

**Refreshing the data:** in Excel, choose **Data → Refresh All**. Power Query downloads the current ZHVI and ZORI files from Zillow Research, and the screen, the selected ZIP and every result update to the latest month. If Excel asks how to connect, choose **Anonymous**. The workbook already stores the November 2026 data, so every result works without a refresh.

## Sources

- [Zillow Research Data: ZHVI and ZORI](https://www.zillow.com/research/data/)
- [Tarrant County: Truth-in-Taxation summary (2026 adopted tax rates)](https://www.tarrantcountytx.gov/content/main/en/tax/property-tax/truth-in-taxation-summary.html)
- [Insurify: Fort Worth homeowners insurance costs](https://insurify.com/homeowners-insurance/texas/fort-worth/)

---

Ajay Patil · MS Finance, The University of Texas at Dallas

*Educational portfolio project, not investment advice.*
