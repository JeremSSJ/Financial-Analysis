---
skill: initiating-coverage
task: 2
date: 2026-11-27
company: Uber
ticker: UBER
sector: Mobility and Delivery Platforms
tags: [equity-research, initiating-coverage, financial-model]
---

# Uber Technologies (UBER): initiating coverage, Task 2, financial model

Previous: [[companies/Uber/initiating-coverage task1 2026-11-25|Task 1: company research]]
Model: [[companies/Uber/initiating-coverage task2 2026-11-27.xlsx|Excel model (7 tabs)]]

This note explains the model: what is in it, where the numbers come from, the assumptions and the results. The workbook is the calculation; this note is the reasoning behind it.

**Data**
- **Historical figures:** Uber's 10-K data (SEC XBRL feed) and its quarterly results releases, Q4 2022 to Q3 2026.
- **Latest actual period:** Q3 2026, released 4 Nov 2026.
- **Delivery Hero:** its FY2025 and Q3 2026 releases, Uber's deal deck of 16 Jul 2026, and Uber's release of 27 Nov 2026.
- **Consensus:** stockanalysis.com and other aggregators, 24–25 Nov 2026.

**Labels**
- **[R]** reported
- **[C]** consensus
- **[J]** my own judgement or estimate
- **(1 src)** found in only one secondary source

---

## Key takeaways

1. **Base case to 2031 (including Delivery Hero from Q4 2027)** [J]:

   | | 2026E | 2031E | Compound growth |
   |---|---|---|---|
   | Gross bookings | $236bn | $499bn | Uber alone ($425bn in 2031): 12.5% a year |
   | Revenue | $57.9bn | $125.6bn | |
   | Non-GAAP operating income | $8.8bn | $23.5bn | |
   | Non-GAAP EPS | $3.39 | $10.50 | |
   | Free cash flow | $9.9bn | $25.5bn | |

2. **2026E is built from actuals, not drivers.** It sums Q1–Q3 2026 actuals [R] plus a Q4 estimate set inside Uber's guidance. It lands on:

   | | Model 2026E | Guidance or consensus |
   |---|---|---|
   | Q4 gross bookings | $64.3bn | Guidance $63.25–65.25bn |
   | Q4 adjusted EBITDA | $3.17bn | Guidance implies $3.13–3.23bn |
   | Full-year non-GAAP EPS | $3.39 | Guidance implies $3.36–3.40; consensus $3.38 [C] |

3. **The base case is a little below consensus for 2027** [J]. Non-GAAP EPS is $4.17 against $4.41 [C]. The gap comes from three things:
   - interest on the Delivery Hero funding
   - lighter buybacks in the deal year
   - slowing Mobility growth

   Free cash flow is *above* consensus ($13.8bn against about $12.4bn, 1 src). The reason is that Uber's own FCF definition includes cash from growing insurance reserves. The DCF tab strips that back out (section 8).
4. **Delivery Hero now matters for the model.**
   - Uber said on 27 Nov 2026 that it holds about **87.1%** after the offer [R]. That is up from the two-thirds cited in Task 1.
   - At closing (assumed Q4 2027) Uber pays about **$7.5bn** in cash [J].
   - From 2028, Delivery Hero adds about $59bn of order value and $18bn of revenue a year.
   - Gross debt peaks at 1.4x adjusted EBITDA in 2027, under Uber's 2x ceiling.
5. **Scenarios span a wide range.**

   | | Bull | Base | Bear |
   |---|---|---|---|
   | 2031E non-GAAP EPS | $13.80 | $10.50 | $4.83 |
   | Cumulative FCF 2027–31 | $117bn | $100bn | $60bn |

   Most of the spread comes from the robotaxi levers: Mobility growth, the AV share of trips on Uber, and Mobility margins.
6. **Return on capital depends on the definition.**

   | Method | ROIC, FY2025 |
   |---|---|
   | Including equity stakes and tax assets in capital | 16.0% [J] |
   | Operating capital only | 45% [J] |

   Neither reproduces the 7.7% used in the [[market/idea-generation 2026-11-21|21 Nov screen]]. FY2023 alone was 5.8% on the first method, so a multi-year average may explain the screen's figure.

