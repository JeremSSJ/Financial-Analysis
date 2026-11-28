---
skill: initiating-coverage
task: 3
date: 2026-11-27
company: Uber
ticker: UBER
sector: Mobility and Delivery Platforms
tags: [equity-research, initiating-coverage, valuation]
---

# Uber Technologies (UBER): initiating coverage, Task 3, valuation

Previous: [[companies/Uber/initiating-coverage task2 2026-11-27|Task 2: financial model]] · [[companies/Uber/initiating-coverage task1 2026-11-25|Task 1: company research]]
Workbook: [[companies/Uber/initiating-coverage task3 2026-11-27.xlsx|Task 2 model + valuation tabs (DCF, Sensitivity, Comps, Precedents, Valuation Summary)]]

**Data**
- **Market data:** close of 25 Nov 2026. US markets were shut on 26 Nov.
- **Cash flows:** the Task 2 base case.
- **Sources:** listed at the end.

**Labels**
- **[R]** reported
- **[M]** market data
- **[C]** consensus
- **[J]** my own judgement or calculation
- **(1 src)** found in only one secondary source

---

## Summary

| | |
|---|---|
| **Rating** | **BUY** |
| **12-month price target** | **$94** |
| Current price (25 Nov 2026) | $66.35 |
| Upside | **+42%** |
| Method | 50% DCF ($115) + 50% trading comparables ($72) |
| Bear / probability-weighted / bull DCF | $45 / $110 / $163 |
| Sell-side average target | $98 (50 analysts; 41 Buy, 8 Hold, 1 Sell) [C] |

**Why BUY [J]:**
- **The market already prices a bad outcome.** At $66, the base-case cash flows to 2031 imply Uber's free cash flow *shrinks* by about 2% a year forever afterwards. Put the other way, the price implies roughly a 70% chance of the Bear case.
- **The DCF holds up even with a high discount rate.** At an 11.3% WACC and 2% terminal growth it still gives $85.
- **The stock is cheap against its own history.** At 15.9x 2027E non-GAAP earnings it trades below its 5-year average forward P/E of ~19x [M], and at its lowest multiple since early 2023.
- **Insiders bought higher.** The CEO bought at $70.96 and the COO at $75.83 in September [R].

**What would make me wrong [J]:**
- Robotaxi operators win dense US cities on their own apps faster than in my Base case. The Bear case ($45, −32%) models that: Mobility growth falls to ~4% by 2031 and margins erode.
- Waymo's move to its own app in Austin and Atlanta from January 2028 is the first hard test.

**The target sits a little below the Street ($94 vs $98).** The model's 2027E non-GAAP EPS ($4.17) is ~5% below consensus ($4.41) [C], and comparables cap the blend.

---

## 1. DCF

### Discount rate

| Input | Value | Basis |
|---|---|---|
| Risk-free rate | 4.85% | 10-year Treasury, 25 Nov 2026 [M] |
| Beta | 1.30 | 5-year monthly: Yahoo 1.31, Finviz 1.27 [M] |
| Equity risk premium | 4.5% | Damodaran implied ERP 4.41% (1 Nov 2026) [M], rounded up [J] |
| **Cost of equity** | **10.7%** | CAPM |
| Pre-tax cost of debt | 5.5% | Uber USD notes yield 5.3–5.8%, EUR notes 4.2–5.3%; BBB index 6.09%, A index 5.67% [M] |
| After-tax cost of debt | 4.2% | 23% tax rate |
| Weights | 87% equity / 13% debt | Market cap $135.5bn; debt $20.8bn incl. Delivery Hero funding and its net debt |
| **WACC** | **9.8%** | |

