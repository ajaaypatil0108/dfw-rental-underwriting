# DFW Rental Underwriting Model: Should You Buy a House to Rent Out?

I built an Excel model to answer one question: **if you buy a house in Dallas–Fort Worth today with a 7% mortgage and rent it out, do you make good money?** Short answer: **no.**

**[View the project website →](https://ajaaypatil0108.github.io/dfw-rental-underwriting/)**  ·  [Read the case study (PDF)](DFW_Rental_Underwriting_Model.pdf)  ·  [Download the workbook (Excel)](DFW_Rental_Underwriting_Model.xlsx)

Ajay Patil · MS Finance, The University of Texas at Dallas · Data: Zillow home values and rents (November 2026)

## In plain English

You buy a typical **$208K** house in Fort Worth (ZIP 76110) and put in **$58K** of your own money (25% down plus closing costs). The rent ($1,723 a month) doesn't cover the costs plus the loan, so you pay about **$255 a month** from your own pocket. After 10 years you sell the house. All in, your money grows only about **3.3% a year**, less than a safe government bond (about 4.9%). My goal was 8%, so **I'd pass.**

## The numbers

| What it means | Result |
|---|---|
| How much your cash grows per year, with a mortgage (levered IRR) | **3.3%** |
| How much it would grow if you paid all cash (unlevered IRR) | **5.7%** |
| Rent profit as a % of the house price (cap rate) | **4.5%** |
| Rent profit ÷ loan payment, Year 1 → Year 10 (DSCR; below 1.0 means the rent can't cover the loan) | **0.75 → 0.98** |
| Money in or out of your pocket in Year 1 | **–$3,056** (about –$255 a month) |
| Rent needed to break even each month | **~$2,052** (vs. $1,723 today, ~19% more) |
| Total money back vs. money put in, over 10 years (equity multiple) | **1.35x** |

**Why it doesn't work:**
1. **Borrowing makes it worse.** After costs, the house earns about 4.5% of its price a year, but the loan costs 7%. Borrowing money that costs more than the house earns pulls the return down from 5.7% to 3.3%.
2. **The rent never covers the loan.** You pay in every month for all ten years. You only make money at the end, when you sell.
3. **Property tax eats about half the rent profit.** Rental homes pay the full 2.23% Texas property tax (no homestead discount): $4,625 in Year 1, the biggest cost.
4. **What would have to change.** To earn 8% a year, the price would need to fall to about $191K (–8%) at a 7% mortgage, about $197K (–5%) at 6%, or about $204K (–2%) at 5%.

## What about an expensive area?

I also tested **76109**, an expensive Fort Worth ZIP next to TCU, using real Zillow listings for 3-bedroom houses (38 for sale, 40 for rent, December 22, 2026). Same assumptions, with the Year-10 sale priced half a point above today's cap rate, the same cushion as 76110.

| | 76110 (main case) | 76109 typical 3-bed | 76109 entry-level 3-bed |
|---|---|---|---|
| House price | $207,677 | $575,995 (median asking) | $318,000 |
| Monthly rent | $1,723 | $3,173 (median listed) | $2,300 |
| Cash you put in | $58,150 | $161,279 | $89,040 |
| Money out of your pocket each month, Year 1 | –$255 | **–$1,654** | –$563 |
| How much your cash grows per year | **3.3%** | **–5.4%** (a loss) | 0.7% |

**The lesson:** in expensive areas, prices rise much faster than rents. The typical 76109 house costs about 2.8× more than in 76110 but rents for only about 1.8× more, so it's an even worse rental. These are asking prices and listed rents, not closed sales.

## How the model works

1. **Get the data.** Power Query downloads Zillow's home-value (ZHVI) and rent (ZORI) files straight from Zillow's website, keeps the Dallas–Fort Worth ZIP codes, and reshapes them into tidy tables. New months load automatically on **Data → Refresh All**.
2. **Rank the ZIP codes.** In the November 2026 data, 256 ZIPs have home values and 214 have rents; 210 have both, and 166 have the 3-year rent history needed to rank them. Each ZIP is scored 70% on rent compared with price and 30% on how fast rents are rising.
3. **Pick a ZIP.** A dropdown on the Assumptions sheet pulls the chosen ZIP's latest price and rent, and the whole model updates for it.
4. **Build 10 years of numbers.** Rent, minus empty months, minus five costs that rise each year, gives the rent profit (NOI). Subtract the loan payment to get your cash flow. In Year 10 the house is sold, minus 7% selling costs and the loan payoff.
5. **Test the what-ifs.** Two Excel Data Tables show the return for different prices, loan rates, selling prices and rent growth, and a formula solves for the rent needed to break even.

**How I picked 76110:** when I first ran the screen on June 2026 data, the top three ZIPs were low-cost South Dallas and Lancaster ZIPs with 10–12% "yields", a pattern that can hide risks the data can't see, so I chose 76110, then ranked #4. On the November 2026 refresh it ranks #11: its yield rose to 10.0% as its home value dipped, but its 3-year rent growth fell from 6.2% (June 2026 data) to 1.9%. I kept 76110 as the main case.

**Main assumptions:** $207,677 price (Zillow's typical value for the ZIP, November 2026), 25% down, 3% closing costs, 7.0% 30-year fixed mortgage, $1,723/month rent (Zillow, November 2026), rent and costs rising 3% a year, 5% empty time between tenants, 2.23% property tax, $2,000/year insurance, 8% property manager, 5% repairs, 5% saved for big replacements, sale in Year 10 at a 5.0% cap rate with 7% selling costs.

**Things to keep in mind:**
- **Insurance:** $2,000/year is below Fort Worth averages (about $5,500/year for $300K of coverage). Each extra $1,000/year lowers the return by about 5 points, so a real quote only makes the pass stronger.
- **Selling price:** the 5.0% exit cap is half a point above today's 4.5%, a careful choice. Selling at today's cap rate lifts the return only to about 5.8%.
- **Rent growth:** 3% a year is above 76110's recent pace (1.9%). At 2%, the return falls to about –2.9%.
- **Rent data:** Zillow's rent index includes apartments, so real house rents can differ.
- **Property tax:** 2.23% is the 2026 rate for a Fort Worth / Fort Worth ISD address. Change `Tax_rate` when you pick a ZIP in another city or school district.

## What's in this repository

| File | Description |
|---|---|
| [`DFW_Rental_Underwriting_Model.xlsx`](DFW_Rental_Underwriting_Model.xlsx) | The workbook: ZIP screen, ZIP dropdown, assumptions, sensitivity tables, 30-year loan schedule, 10-year projection, and the Zillow data |
| [`DFW_Rental_Underwriting_Model.pdf`](DFW_Rental_Underwriting_Model.pdf) | 12-page case study deck (November 2026 data) |
| [`docs/`](docs/) | Source for the project website (GitHub Pages) |

**Words used here**
- **Rent profit (NOI):** rent collected minus all costs, before the loan payment.
- **Cap rate:** rent profit as a % of the house price.
- **Levered IRR:** how much your own cash grows per year, counting the monthly cash flow and the sale at the end.
- **DSCR:** rent profit ÷ loan payment; below 1.0 means the rent can't cover the loan.
- **Exit cap rate:** the cap rate a buyer uses in Year 10; a lower % means a higher selling price.

## Sources

- [Zillow Research Data: ZHVI and ZORI](https://www.zillow.com/research/data/)
- [Tarrant County: Truth-in-Taxation summary (2026 adopted tax rates)](https://www.tarrantcountytx.gov/content/main/en/tax/property-tax/truth-in-taxation-summary.html)
- [Insurify: Fort Worth homeowners insurance costs](https://insurify.com/homeowners-insurance/texas/fort-worth/)
- 76109 comparison: Zillow for-sale and for-rent listings of 3-bedroom single-family houses, December 22, 2026

---

Ajay Patil · MS Finance, The University of Texas at Dallas

*Educational portfolio project, not investment advice.*