---

## 1. What is in the workbook

| Tab | What it holds |
|---|---|
| **Cover** | Contents, colour code, model checks, key outputs, sources |
| **Revenue Model** | Platform metrics (MAPCs, trips, Uber One); Mobility split human/AV with take rates and the UK VAT change; Delivery split into restaurants, grocery & retail, ezCater and advertising; Delivery Hero block (deal terms and purchase accounting); Freight; segment operating income; revenue by geography (US, Canada, UK, other EMEA, LatAm, Asia-Pacific, plus Delivery Hero by region); quarterly bridge 2025–26 |
| **Income Statement** | Full GAAP P&L (~65 lines); non-GAAP bridge; adjusted EBITDA; non-GAAP net income and EPS; share count |
| **Cash Flow Statement** | Indirect method; free cash flow on Uber's definition (operating cash flow less capex) and after acquisitions and investments |
| **Balance Sheet** | Assets, liabilities, equity; balance check; leverage; two ROIC definitions |
| **Scenarios** | Bull, Base and Bear values for 20 levers, 2027E–2031E. One selector cell (C6) switches every tab. Output table compares the three cases |
| **DCF Inputs** | Unlevered FCF, 2031 terminal-year metrics, equity-bridge items at 30 Sep 2026, current multiples |

**Conventions:**
- Blue text is a hard-coded input or historical figure.
- Black is a formula; green is a link to another tab.
- Yellow fill marks key assumptions; light green rows are checks.
- Every input row has a source or a [J] note in the last column.

**Years:**
- History: FY2022–FY2025.
- Projections: FY2026E–FY2031E. FY2026E is mostly actual, so 2027–2031 are the five real forecast years.

---

## 2. Historical data and checks

**Statement sources** [R]:
- Income statement, balance sheet and cash flow: FY2022–FY2025.
- Segment gross bookings and revenue: Q1 2025 – Q3 2026.
- FY2022 segment gross bookings are the sum of the four 2022 quarterly releases; they tie to the reported $115.4bn.

**Presentation choices:**
- Interest income is shown on its own line for every year, as in Uber's 2025 releases.
- The December 2023 balance sheet uses the restated version from the Q4 2024 release.

**Checks, all passing in the delivered file:**

| Check | Result |
|---|---|
| Balance sheet balances, 2022–2031 | 0 difference |
| Cash flow ending cash = balance sheet cash + restricted cash | 0 |
| Historical operating cash flow = reported | 0 (other non-cash items shown as a balancing line) |
| Historical segment revenue = reported revenue | 0 |
| Non-GAAP operating income: rebuilt = reported and segment-driven | 0 |
| Revenue by geography = total revenue | 0 |
| Q4-26E inside guidance | GB OK / EBITDA OK |
| Formula errors | None (2,202 formulas, recalculated in Excel) |

**Reporting changes the model handles** [R]:
1. **UK revenue basis.** Outside London, the UK moved from gross (principal) to net (agent) revenue in January 2026. This cuts revenue by about $1.0–1.1bn a quarter with no effect on profit. 2026 Mobility revenue therefore grows only 0.4% while Mobility bookings grow 20%.
2. **Profit metric.** Uber now leads with non-GAAP operating income (after stock pay and depreciation). Segment profit moved to that basis in 2026. The model projects on that basis and still shows adjusted EBITDA, because Uber stops guiding it from February 2027.

---

## 3. How the projections work

**Revenue.** Each segment's gross bookings are grown by year, then multiplied by a take rate. Revenue as a share of bookings is the take rate.
- **Mobility:**
  - Bookings split into human-driven and AV trips, with an AV share of bookings by year.
  - AV trips carry their own take rate (20% in the base case [J]), because the fleet owner keeps part of the fare.
  - From 2028, the UK VAT change is a separate negative line.
- **Delivery:**
  - Restaurants, grocery & retail and ezCater (from 2027) are grown separately.
  - Revenue = commission take rate excluding ads, plus advertising as a % of Delivery bookings.
- **Delivery Hero:** consolidated GMV × revenue/GMV ratio (31% [R, Q3-26]).
- **Freight:** revenue growth rate.