**Ratings:** BBB+ (S&P), Baa1 positive (Moody's), A− (Fitch, raised in 2026; 1 src for the date) [M].

### Structure

| Stage | Years | Cash flows |
|---|---|---|
| Explicit | 2027E–2031E | Task 2 base-case unlevered FCF |
| Fade | 2032E–2036E | Growth falls in a straight line from 2031E revenue growth (9.4%) to 3.0% |
| Terminal | After 2036 | Gordon growth at 3.0% |

Valuation date 31 Dec 2026; cash flows are discounted at mid-year.

**What counts in unlevered FCF:**
- Stock-based pay is treated as a cash cost.
- Growth in insurance reserves is netted against the extra collateral Uber has to post.
- Equity investments in AV partners are treated as investments that neither add nor destroy value (excluded) [J].

| $bn | 2027E | 2028E | 2029E | 2030E | 2031E | 2032E | 2033E | 2034E | 2035E | 2036E |
|---|---|---|---|---|---|---|---|---|---|---|
| Unlevered FCF | 9.3 | 12.3 | 14.4 | 16.2 | 18.2 | 19.7 | 21.0 | 22.2 | 23.2 | 23.9 |

### Enterprise value

| $bn | Value | Note |
|---|---|---|
| PV of 2027E–2031E | 54.7 | |
| PV of 2032E–2036E | 54.5 | |
| PV of terminal value | 141.9 | **56.5% of EV**, inside the <70% guide |
| **Enterprise value** | **251.1** | 17.5x 2027E adjusted EBITDA; implied exit multiple 11.0x 2031E EBITDA |

### Equity bridge (31 Dec 2026E)

| $bn | Value | Note |
|---|---|---|
| Net debt, end-2026E | −5.8 | |
| Existing minority interests | −1.3 | |
| Equity stakes (Didi, Grab, Aurora, Lime, AV partners) | +7.8 | At carrying value |
| Delivery Hero cash at closing, PV | −7.0 | Its profits are in the cash flows from Q4 2027, so its cost is deducted |
| Delivery Hero net debt taken on, PV | −2.6 | |
| Delivery Hero 12.9% minority | −1.9 | |
| ezCater, PV | −2.2 | |
| UK VAT receivable | 0 | Not counted [J] |
| **Equity value** | **238.1** | |
| Diluted shares | 2,066m | |
| **Value per share** | **$115** | **+74%** |

### Sensitivity: WACC vs terminal growth ($/share; base case in bold)

| WACC \ g | 2.0% | 2.5% | 3.0% | 3.5% | 4.0% |
|---|---|---|---|---|---|
| 8.3% | 132 | 141 | 151 | 164 | 180 |
| 8.8% | 121 | 129 | 137 | 148 | 160 |
| 9.3% | 112 | 118 | 125 | 134 | 144 |
| **9.8%** | 104 | 109 | **115** | 122 | 131 |
| 10.3% | 97 | 101 | 106 | 112 | 119 |
| 10.8% | 91 | 94 | 99 | 104 | 110 |
| 11.3% | 85 | 88 | 92 | 97 | 101 |

Every cell is above today's $66. On these cash flows, the discount rate is not the debate; the cash flows are.

### Sensitivity: revenue vs margin ($/share)

Each cell moves the whole revenue path and the free-cash-flow margin (every year) away from the base case.

| Revenue vs base \ FCF margin | −3pt | −2pt | −1pt | Base | +1pt | +2pt | +3pt |
|---|---|---|---|---|---|---|---|
| −15% | 75 | 83 | 90 | 97 | 104 | 111 | 119 |
| −10% | 80 | 88 | 95 | 103 | 111 | 118 | 126 |
| −5% | 85 | 93 | 101 | 109 | 117 | 125 | 133 |
| **Base** | 90 | 98 | 107 | **115** | 124 | 132 | 141 |
| +5% | 95 | 103 | 112 | 121 | 130 | 139 | 148 |
| +10% | 99 | 109 | 118 | 127 | 137 | 146 | 155 |
| +15% | 104 | 114 | 124 | 133 | 143 | 153 | 163 |

**Reading the corner [J]:** even 15% less revenue with a 3-point lower margin (base 2031E margin is 14.5%) gives $75. Getting near today's price needs what the Bear case adds on top: Mobility growth stalls *and* free cash flow stops growing after 2028.

The Sensitivity tab also has a WACC × exit-multiple table: at 14x 2031E EBITDA it gives $141.

### Scenario DCFs

Each case uses the same WACC and equity bridge; terminal growth is 3.5% / 3.0% / 2.5%.

| Case | 2031E UFCF | 2031E non-GAAP EPS | Value per share | vs $66.35 | Weight |
|---|---|---|---|---|---|
| Bull | $23.4bn | $13.80 | **$163** | +145% | 25% |
| Base | $18.2bn | $10.50 | **$115** | +74% | 50% |
| Bear | $8.2bn | $4.83 | **$45** | −32% | 25% |
| **Probability-weighted** | | | **$110** | +65% | |

**Bear case assumptions:**
- Mobility growth falls to 4% by 2031.
- AVs reach only 2.5% of Uber's Mobility bookings.
- Human-driven take rate falls to 24% and margin to 7%.
- DoorDash pressure caps the Delivery margin at 3.4%.
- A $2.5bn legal settlement in 2027.

---

## 2. Trading comparables

**Peer set.** Five core peers: three two-sided local-commerce platforms and two global take-rate marketplaces.
- **DoorDash:** the closest peer (delivery).
- **Lyft:** US ride-hailing.
- **Grab:** the Southeast Asian mobility and delivery super-app.
- **Booking and Airbnb:** marketplaces facing the same AI-agent debate.

**Reference only, excluded from the core statistics:**
- **Meituan and DiDi:** their FY2027E multiples sit on profits expected to roughly triple to quadruple after subsidy wars. DiDi is also an illiquid over-the-counter listing with stale consensus.
- **Instacart and Delivery Hero:** their prices are set by takeover offers.

**Basis.** NTM = FY2027E consensus. Enterprise value from stockanalysis.com. EBITDA is the companies' adjusted measure (MarketScreener consensus). Prices are the 25 Nov 2026 close [M][C].

| Company | Market cap ($bn) | EV/EBITDA LTM | EV/EBITDA NTM | P/E NTM | NTM revenue growth | NTM EBITDA margin |
|---|---|---|---|---|---|---|
| DoorDash | 72.6 | 19.9x | 14.2x | 21.8x | 27% | 23% |
| Lyft | 6.4 | 8.7x | 6.6x | 8.3x | 18% | 11% |
| Grab | 11.5 | 10.8x | 6.9x | 17.8x | 32% | 21% |
| Booking | 111.2 | 10.8x | 9.8x | 12.2x | 12% | 38% |
| Airbnb | 101.2 | 17.9x | 15.3x | 27.1x | 17% | 37% |
| **Maximum** | 111.2 | 19.9x | 15.3x | 27.1x | 32% | 38% |
| **75th percentile** | 101.2 | 17.9x | 14.2x | 21.8x | 27% | 37% |
| **Median** | 72.6 | 10.8x | **9.8x** | **17.8x** | 18% | 23% |
| **25th percentile** | 11.5 | 10.8x | 6.9x | 12.2x | 17% | 21% |
| **Minimum** | 6.4 | 8.7x | 6.6x | 8.3x | 12% | 11% |
| *Median incl. Meituan and DiDi* | | | *7.6x* | *14.4x* | | |
| Uber (market price, consensus) | 135.5 | 13.0x | 10.0x | 15.0x | 18% | 21% |

**Note on the growth column.** Growth is consensus FY27E revenue over LTM revenue, so it runs above the FY26→27 rate (Uber FY27E/FY26E is +16%).

**Applying the multiples to Uber:**
- **Earnings base:** Uber 2027E adjusted EBITDA excluding Delivery Hero, $13.95bn, and 2027E non-GAAP EPS of $4.17. Both are the model base case.
- **Equity bridge at 30 Sep 2026:**

  | $bn | Value |
  |---|---|
  | Net debt | −5.6 |
  | Minority interests | −1.3 |
  | Equity stakes | +8.0 |
  | 36.5% Delivery Hero stake already owned, at the €41.50 offer value | +5.4 |

  The shares being tendered are bought at that same price, so they neither add nor remove value at closing [J].

| $/share | 25th pct | Median | 75th pct |
|---|---|---|---|
| EV / NTM EBITDA | 50 | 70 | 100 |
| P / NTM EPS | 51 | 74 | 91 |
| **Comps value** | **50** | **72** | **95** |

**No premium or discount applied [J].** Uber sits at the median on growth (+18% vs 18%) and on EBITDA margin (21% vs 23%).

Two factors pull in opposite directions:
- **For a premium:** Uber's global #1 position in Mobility and its cash generation (FCF ~ EBITDA).
- **For a discount:** a robotaxi risk the peers do not share to the same degree.

**Today's price on these bases [J]:** 9.3x 2027E EBITDA and 15.9x P/E, below the core median on P/E.

---

## 3. Precedent transactions (cross-check, not weighted)

Uber is a buyer, not a takeover target, so control multiples are a reference point only.

| Announced | Target → acquirer | EV ($bn) | EV / GOV | EV / EBITDA | Premium |
|---|---|---|---|---|---|
| Jul 2026 | Delivery Hero → Uber | 17.5 | 0.31x | 17.0x FY25 (~7.8x incl. synergies) | +108% vs unaffected; ~34% vs pre-July average |
| Oct 2026 | Instacart → DoorDash | 16.1 | 0.39x | 12.8x LTM (~9.1x incl. synergies) | +26% |
| Apr 2025 | Deliveroo → DoorDash | 3.2 | 0.32x | 18.5x FY24 | +44% |
| Feb 2025 | Just Eat Takeaway → Prosus | 4.3 | 0.22x | 13.1x FY24 | +63% |
| May 2025 | Trendyol Go → Uber | 0.8 | 0.41x | n/a | private |
| Apr 2025 | FreeNow → Lyft | 0.2 | 0.17x | n/a | private |
| Nov 2024 | Grubhub → Wonder | 0.65 | 0.08x | ~4x | distressed |
| Jun 2020 | Grubhub → Just Eat Takeaway | 7.3 | 1.24x | ~39x | +30% |
| Nov 2021 | Wolt → DoorDash | 8.1 | 3.2x | n/a | private |
| Jul 2020 | Postmates → Uber | 2.65 | ~1.0x | n/a | private |
| Oct 2026 | ezCater → Uber | 2.3 | ≤0.92x | n/a | private |
| **Median** | | | **0.39x** | **15.1x** | |

All multiples are as computed by the research agent from disclosed deal values and results, at deal-time exchange rates (1 src for several) [J].

**What the deals tell us [J]:**
- **Uber at control multiples:** 15.1x LTM adjusted EBITDA ($10.75bn) gives **$82/share** (25th–75th percentile: $71–98).
- **Scaled, profitable delivery deals** cluster at 0.3–0.4x order value and 13–18x EBITDA before synergies.

**Implied value of Mobility [J]:**

| Step | $bn |
|---|---|
| Uber Delivery at 0.27–0.39x its LTM bookings of $107bn | 28–42 |
| Uber's market EV excluding stakes | ~129 |
| **Left for Mobility and Freight** | **~87–101** |

That is roughly **8–9x 2027E Mobility segment operating income** ($11.0bn, measured after stock pay and depreciation). DoorDash trades at 14x EBITDA. The market is pricing Mobility as a business in decline.

---

## 4. Valuation summary and football field

| Method | Low | Base | High | Weight |
|---|---|---|---|---|
| DCF (WACC ±0.5pt, g ±0.5pt) | $101 | **$115** | $134 | 50% |
| Trading comparables (25th–75th pct) | $50 | **$72** | $95 | 50% |
| Scenario DCF (bear / weighted / bull) | $45 | $110 | $163 | — |
| Precedent EV/EBITDA | $71 | $82 | $98 | — |
| Sell-side targets [C] | $70 | $98 | $150 | — |
| 52-week range [M] | $63.29 | $66.35 (now) | $92.78 | — |
| **Weighted fair value** | | **$93.52 → target $94** | | |

The bar chart sits on the Valuation Summary tab. Task 4 will draw the final chart with the target and price lines.

**Sanity checks:**

| Check | Result | Comment [J] |
|---|---|---|
| Terminal value share of EV | 56.5% | Inside the <70% guide, thanks to the fade stage |
| WACC | 9.8% | Mid-range for a large-cap platform. The market prices a December Fed hike [M]; +1pt of WACC still gives ~$99 |
| Target-implied EV / 2027E EBITDA | 13.4x | Above the core median (9.8x). Below Uber's ~16x at the start of 2026, and near its ~12–13x range since mid-2026 [M] |
| Target-implied P/E | 22.5x 2027E; 17.0x 2028E | In 12 months the forward year is 2028: 17x vs a 19x 5-year average [M] |
| Target-implied 2027E FCF yield | 7.1% | Uber definition of FCF. ~10% at today's price |
| Market-implied exit multiple / perpetual growth | 5.4x 2031E EBITDA / −1.9% a year | What $66 requires if the base-case cash flows to 2031 are right |
| Probability-weighted DCF vs target | +16.5% | The target is below the risk-weighted DCF, a conservative blend |

**Exchange rate.** EUR/USD is now ~1.10 against 1.14 in the model. Updating it would move the Delivery Hero figures by ~4% and the value per share by under $0.50 [J]. The Task 2 inputs are left unchanged for consistency between the two files.

---

## 5. Recommendation: BUY, 12-month target $94

1. **Valuation gives a margin of safety against everything but the Bear case.**
   - Every DCF sensitivity cell is above the price.
   - The comps median is above it too ($72).
   - The probability-weighted DCF ($110) is 65% higher.
2. **The debate is binary, and the price leans to the bad outcome.**
   - If AVs disintermediate Uber, value is around $45.
   - If Uber becomes the main way robotaxis are booked, value is around $163.
   - At $66 the market implies about a 70% chance of the Bear outcome [J]. That is too pessimistic for a company that grew Mobility bookings 17% in Q3 2026, had more than 30 AV partners and expects ~700 driverless vehicles on its network by year-end [R].
3. **Cash generation funds the transition.**
   - About $10bn a year of FCF and investment-grade ratings pay for AV partnerships and Delivery Hero (leverage peaks at 1.4x).
   - Buybacks still resume in the model from 2028 (75% of FCF).

**How this fits your process [J].**
- The [[market/idea-generation 2026-11-21|21 Nov fallen-quality screen]] rejected Uber on ROIC (7.7%) and robotaxi risk.
- Task 2 found ROIC of 16% on a broad definition and 45% on operating capital for FY2025.
- The robotaxi risk is real, and it is where the downside sits.
- Uber passes as a *value* idea with a known binary risk, rather than as the steady compounder the screen looks for. Position size should reflect the $45 Bear value.

---

## 6. Catalysts (next 12 months)

| Date | Catalyst | What to watch |
|---|---|---|
| 2 Dec 2026 | EU Platform Work Directive transposition deadline | National laws; Germany is pushing direct employment of couriers [M] |
| ~3 Feb 2027 (est.) | Q4-26 results and 2027 outlook | First year without adjusted EBITDA guidance. Q4 guide: bookings $63.25–65.25bn, EPS $0.95–0.99 [R]. Whether 2027 EPS growth reaches the ~30% consensus |
| End-2026 to 2027 | AV proof points | ~700 driverless vehicles on Uber by year-end, >2,000 in 2027; Nuro/Lucid Bay Area launch; Zoox in Los Angeles (mid-2027); any disclosure of AV trips and utilisation |
| H2 2027 | Delivery Hero closing | EU review of both the Uber and SSW legs; €700m break fee if blocked (1 src); detail on the >$1.2bn synergy plan |
| 2027 | Capital return | ~$15bn of buyback authorisation left; the pace once deal funding is in place |
| 26 Jan 2027 / ongoing | Legal clean-up | FTC Uber One settlement conference (trial Sep 2027, 1 src); possible global settlement of the sexual-assault MDL (~5,000 claims) |

---

## 7. Risks to the target

| Risk | Direction | Likelihood / impact [J] |
|---|---|---|
| **Robotaxi disintermediation.** Waymo goes to its own app in Austin/Atlanta from Jan 2028; Tesla targets unsupervised owner cars in Q2 2027 | Down | Medium / high: the Bear case is $45 (−32%) |
| **Delivery competition.** DoorDash + Instacart in the US; Meituan's Keeta in the Gulf (Delivery Hero's talabat markets) | Down | High / medium: each −1pt on Delivery margin (all years) ≈ −$11/share on the DCF [J, rough] |
| **Deal execution and regulation.** EU review of Delivery Hero; integration of four large acquisitions | Down | Medium / medium |
| **Legal and regulatory costs.** Sexual-assault MDL, EU PWD, UK VAT on full fares from 2 Jan 2028 | Down | High that costs occur / low–medium per item |
| **Rates.** 10-year Treasury at 4.85% and a December hike priced in | Down | +1pt of WACC ≈ −$16/share on the DCF (−$8 on the target) |
| **Faster AV ramp on Uber, or buybacks resuming early** | Up | Bull case $163 |

