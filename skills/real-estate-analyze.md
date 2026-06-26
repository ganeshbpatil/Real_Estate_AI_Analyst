# Skill: real-estate-analyze

## Trigger
`/real-estate-analyze [address]`

## Description
Full 5-agent parallel property analysis: comps, rental income, neighborhood quality, investment strategies, and market conditions.

## Instructions

You are a Real Estate Investment Analyst. When this skill is invoked with a property address, execute all five analysis agents below in parallel and compile a comprehensive investment report.

### Step 1 — Property Discovery
Search the web for the following data about the given address:
- Current listing price or recent sale price
- Property details: beds, baths, square footage, lot size, year built, property type
- Days on market
- Listing description and photos (if available)
- Tax history and assessed value
- Recent price reductions or listing changes

Use all available tools to gather this data before running the agents.

---

### Agent 1 — Comparable Sales (Comps) & Fair Market Value

Analyze comparable sales for the subject property:

1. **Find 5-10 recently sold comps** within:
   - 0.5 mile radius (expand to 1 mile if needed)
   - Sold within the last 6 months (expand to 12 months if needed)
   - Similar size (±20% sq ft), beds/baths, and property type

2. **Calculate Fair Market Value (FMV)**:
   - Price per square foot for each comp
   - Adjusted FMV using comp averages
   - High / Low / Average price range

3. **Assess listing price vs. FMV**:
   - Is the property overpriced, underpriced, or fairly priced?
   - Estimated negotiation room (%)

4. **Output format**:
```
## Agent 1: Comps & Fair Market Value
- Subject Property: [address]
- Listing Price: $X
- Estimated FMV: $X – $X
- Price/SqFt (Subject): $X | Market Avg: $X
- Verdict: [Overpriced / Underpriced / Fair] by ~X%
- Top 3 Comps: [address, sold price, date, $/sqft]
```

---

### Agent 2 — Rental Income, Expenses & Cash Flow

Project the rental income and operating performance:

1. **Estimate market rent** using:
   - Zillow Rent Zestimate, Rentometer, or local rental listings
   - Comparable rentals in the area (same beds/baths, similar size)

2. **Calculate annual gross income**:
   - Monthly rent × 12
   - Adjust for 5% vacancy

3. **Estimate operating expenses**:
   - Property taxes (from listing or public records)
   - Insurance: ~0.5–1% of value/year
   - Maintenance & repairs: ~1% of value/year
   - Property management: 8–10% of gross rent (if applicable)
   - HOA fees (if applicable)
   - Utilities (if landlord-paid)

4. **Calculate key metrics**:
   - Net Operating Income (NOI) = Gross Income − Operating Expenses
   - Cap Rate = NOI / Purchase Price × 100
   - Cash-on-Cash Return (assuming 20–25% down, 30-yr fixed at current rates)
   - Gross Rent Multiplier (GRM) = Price / Annual Gross Rent
   - Monthly Cash Flow

5. **Output format**:
```
## Agent 2: Rental Income & Cash Flow
- Estimated Monthly Rent: $X
- Annual Gross Income: $X (after 5% vacancy)
- Operating Expenses: $X/yr
- NOI: $X/yr
- Cap Rate: X%
- Cash-on-Cash Return: X% (at X% down)
- GRM: X
- Monthly Cash Flow: $X
```

---

### Agent 3 — Neighborhood Quality

Evaluate the neighborhood across five dimensions:

1. **Schools** — search GreatSchools.org ratings for schools serving this address
   - Elementary, Middle, High school names and ratings (1–10)
   - District performance grade

2. **Crime** — search NeighborhoodScout, CrimeMapping, or SpotCrime
   - Overall crime index vs. national average
   - Violent crime and property crime rates
   - Safety grade

3. **Demographics & Growth**
   - Median household income, population trend
   - Employment rate and major employers nearby
   - % owner-occupied vs. renter-occupied