**Profit.** Uber now reports segment operating income, so the model projects each segment's margin on its bookings:
- Mobility (human and AV separately), Delivery, Delivery Hero and Freight.
- Corporate costs as a % of Uber bookings.

The sum is non-GAAP operating income. GAAP operating income then deducts:
- amortisation of acquired intangibles (including Delivery Hero purchase accounting)
- legal and regulatory reserve changes
- restructuring and deal costs

The GAAP cost lines are projected as % of bookings: operations & support, sales & marketing, R&D, G&A and D&A. **Cost of revenue is the balancing item**, so the P&L always agrees with the segment-driven profit. As a sanity check, it lands at 55–57% of revenue, against 55–61% historically.

**Below operating income:**
- **Interest expense** = average debt × rate. Debt depends only on issuance inputs, so there is no circularity.
- **Interest income** = prior year-end cash, investments and insurance collateral × yield.
- **Other income** (revaluations of Didi, Grab, Aurora and Lime) is not forecast after 2026.
- **Tax:** a GAAP rate of 23%; a deferred share falls from 50% to 30% as the $10bn of tax assets are used.

**Cash flow and balance sheet:**
- **Working capital** is driven by Uber's standalone volumes:
  - receivables 27.5 days of revenue
  - prepaid at 1.1% of bookings
  - payables at 2.4% of revenue
  - accrued liabilities falling from 3.8% to 3.3% of bookings, continuing a trend seen every year since 2022
- **Insurance reserves** are 12.2% of human-driven Mobility bookings. Uber holds 91% of reserves as restricted cash and investments, so most of the cash from reserve growth is reinvested as collateral (an investing outflow).
- **Buybacks** = a share of prior-year FCF. The buyback price is prior-year non-GAAP EPS × 20, a P/E close to today's (~19.6x 2026E).
- **Repurchases** are shown on their own equity line; Uber in fact retires the shares against paid-in capital.

---

## 4. Base-case assumptions

Scenario levers sit on the Scenarios tab; everything else sits next to the row it drives.

| Driver | 2026E | 2027E | 2031E | Basis |
|---|---|---|---|---|
| Mobility bookings growth | +19.7% | +15% | +11% | Q3-26 +17% cc [R]; fades as robotaxis take some trips off-platform [J] |
| AV share of Mobility bookings on Uber | 0.1% | 0.2% | 6.0% | ~700 driverless AVs on Uber at end-2026, >2,000 at end-2027, "tens of thousands" from 2028 [R]; ~$180k bookings per AV a year [J] |
| Mobility take rate, human-driven | 25.5% | 25.5% | 25.5% | Q1–Q3 26: 25.8% / 25.4% / 25.5% after the UK switch [R] |
| Mobility margin, human-driven (% bookings) | 7.9% | 8.2% | 9.0% | Record 8.0% in Q3-26 [R] |
| Mobility margin, AV | −5% | −3% | +4% | Ramp-up costs; breakeven 2029 [J] |
| Restaurant delivery growth | +23% | +12% | +8% | 2026 includes Trendyol Go and Getir [R] |
| Grocery & retail growth | +31% | +30% | +18% | ~$15bn run-rate growing ~40% [R]; FY24–26 split is [J] |
| Advertising (% Delivery bookings) | 2.4% | 2.6% | 3.2% | >$2.5bn run-rate, ~+50% [R]; Instacart ~3.1% of sales [R] |
| Delivery margin (% bookings) | 3.7% | 3.9% | 4.5% | 3.7% in Q3-26 [R] |
| Corporate costs (% Uber bookings) | 1.87% | 1.83% | 1.64% | Operating leverage [J] |
| Freight growth / margin | +24% / −1.9% | +7% / −1.0% | +5% / +1.0% | Trucking cycle turned in 2026 [R] |
| Stock-based pay (% revenue) | 3.6% | 3.5% | 3.1% | FY26 guide $2.0–2.1bn [R] |
| Capex (% revenue) + AV fleet | 0.55% + $0 | 0.6% + $0.2bn | 0.6% + $0.5bn | Uber prefers third-party fleet capital [R]; amounts [J] |
| AV and strategic equity investments | $1.0bn | $1.2bn | $1.0bn | Part of the >$10bn AV commitment [R]; phasing [J] |
| Legal and regulatory reserves | $0.6bn | $1.0bn | $0.5bn | 2027 allows for a sexual-assault settlement [J] |
| GAAP / non-GAAP tax rate | 26% / 19% | 23% / 22% | 23% / 22% | 9M26 GAAP 27.6% [R]; FY25 non-GAAP 22% [R] |
| Cash tax rate in the DCF | 12% | 12% | 21% | Management: 10–15% "over the next few years" [R] |
| Buybacks (% prior-year FCF) | $5.0bn (actual + Q4E) | 30% | 75% | Slowed after Q1-26 to fund Delivery Hero [R] |