---

## Sources

**Market data and consensus** (accessed 27 Nov 2026; prices at the 25 Nov close)
- stockanalysis.com: [statistics](https://stockanalysis.com/stocks/uber/statistics/) and [forecast](https://stockanalysis.com/stocks/uber/forecast/) pages for each company (UBER, DASH, LYFT, GRAB, BKNG, ABNB, CART, DIDIY, 3690.HK, DHER).
- MarketScreener valuation pages for consensus adjusted EBITDA, e.g. [Uber](https://www.marketscreener.com/quote/stock/UBER-TECHNOLOGIES-INC-57860975/valuation/).
- FX rates: [x-rates.com](https://www.x-rates.com/historical/?from=USD&amount=1&date=2026-11-25), 25 Nov 2026.
- Uber's valuation history and broker targets: TIKR, [UBS](https://www.tikr.com/blog/uber-stock-has-disappointed-for-a-year-why-ubs-still-sees-59-upside) and [Evercore](https://www.tikr.com/blog/evercore-isis-150-target-says-ubers-selloff-went-too-far) write-ups (Nov 2026); [Finviz](https://finviz.com/quote.ashx?t=UBER).

**Rates and risk**
- [US Treasury daily yield curve](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value_month=202611), 25 Nov 2026.
- [Damodaran implied ERP](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/home.htm), 1 Nov 2026.
- Corporate bond index yields, 24 Nov 2026: [ICE BofA BBB](https://fred.stlouisfed.org/series/BAMLC0A4CBBBEY) and [ICE BofA A](https://fred.stlouisfed.org/series/BAMLC0A3CAEY).
- Uber bond quotes: [TradingView](https://in.tradingview.com/symbols/SWB-UT8/bonds) (undated quotes).
- Ratings: [S&P BBB+ (BondbloX)](https://bondblox.com/news/uber-upgraded-to-bbb-by-sp); [Fitch on the euro notes (fi-desk)](https://www.fi-desk.com/uber-issues-first-euro-debt/).

**Deals**
- Delivery Hero: [Uber's offer release](https://investor.uber.com/news-events/news/press-release-details/2026/Uber-Announces-Acquisition-Offer-for-Delivery-Hero/default.aspx); [~87.13% secured (Seeking Alpha via TradingView)](https://www.tradingview.com/news/seekingalpha:8f10b32af094b:0-uber-secures-87-13-stake-in-delivery-hero-following-takeover-offer/), 27 Nov 2026.
- [DoorDash Q3-26 release (Instacart terms)](https://www.sec.gov/Archives/edgar/data/0001792789/000179278926000062/proddashex991-pressrelease.htm).
- [Deliveroo](https://www.businesswire.com/news/home/20250505418218/en/DoorDash-Announces-Agreement-to-Acquire-Deliveroo/).
- [Just Eat Takeaway / Prosus](https://newsroom.justeattakeaway.com/en-WW/247234-just-eat-takeaway-com-and-prosus-agree-on-recommended-eur-20-30-per-share-all-cash-offer-equivalent-to-eur-4-1bn-for-100-of-the-shares/).
- Grubhub: [sale to Wonder (TechCrunch)](https://techcrunch.com/2024/11/12/just-eat-takeaway-sells-grubhub-to-wonder-for-650-million) and [2020 Just Eat Takeaway terms (SEC)](https://www.sec.gov/Archives/edgar/data/1594109/000095015720000739/form425.htm).
- [Wolt](https://ir.doordash.com/news/news-details/2021/DoorDash-Joins-Forces-with-Wolt).
- [Postmates (Uber 8-K)](https://www.sec.gov/Archives/edgar/data/1543151/000155278120000412/e20423_ex99-1.htm).
- [ezCater](https://www.freightwaves.com/news/uber-strikes-2-3b-deal-for-ezcater-as-freight-unit-adds-supply-chain-exec).

**Catalysts**
- EU Platform Work Directive: [Lewis Silkin](https://www.lewissilkin.com/insights/2026/11/13/the-eu-platform-work-directive-what-international-employers-need-to-know); Germany's draft law: [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2026/germany-moves-forward-on-transposing-the-eu-platform-work-directive).
- FTC Uber One case timeline: [OpenClassActions](https://openclassactions.com/lawsuits/consumer-protection/uber-one-subscription-class-action-lawsuit.php).
- Robotaxis: [Waymo ending exclusivity with Uber (TNW)](https://thenextweb.com/news/waymo-uber-exclusivity-ends-austin-atlanta-robotaxi); [Tesla unsupervised FSD target](https://tech-insider.org/tesla-unsupervised-fsd-q2-2027-robotaxi-zones-2026/).
- [UK VAT on private-hire operators (GOV.UK)](https://www.gov.uk/government/publications/vat-supply-of-certain-passenger-transport-services-through-agents/vat-treatment-of-private-hire-vehicle-operators).

Model sources are listed in the [[companies/Uber/initiating-coverage task2 2026-11-27|Task 2 note]].

---

## Leads from the vault

- [[companies/Uber/initiating-coverage task2 2026-11-27|Task 2: financial model]]: the cash flows, scenarios and equity-bridge items. It also flagged the Delivery Hero and ezCater costs and the AV-investment question for this task.
- [[companies/Uber/initiating-coverage task1 2026-11-25|Task 1: company research]]: the robotaxi and delivery-competition analysis behind the scenario weights and the risk table.
- [[market/idea-generation 2026-11-21|Idea generation (21 Nov)]]:
  - Its "implied growth ≈ 9% − FCF yield" shortcut led to the market-implied growth check (section 4). The shortcut gives ~1.3% for Uber; the full DCF gives −1.9% after 2031.
  - Its ROIC-based rejection is addressed in section 5.
- [[financedata/2026-09-29 - Il explose tout|FinanceData: Uber, CEO buying (29 Sep)]]: the insider purchase prices ($70.96 CEO, $75.83 COO) used as a reference above the current price.
- [[bourseko/2026-08-20 - T2 2026 les mouvements des supers investisseurs anglo-saxons|Bourseko: superinvestor moves, Q2 2026]]: Pershing Square and Fundsmith built their stakes around $72 a share (13F values at 30 Jun). Both are below cost at $66, which matters for possible selling pressure [J].