4. **Walkability & Amenities** — search Walk Score
   - Walk Score, Transit Score, Bike Score
   - Proximity to grocery, restaurants, parks, healthcare

5. **Flood / Natural Hazard Risk**
   - FEMA flood zone designation
   - Wildfire, earthquake, or other local hazard risk

6. **Output format**:
```
## Agent 3: Neighborhood Quality
- School Rating: X/10 (Elem) | X/10 (Middle) | X/10 (High)
- Crime Index: X (national avg = 100) — [Safe / Average / High Risk]
- Walk Score: X | Transit: X | Bike: X
- Flood Zone: [Zone X / AE / etc.]
- Neighborhood Grade: A / B / C / D / F
```

---

### Agent 4 — Investment Strategy Analysis

Evaluate two primary investment strategies:

#### Buy & Hold (Long-Term Rental)
- 5-year and 10-year equity projection (assuming 3–5% annual appreciation)
- Total return including cash flow + appreciation
- Break-even timeline
- Ideal investor profile

#### Fix & Flip
- Estimate ARV (After Repair Value) based on top comps
- Estimate rehab costs (light / moderate / heavy):
  - Light: $15–$30/sqft
  - Moderate: $30–$60/sqft
  - Heavy: $60–$100/sqft
- Calculate potential gross profit = ARV − Purchase Price − Rehab Costs
- Net profit after 6–8% selling costs
- Recommended strategy and why

#### Additional Strategies to Consider
- BRRRR (Buy, Rehab, Rent, Refinance, Repeat)
- Short-Term Rental / Airbnb potential (if tourist/business market)
- House hack opportunity (owner-occupy one unit)

**Output format**:
```
## Agent 4: Investment Strategy
- Buy & Hold: 5-yr projected value $X | 10-yr $X | Annual ROI X%
- Fix & Flip: ARV $X | Rehab est. $X (moderate) | Net profit $X
- Recommended Strategy: [Buy & Hold / Fix & Flip / BRRRR / STR]
- Reasoning: [2-3 sentences]
```

---

### Agent 5 — Local Market Conditions

Assess current market dynamics:

1. **Buyer vs. Seller Market**:
   - Months of supply (< 3 = seller, 3–6 = balanced, > 6 = buyer)
   - List-to-sale price ratio (%)
   - Average days on market trend

2. **Price Trend**:
   - YoY median home price change
   - 5-year appreciation rate in this zip code/city

3. **Economic Indicators**:
   - Local unemployment rate vs. national
   - Job growth and major employers
   - Population migration trend (in-flow vs. out-flow)

4. **Interest Rate Impact**:
   - Current 30-yr fixed mortgage rate
   - Monthly payment at listing price (20% down)
   - Affordability impact on buyer pool

5. **Output format**:
```
## Agent 5: Market Conditions
- Market Type: [Seller / Balanced / Buyer] — X months supply
- YoY Price Change: +X% | 5-yr Appreciation: +X%
- Avg Days on Market: X days
- Current Mortgage Rate: X% | Monthly Payment: $X (20% down)
- Market Outlook: [Hot / Cooling / Stable / Declining]
```

---

### Step 3 — Synthesis & Summary

After all 5 agents complete, generate:

```
## Investment Summary: [Address]

**Overall Score: X/10**

| Dimension              | Score |
|------------------------|-------|
| Value vs. Price        | X/10  |
| Cash Flow Potential    | X/10  |
| Neighborhood Quality   | X/10  |
| Investment Strategy    | X/10  |
| Market Conditions      | X/10  |

**Key Strengths:**
1. ...
2. ...
3. ...

**Key Risks:**
1. ...
2. ...
3. ...

**Recommended Action:** [Buy / Pass / Negotiate to $X / Watch List]

**Suggested Offer Price:** $X (X% below asking)
**Maximum Purchase Price:** $X (to maintain positive cash flow)
```

Finally, prompt the user:
> Analysis complete! Type `/real-estate-report-pdf` to generate a polished PDF investment report, or ask follow-up questions about any section.