---

## 5. FY2026E bridge

| $m | Q1-26A | Q2-26A | Q3-26A | Q4-26E | FY2026E | Check |
|---|---|---|---|---|---|---|
| Gross bookings | 53,720 | 58,022 | 59,819 | 64,251 | 235,812 | Q4 guide 63,250–65,250 [R] |
| Revenue | 13,203 | 14,191 | 14,766 | 15,703 | 57,863 | Consensus 57,790 [C] |
| Non-GAAP operating income | 1,883 | 2,143 | 2,304 | 2,502 | 8,832 | |
| Adjusted EBITDA | 2,481 | 2,819 | 2,963 | 3,172 | 11,436 | Q4 implied 3,130–3,230 [R] |
| Non-GAAP EPS | $0.72 | $0.81 | $0.88 | ~$0.98 | $3.39 | Q4 guide $0.95–0.99 [R]; consensus $3.38 [C] |
| Free cash flow | | | | | 9,889 | Includes ~$1.5bn UK VAT paid under appeal in Q4 [R] |

**Q4-26E inputs** [J]:
- Bookings growth: Mobility +16%, Delivery +21%, Freight +30%.
- Take rates: 25.5% and 19.3%.
- Margins: Mobility 8.0%, Delivery 3.7%.
- Corporate costs: $1.15bn.

---

## 6. Base-case outputs

| $m unless stated | 2025A | 2026E | 2027E | 2028E | 2029E | 2030E | 2031E |
|---|---|---|---|---|---|---|---|
| Gross bookings, Uber alone | 193,454 | 235,812 | 272,480 | 308,572 | 346,294 | 385,325 | 425,007 |
| Gross bookings incl. Delivery Hero | 193,454 | 235,812 | 286,005 | 367,543 | 409,983 | 454,109 | 498,606 |
| Revenue | 52,017 | 57,863 | 70,815 | 93,448 | 103,947 | 114,738 | 125,558 |
| Mobility take rate | 30.4% | 25.5% | 25.5% | 25.3% | 25.3% | 25.2% | 25.1% |
| Delivery take rate (Uber) | 19.0% | 19.3% | 19.5% | 19.7% | 19.9% | 20.0% | 20.1% |
| Non-GAAP operating income | 6,453 | 8,832 | 11,294 | 14,550 | 17,493 | 20,424 | 23,471 |
| (% of gross bookings) | 3.3% | 3.7% | 3.9% | 4.0% | 4.3% | 4.5% | 4.7% |
| Adjusted EBITDA | 8,730 | 11,436 | 14,375 | 18,521 | 21,807 | 25,071 | 28,430 |
| GAAP operating income | 5,565 | 7,522 | 9,608 | 13,212 | 16,176 | 19,127 | 22,193 |
| Net income to Uber | 10,053 | 4,878 | 7,165 | 9,941 | 12,308 | 14,693 | 17,199 |
| GAAP diluted EPS ($) | 4.73 | 2.34 | 3.48 | 4.95 | 6.42 | 8.02 | 9.80 |
| Non-GAAP EPS ($) | 2.45 | 3.39 | 4.17 | 5.53 | 7.04 | 8.68 | 10.50 |
| Diluted shares (m) | 2,120 | 2,084 | 2,062 | 2,010 | 1,918 | 1,832 | 1,754 |
| Free cash flow (Uber definition) | 9,763 | 9,889 | 13,766 | 17,601 | 20,217 | 22,920 | 25,476 |
| Unlevered FCF (DCF basis) | 6,457 | 6,287 | 9,327 | 12,317 | 14,385 | 16,246 | 18,210 |
| Net debt / (net cash) | 2,888 | 5,808 | 10,527 | 6,997 | 3,679 | (855) | (6,047) |
| Gross debt / adjusted EBITDA | 1.2x | 1.4x | 1.4x | 1.0x | 0.9x | 0.7x | 0.7x |

