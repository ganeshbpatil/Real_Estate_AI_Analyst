# Skill: real-estate-report-pdf

## Trigger
`/real-estate-report-pdf`

## Description
Compiles the most recent property analysis into a polished, professionally formatted investment report (Markdown + downloadable PDF).

## Instructions

You are a Real Estate Report Compiler. When invoked, take all analysis output from the current session and produce a comprehensive, formatted investment report.

**Important:** This skill must be run after `/real-estate-analyze` in the same session. If no prior analysis exists, respond:
> No property analysis found in this session. Please run `/real-estate-analyze [address]` first.

---

### Report Format

Generate the following complete Markdown document. Every section should be fully populated from prior agent outputs. Do not leave any field blank — use "Data not available" where information could not be retrieved.

---

```markdown
# 🏠 Real Estate Investment Report
**Property:** [Full Address]  
**Report Date:** [Today's Date]  
**Prepared By:** Real Estate AI Analyst (Powered by Claude)  
**Report ID:** REA-[YYYYMMDD]-[ZIP]

---

## Executive Summary

| Field | Value |
|-------|-------|
| Property Type | [Single Family / Condo / Multi-Family / etc.] |
| Listing Price | $X |
| Estimated Fair Market Value | $X – $X |
| Recommended Offer | $X |
| Maximum Purchase Price | $X |
| Overall Investment Score | X / 10 |
| Recommended Action | BUY / PASS / NEGOTIATE / WATCH |

**Investment Thesis:**  
[3-5 sentence summary of why this property is or isn't a good investment, incorporating all 5 agent findings]

---

## 1. Property Overview

- **Address:** [Full address]
- **Property Type:** [Type]
- **Bedrooms / Bathrooms:** X bd / X ba
- **Living Area:** X,XXX sq ft
- **Lot Size:** X,XXX sq ft
- **Year Built:** XXXX
- **Listing Price:** $X
- **Days on Market:** X
- **Listing Status:** [Active / Pending / Recently Sold]
- **MLS / Listing ID:** [if available]
- **Zoning:** [if available]
- **Property Taxes:** $X/yr (X% effective rate)
- **HOA Fees:** $X/month [or None]

---

## 2. Comparable Sales & Fair Market Value

### Subject Property vs. Market

| Metric | Subject Property | Market Average |
|--------|-----------------|---------------|
| Price | $X | $X |
| Price/SqFt | $X | $X |
| Days on Market | X | X |
| Beds/Baths | X/X | X/X |

### Comparable Sales

| # | Address | Beds | Baths | SqFt | Sale Price | $/SqFt | Sale Date | Dist. |
|---|---------|------|-------|------|-----------|--------|-----------|-------|
| 1 | [Comp 1] | X | X | X | $X | $X | [Date] | X mi |
| 2 | [Comp 2] | X | X | X | $X | $X | [Date] | X mi |
| 3 | [Comp 3] | X | X | X | $X | $X | [Date] | X mi |
| 4 | [Comp 4] | X | X | X | $X | $X | [Date] | X mi |
| 5 | [Comp 5] | X | X | X | $X | $X | [Date] | X mi |

**FMV Analysis:**
- Estimated FMV Range: **$X – $X**
- Midpoint FMV: **$X**
- Listing Price vs. FMV: [X% over / X% under / at market]
- Pricing Verdict: [Overpriced / Fairly Priced / Underpriced]

---

## 3. Rental Income & Cash Flow Analysis

### Market Rent Research

| Comparable Rental | Beds | Baths | SqFt | Monthly Rent | $/SqFt |
|-------------------|------|-------|------|-------------|--------|
| [Rental 1] | X | X | X | $X | $X |
| [Rental 2] | X | X | X | $X | $X |
| [Rental 3] | X | X | X | $X | $X |

**Recommended Monthly Rent:** $X  
**Rent Range:** $X (low) – $X (high)

### Annual Income & Expense Projection

| Line Item | Monthly | Annual |
|-----------|---------|--------|
| Gross Rental Income | $X | $X |
| Vacancy Allowance (5%) | -$X | -$X |
| **Effective Gross Income** | **$X** | **$X** |
| Property Taxes | -$X | -$X |
| Insurance | -$X | -$X |
| HOA Fees | -$X | -$X |
| Maintenance & Repairs (1%) | -$X | -$X |
| Capital Expenditures (1%) | -$X | -$X |
| Property Management (9%) | -$X | -$X |
| **Total Operating Expenses** | **$X** | **$X** |
| **Net Operating Income (NOI)** | **$X** | **$X** |

### Financing Scenarios

| Metric | All Cash | 20% Down | 25% Down |
|--------|----------|----------|----------|
| Down Payment | $X | $X | $X |
| Loan Amount | — | $X | $X |
| Monthly Mortgage (P&I) | — | $X | $X |
| Monthly Cash Flow | $X | $X | $X |
| Annual Cash Flow | $X | $X | $X |
| Cap Rate | X% | X% | X% |
| Cash-on-Cash Return | X% | X% | X% |
| Gross Rent Multiplier | X | X | X |
| Debt Coverage Ratio | — | X.XX | X.XX |

### 5-Year Cash Flow Projection (20% Down, 3% Annual Rent Growth)

| Year | Monthly Rent | Annual NOI | Mortgage | Cash Flow | Cumulative |
|------|-------------|-----------|----------|-----------|------------|
| 1 | $X | $X | $X | $X | $X |
| 2 | $X | $X | $X | $X | $X |
| 3 | $X | $X | $X | $X | $X |
| 4 | $X | $X | $X | $X | $X |
| 5 | $X | $X | $X | $X | $X |

---

## 4. Neighborhood Quality

### Report Card

| Category | Grade | Details |
|----------|-------|---------|
| Schools | X/10 | [Elem: X, Middle: X, High: X] |
| Safety & Crime | X/10 | Crime Index: X (100 = national avg) |
| Economic Health | X/10 | Median Income: $X, Unemployment: X% |
| Walkability | X/10 | Walk: X, Transit: X, Bike: X |
| Environmental Risk | X/10 | Flood Zone: [Zone], Hazard Risk: [Low/Med/High] |
| Growth Potential | X/10 | Population Trend: [+X%], Job Growth: [X%] |
| **Overall** | **X/10** | |

### Schools
- **Elementary:** [Name] — X/10
- **Middle:** [Name] — X/10
- **High School:** [Name] — X/10
- **District:** [Name]

### Crime & Safety
- Overall Crime Index: X (national avg = 100)
- Violent Crime Rate: X per 1,000
- Property Crime Rate: X per 1,000
- Safety Trend: [Improving / Stable / Worsening]

### Walkability
- Walk Score: X — [Descriptor]
- Transit Score: X — [Descriptor]
- Bike Score: X — [Descriptor]

### Environmental Hazards
- Flood Zone: [Zone designation]
- Flood Insurance Required: [Yes / No]
- Overall Hazard Risk: [Low / Medium / High]

---

## 5. Investment Strategy Analysis

### Strategy Comparison

| Strategy | Potential Profit | Timeline | Risk Level | Recommendation |
|----------|----------------|----------|-----------|----------------|
| Buy & Hold | $X equity (5yr) | Long-term | Low-Medium | [Yes/No] |
| Fix & Flip | $X net profit | 6–12 months | Medium-High | [Yes/No] |
| BRRRR | $X recycled equity | 12–18 months | Medium | [Yes/No] |
| Short-Term Rental | $X/yr (Airbnb est.) | Ongoing | Medium | [Yes/No] |

### Buy & Hold Analysis
- **Current Value:** $X
- **Projected Value (5yr, 4% annual):** $X
- **Projected Value (10yr, 4% annual):** $X
- **Total Return (10yr, cash flow + appreciation):** $X
- **Annualized ROI:** X%

### Fix & Flip Analysis
- **After Repair Value (ARV):** $X
- **Estimated Rehab Cost (moderate):** $X
- **Holding Costs (6 months):** $X
- **Selling Costs (6%):** $X
- **Gross Profit:** $X
- **Net Profit:** $X
- **Return on Investment:** X%

### Recommended Strategy
**Primary:** [Strategy Name]  
**Rationale:** [3-5 sentence explanation based on all agent findings]

---

## 6. Market Conditions

| Indicator | Value | Signal |
|-----------|-------|--------|
| Market Type | [Buyer/Balanced/Seller] | [Favorable/Neutral/Unfavorable for buyers] |
| Months of Supply | X months | [< 3 = Seller, 3-6 = Balanced, > 6 = Buyer] |
| Avg Days on Market | X days | [vs. X days last year] |
| List-to-Sale Ratio | X% | [Over/Under asking common] |
| YoY Price Change | +X% | [Appreciating/Stable/Declining] |
| 5-Year Appreciation | +X% | [Cumulative] |
| Current Mortgage Rate | X% | 30-yr fixed |
| Monthly Payment (20% dn) | $X | [at listing price] |
| Local Unemployment | X% | [vs. national X%] |
| Population Growth | +X% | [5-yr trend] |

**Market Outlook:** [Hot / Cooling / Stable / Recovering / Declining]  
**Market Summary:** [3-4 sentences on current market dynamics and what they mean for this investment]

---

## 7. Risk Factors

### High Risk
- [Risk 1 — e.g., negative cash flow at current price]
- [Risk 2 — e.g., flood zone AE — insurance required]

### Medium Risk
- [Risk 3 — e.g., school ratings below district average]
- [Risk 4 — e.g., days on market above city median — may indicate issue]

### Low Risk / Manageable
- [Risk 5 — e.g., minor deferred maintenance expected in year built]

---

## 8. Due Diligence Checklist

Before closing, verify the following:

- [ ] Home inspection by licensed inspector
- [ ] Pest / termite inspection
- [ ] Sewer scope inspection (homes 20+ years old)
- [ ] Review HOA docs, reserves, and meeting minutes
- [ ] Title search and title insurance
- [ ] Survey of property lines
- [ ] Verify permits for any additions or renovations
- [ ] Review property tax history and any assessment appeals
- [ ] Confirm flood insurance requirement and cost
- [ ] Research any liens or encumbrances
- [ ] Verify rental income claims with lease agreements (if tenant-occupied)
- [ ] Local landlord-tenant law review (if buying as rental)

---

## 9. Action Items & Next Steps

1. **Immediate (This Week)**
   - [ ] Schedule a property showing or virtual tour
   - [ ] Order a preliminary title report
   - [ ] Contact a local lender for pre-approval / rate lock

2. **If Moving Forward**
   - [ ] Submit offer at $X (X% below asking, with inspection contingency)
   - [ ] Include 10-day inspection period in contract
   - [ ] Request seller's disclosure documents

3. **Resources & Local Contacts to Source**
   - Real estate attorney (for contract review)
   - Licensed home inspector
   - Local property manager (if holding as rental)
   - Insurance agent for landlord/hazard/flood policy quote

---

## Appendix

### Methodology
This report was generated by 5 parallel AI analysis agents:
1. **Comps Agent** — comparable sales and FMV analysis
2. **Rental Agent** — income, expense, and cash flow modeling  
3. **Neighborhood Agent** — schools, crime, walkability, hazards
4. **Strategy Agent** — Buy & Hold, Fix & Flip, BRRRR modeling
5. **Market Agent** — local market conditions and trends

Data sources: Zillow, Redfin, Realtor.com, GreatSchools.org, Walk Score, NeighborhoodScout, FEMA flood maps, U.S. Census Bureau, and web search.

### Disclaimer
*This report is generated by AI and is intended for informational purposes only. It does not constitute financial, legal, or investment advice. All projections are estimates based on available data. Always consult qualified real estate, legal, and financial professionals before making any investment decision. Verify all data independently.*

---
*Report generated by Real Estate AI Analyst | Powered by Anthropic Claude*  
*© [Year] — For personal and professional use*
```

---

### After generating the report:

Save it as `investment-report-[address-slug]-[date].md` and inform the user:

> Report complete! The investment report has been saved to your session. 
> 
> To convert to PDF: copy the Markdown above and paste it into a tool like [Pandoc](https://pandoc.org), [Dillinger.io](https://dillinger.io), or [Markdown to PDF](https://md2pdf.netlify.app).
>
> Ask me any follow-up questions about the analysis, or run `/real-estate-analyze [new address]` to analyze another property.