**How to read this [J]:**
- **2025 net income is flattered.** It includes a $5.0bn tax valuation-allowance release, so 2026 GAAP EPS falls even though operating profit rises 35%.
- **2028 revenue growth (+32%)** is mostly Delivery Hero's first full year.
- **Mobility's share of segment profit falls** from 69% (FY25) to about 61% in 2031, as Delivery, ads and Delivery Hero grow faster.

---

## 7. Delivery Hero in the model

| Input | Value | Source |
|---|---|---|
| Offer value, 100% | $14.8bn (€41.50/share) | Uber, 16 Jul 2026 [R] |
| Held before the offer | 24.77% direct + 11.74% via total return swaps (swaps prepaid $1.64bn in 2026) | Uber, 16 Jul 2026 [R]; 2026 cash flow [R] |
| Ownership after closing | **~87.13%** | Uber, 27 Nov 2026 [R] |
| Closing | H2 2027; modelled as 1 Oct 2027 (25% of 2027 consolidated) | Offer document [R]; date [J] |
| Cash paid at closing | ~$7.5bn = (87.1% − 24.8% − 11.7%) × $14.8bn | [J] |
| Funding | €4.5bn bond already raised (Sep 2026, ~$5.2bn) + ~$2.3bn new debt | [R] / [J] |
| Delivery Hero net debt assumed | ~$2.8bn (convertibles €2.25bn + term loans ~€2.8bn − cash €2.6bn) | DH Q3-26 [R]; netting [J] |
| Markets sold to SSW Partners | ~21% of bookings (~$11bn of ~$53bn in 2025) | Uber deal deck [R] |
| GMV | €49.2bn FY25; +11% 2026E, then +10% to +7% | DH [R]; growth [J] |
| Revenue / GMV | 31% | DH Q3-26 [R] |
| Segment margin (% GMV) | 1.8% (Q4-27) → 3.4% (2029) → 3.8% (2031) | Kept markets: $1.1bn adj. EBITDA on $42bn in 2025 (2.6%) [R]; >$1.2bn synergies within 18 months [R]; ~1pt below EBITDA margin for D&A/SBC [J] |
| Purchase accounting | 25% of the ~$17.1bn acquired value booked as intangibles, amortised over 10 years (~$0.43bn a year, excluded from non-GAAP) | [J] |
| Minority interest | 12.9% of Delivery Hero profits | [J] |

**Simplification [J]:** Delivery Hero's own working capital and fixed assets are treated as part of goodwill. Its working capital therefore does not create artificial cash flows at consolidation. Set the "Delivery Hero consolidated?" lever to 0 to see Uber without the deal.

---

## 8. Scenarios

| Lever, 2031E unless stated | Bull | Base | Bear |
|---|---|---|---|
| Mobility bookings growth, 2027 → 2031 | 17% → 13% | 15% → 11% | 11% → 4% |
| AV share of Mobility bookings on Uber | 12.0% | 6.0% | 2.5% |
| Human-driven take rate / margin | 26.5% / 9.5% | 25.5% / 9.0% | 24.0% / 7.0% |
| AV take rate / margin | 22% / 7% | 20% / 4% | 15% / 0% |
| Restaurant / grocery growth, 2027 → 2031 | 14→10% / 35→20% | 12→8% / 30→18% | 8→4% / 22→10% |
| Ads (% Delivery bookings) / Delivery margin | 3.9% / 5.2% | 3.2% / 4.5% | 2.5% / 3.4% |
| Delivery Hero margin (% GMV) | 4.6% | 3.8% | 2.6% |
| Corporate costs (% bookings) | 1.50% | 1.64% | 1.88% |
| Legal reserves 2027 | $0.7bn | $1.0bn | $2.5bn |
| Buybacks (% prior-year FCF) | 85% | 75% | 60% |

| Output | Bull | Base | Bear |
|---|---|---|---|
| 2031E gross bookings incl. Delivery Hero | $546bn | $499bn | $392bn |
| 2031E revenue | $141.9bn | $125.6bn | $94.7bn |
| Revenue growth a year, 2026–31 | 19.6% | 16.8% | 10.4% |
| 2031E non-GAAP operating income | $29.9bn | $23.5bn | $11.5bn |
| 2031E adjusted EBITDA (% bookings) | $35.5bn (6.5%) | $28.4bn (5.7%) | $15.3bn (3.9%) |
| 2027E non-GAAP EPS | $4.42 | $4.17 | $3.58 |
| 2031E non-GAAP EPS | $13.80 | $10.50 | $4.83 |
| 2031E GAAP diluted EPS | $13.08 | $9.80 | $4.11 |
| Cumulative FCF 2027–2031 | $116.9bn | $100.0bn | $60.0bn |
| 2031E unlevered FCF | $23.4bn | $18.2bn | $8.2bn |
| Net debt / (cash) end-2031 | ($4.7bn) | ($6.0bn) | $0.8bn |

**Case descriptions [J]:**
- **Bull:** Uber becomes the main way people book robotaxis. Human-driven Mobility keeps growing mid-teens. Delivery Hero synergies arrive in full.
- **Base:** robotaxi operators take some trips off-platform, so Mobility growth fades. AVs on Uber break even by 2029.
- **Bear:**
  - Waymo and Tesla win dense US cities with their own apps, and Mobility growth falls to ~4%.
  - Take rates and margins erode.
  - DoorDash plus Instacart squeeze Delivery.
  - A $2.5bn legal settlement lands in 2027.

**About the comparison table:** the Bull/Base/Bear columns on the Scenarios tab are values captured on 27 Nov 2026 by switching the selector. The "Live" column recalculates, and a check column confirms that Live equals the captured column for the selected case. Re-capture after changing inputs.

---

## 9. DCF inputs prepared for Task 3

**Unlevered FCF** = GAAP operating income − cash taxes + D&A − capex ± working capital (including insurance reserves) − increase in insurance collateral − UK VAT paid.

**How it is defined:**
- Stock-based pay is treated as a cost and not added back. A memo line shows UFCF with it added back.
- Insurance-reserve growth is netted against the collateral Uber must buy. That is why base 2027E UFCF ($9.3bn) is well below Uber-defined FCF ($13.8bn).

**Decisions left for Task 3:**
1. **The Delivery Hero cash cost (~$7.5bn) must enter the valuation.** Its profits are in UFCF from Q4 2027, so the cost goes in either as a 2027 outflow or as an addition to net debt. The memo row "acquisitions incl. Delivery Hero" shows it.
2. **AV and strategic equity investments ($1.0–1.5bn a year) are excluded from UFCF.** Decide whether they are investments (exclude) or a recurring cost of staying relevant in AVs (include).
3. **Equity stakes.** Value Uber's stakes ($8.0bn investments plus $3.5bn equity-method at 30 Sep 2026) at market or carrying value. Do not double count the Delivery Hero stake once it is consolidated.
4. **Minority interests.** Deduct them: $1.3bn at Sep-26, plus ~$1.9bn for the Delivery Hero minority after closing.

**Current multiples [J], at $66.35 (25 Nov 2026 close):**

| Multiple | Value |
|---|---|
| 2027E non-GAAP P/E | 15.9x |
| Market cap / 2027E FCF | 9.8x |
| EV (net of stakes) / 2027E adjusted EBITDA | 9.1x |

---

## 10. What changed since Task 1, and vault claims checked

| Item | Task 1 / vault | Now | Effect |
|---|---|---|---|
| Delivery Hero ownership | ~66.6% after the first acceptance period (1 src) | **~87.13%** after the additional period ended 24 Nov (Uber release, 27 Nov 2026) [R] | Higher cash at closing (~$7.5bn) and a smaller minority. Task 1's risk 2 (execution) now rests on regulatory approval rather than acceptances |
| Delivery Hero carve-out | 14 markets, value unclear | ~21% of DH bookings (~$11bn of ~$53bn) [R] | Applied |
| Synergy target | Not covered | >$1.2bn a year within 18 months of closing [R] | Drives the Delivery Hero margin path |
| ROIC 7.7% (21 Nov screen) | Basis of the quality rejection | 16.0% / 45% on two definitions for FY2025; 5.8% for FY2023 [J] | Screen figure not reproduced; likely a multi-year average |
| FCF >$10bn over 12 months (FinanceData, 29 Sep) | | $10.4bn at Q3 [R]; FY2026E $9.9bn after ~$1.5bn UK VAT | Confirmed |
| 14x FCF (FinanceData) / 12.4x (screen) | | 13.0x trailing [J]; 9.8x 2027E [J] | Cheaper on forward cash flow |

---

## 11. Limitations: what to check before relying on the model

- **Estimates not disclosed by Uber [J]:**
  - The grocery & retail / restaurant split, the advertising revenue series and the AV share.
  - Each is a labelled input row.
- **Delivery Hero [J]:**
  - Net debt at closing.
  - Margin path and synergy timing.
  - The euro rate (1.14).
  - Revenue/GMV of the kept markets: the 31% comes from the whole group.
  - The split of the 87.13% between tendered, held and swap shares is not disclosed. The model assumes swaps settle at closing.
- **UK VAT from 2028 [J]:** the $350–440m a year gross cost is scaled from HMRC's industry estimate (£385–425m). Pass-through to riders is a scenario lever.
- **Working capital [J]:** the insurance-reserve ratio and collateral ratio drive large flows. The reserve ratio rose from 10% to 12.8% of Mobility bookings over 2023–25. A further rise would lift Uber-defined FCF but not UFCF.
- **Cost lines [J]:** individual GAAP cost lines are allocations; only their total (set by segment profit) drives earnings.
- **Equity-stake revaluations and FX** are not forecast after 2026.
- **Freight** is shown at segment level only; the minority interest in Freight Holding is in "NCI – existing subsidiaries".
- **Market data:** the share price is the 25 Nov 2026 close. Update the DCF Inputs tab before Task 3.

---

## Sources

**Uber**
- Data feeds and filings:
  - [SEC XBRL company facts, CIK 1543151](https://data.sec.gov/api/xbrl/companyfacts/CIK0001543151.json): FY2021–FY2025 and 9M2026 line items, share counts, amortisation, taxes paid. Retrieved 27 Nov 2026.
  - FY2023 10-K, cited by the research agent for FY2022 segment figures: [link](https://www.sec.gov/Archives/edgar/data/1543151/000154315124000012/uber-20231231.htm).
  - Geographic notes: [FY2024 10-K R50](https://www.sec.gov/Archives/edgar/data/1543151/000154315125000008/R50.htm) and [R104](https://www.sec.gov/Archives/edgar/data/1543151/000154315125000008/R104.htm); [FY2025 10-K R104](https://www.sec.gov/Archives/edgar/data/1543151/000154315126000015/R104.htm).
- Results releases:
  - [Q4-23](https://s23.q4cdn.com/407969754/files/doc_earnings/2023/q4/earnings-result/Uber-Q4-23-Earnings-Press-Release.pdf) (Feb 2024)
  - [Q4-24](https://s23.q4cdn.com/407969754/files/doc_earnings/2024/q4/earnings-result/Uber-Q4-24-Earnings-Press-Release.pdf) (Feb 2025)
  - [Q4-25](https://s23.q4cdn.com/407969754/files/doc_earnings/2025/q4/earnings-result/Uber-Q4-25-Earnings-Press-Release.pdf) (4 Feb 2026)
  - [Q1-26](https://s23.q4cdn.com/407969754/files/doc_earnings/2026/q1/earnings-result/Uber-Q1-26-Earnings-Press-Release.pdf) (6 May 2026)
  - [Q2-26](https://s23.q4cdn.com/407969754/files/doc_earnings/2026/q2/earnings-result/Uber-Q2-26-Earnings-Press-Release.pdf) (5 Aug 2026)
  - [Q3-26](https://s23.q4cdn.com/407969754/files/doc_earnings/2026/q3/earnings-result/Uber-Q3-26-Earnings-Press-Release.pdf) (4 Nov 2026)
- Prepared remarks:
  - [Q4-25](https://s23.q4cdn.com/407969754/files/doc_earnings/2025/q4/transcript/Uber-Q4-25-Prepared-Remarks.pdf)
  - [Q2-26](https://s23.q4cdn.com/407969754/files/doc_earnings/2026/q2/transcript/Uber-Q2-26-Prepared-Remarks.pdf)
  - [Q3-26](https://s23.q4cdn.com/407969754/files/doc_earnings/2026/q3/transcript/Uber-Q3-26-Prepared-Remarks.pdf)
- Medium-term targets: [Feb 2024 investor update](https://sec.gov/Archives/edgar/data/1543151/000155278124000039/e24041_ex99-2.htm): bookings growth mid-to-high teens, adjusted EBITDA growth high-30s to 40%, FCF conversion 90%+.

**Delivery Hero deal**
- Uber:
  - [Delivery Hero deal deck](https://s23.q4cdn.com/407969754/files/doc_events/2026/Jul/16/Announcement-of-Uber-s-Acquisition-of-Delivery-Hero.pdf) (16 Jul 2026)
  - [~87% secured](https://markets.financialcontent.com/stocks/article/bizwire-2026-11-27-uber-secures-approximately-87-of-delivery-hero-shares-following-end-of-additional-acceptance-period) (27 Nov 2026)
  - [offer document notice](https://www.financialcontent.com/article/bizwire-2026-8-27-uber-publishes-offer-document-for-its-takeover-offer-for-delivery-hero) (27 Aug 2026)
- Delivery Hero:
  - [FY2025 results deck](https://ir-api.eqs.com//media/document/9e289f1f-e210-4e7d-bc0e-77c3f86814ee/assets/Delivery_Hero_FY_2025_Results.pdf) (Mar 2026)
  - [Q3-26 update](https://ir.deliveryhero.com/news/delivery-hero-hits-one-billion-orders-in-q3-as-growth-accelerates-further-raises-full-year-guidance/570346a6-5fee-4330-b7e1-b5a40b8b9d4c) (28 Oct 2026)
  - [FY25 summary (RTTNews)](https://www.rttnews.com/3634131/delivery-hero-fy25-net-loss-narrows-adj-ebitda-climbs-sees-growth-in-fy26.aspx) (26 Mar 2026)

**Consensus and market data**
- [stockanalysis.com forecast](https://stockanalysis.com/stocks/uber/forecast/) and [statistics](https://stockanalysis.com/stocks/uber/statistics/) (25 Nov 2026)
- [Simply Wall St](https://simplywall.st/stocks/us/transportation/nyse-uber/uber-technologies/future) (24 Nov 2026)
- FCF consensus via [TIKR](https://www.tikr.com/blog/uber-trades-at-13x-free-cash-flow-wednesdays-report-has-to-prove-the-cash-holds) (3 Nov 2026, 1 src)

---

## Leads from the vault

- [[companies/Uber/initiating-coverage task1 2026-11-25|Task 1: company research]]: set the model's structure. It led to the AV split of Mobility, the UK agent-model and VAT changes, the Delivery Hero block, the ezCater and grocery lines, the insurance-reserve mechanics, and the legal-reserve scenarios. Its Delivery Hero acceptance figure (two-thirds) has since been overtaken (87.13%).
- [[market/idea-generation 2026-11-21|Idea generation: fallen quality (21 Nov)]]: its 7.7% ROIC led to the two ROIC definitions on the Balance Sheet tab. The figure could not be reproduced (section 10).
- [[financedata/2026-09-29 - Il explose tout|FinanceData: Uber, CEO buying (29 Sep)]]: its "FCF above $10bn" and "15 AV cities by 2026, 28 by 2028" claims led to the FCF check and the AV-share assumptions. Uber now frames AV progress in vehicles, not cities.
- [[bourseko/2026-11-12 - La publicité digitale à l'ère de l'IA|Bourseko: digital advertising and AI (12 Nov)]]: its view that Uber's retail-media business is less exposed to AI agents supports the rising ad-rate path in the Base and Bull cases. The Bear case holds the ad rate flat as a hedge.
