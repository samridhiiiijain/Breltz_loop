# Breltz Loop

**Return Intelligence & Profitable Growth**

Breltz Loop is a unified workspace that helps Breltz Bags understand why products are returned, identify revenue losses, correct underlying problems and measure the effectiveness of interventions.

The prototype connects six business workflows using shared synthetic data, functional calculations and interactive decision-making tools.

## 1. Getting Started

Open `index.html` in a modern desktop browser.

- No installation, server, API key or internet connection is required.
- Use **Guided Demo** to explore an end-to-end business scenario.
- Use **Simulation Centre** to simulate incoming business events.
- Changes persist locally in the browser.
- Reset the demo to restore the original dataset.

## 2. Business Problem

Breltz Bags is a consumer backpack brand selling through its website, Amazon and Myntra. The company generated approximately ₹38 crore in revenue last financial year, with 40% annual growth. Despite this growth, its contribution margin has declined from 22% to 9%.


| Metric | Discovery-reported figures |
| --- | --- |
| Overall returns, including RTO | ~30% |
| Website customer-initiated returns | 21–22% |
| Myntra returns | ~31% |
| Amazon returns | 13–14% |
| COD RTO | 17–18% of COD orders |
| Monthly marketing expenditure | ₹45–48 lakh |
| Reverse pickup cost | ₹140–180 per order |

The problem is not simply high returns. Breltz lacks a connected feedback loop between marketing, product information, customer experience and return outcomes.

## 3. Root Cause Analysis

| Underlying cause | Evidence from discovery |
| --- | --- |
| Customer expectation mismatch | Complaints about capacity, laptop compatibility and colour; approximately 75–80% of Commuter returns are Grade A. |
| Incorrect marketing optimisation | Meta receives purchase events but not subsequent return outcomes through the existing workflow. |
| Inconsistent product communication | A 16-inch advertising claim conflicts with official 15.6-inch compatibility; Myntra reportedly retains outdated product information. |
| Lack of product governance | New advertising creatives are approved informally without Product-team verification. |
| Fragmented data | Orders, returns, advertisements and customer conversations are maintained across disconnected systems. |
| Poor feedback collection | Over half of returning customers select "Didn't like the product", while detailed complaints remain disconnected from return records. |
| Incomplete attribution | Only around 40% of Shopify orders have proper acquisition-source information. |
| COD delivery failures | High COD RTO persists, while introducing a blanket COD fee negatively affected conversion. |
| Unmeasured purchasing behaviour | Customers purchase multiple colour variants and return one; the independent impact of free returns remains unclear. |

Expectation mismatch is a strong initial hypothesis. However, the relative impact of each contributing factor requires validation using actual client data.


### Problem Prioritisation

I prioritised correcting known product discrepancies, establishing reliable return analysis and improving advertising measurement. These address identified evidence gaps and significant commercial losses.

Targeted RTO prevention and customer assistance follow, while stricter return policies and manufacturing changes require further validation to avoid negatively affecting growth.

## 4. Alternative Solutions Considered

| Alternative | Limitation as a standalone solution |
| --- | --- |
| Returns analytics dashboard | Identifies patterns but does not establish corrective ownership or prevent recurrence. |
| Return-adjusted marketing analytics | Improves advertising decisions but leaves product and customer experience issues unresolved. |
| Centralised data integration | Connects records but does not independently generate actionable decisions. |
| AI-powered feedback analysis | Structures complaints without necessarily addressing their underlying causes. |
| Customer-support chatbot | Intervenes after purchase but leaves inaccurate acquisition messages unresolved. |
| Catalogue audit and creative approval tool | Prevents misinformation but does not measure its commercial impact. |
| Improved product pages and surveys | Reduces information gaps but does not resolve fragmented historical data. |
| Targeted COD confirmation | Addresses delivery failures but not customer-initiated returns. |
| Stricter return policies | Could discourage unnecessary returns but negatively affect conversion and legitimate customers. |
| Manufacturing quality improvements | Addresses genuine defects but does not explain the high proportion of unused returns. |
| Automated advertising optimisation | Unsuitable initially due to incomplete attribution, missing cost data and read-only Meta access. |

**Why Breltz Loop?**

The problems span multiple departments and stages of the customer journey. Rather than selecting an isolated solution, Breltz Loop incorporates relevant capabilities into a shared investigation, prevention and measurement workflow.

## 5. Proposed Solution

| Page | Primary user | Purpose |
| --- | --- | --- |
| Business Overview | CEO | Monitor business health, revenue losses and priority findings. |
| Return Intelligence | Operations | Investigate returns, RTO, product performance and order journeys. |
| Growth Intelligence | Growth | Evaluate advertising performance after refunds and support spending decisions. |
| Product & Creative Audit | Product & Growth | Verify advertising claims, approve creatives and maintain catalogue consistency. |
| Customer Intelligence | Customer Experience | Analyse complaints, match orders, improve feedback and identify return intent. |
| Prevention & Actions | Department Leads | Implement corrective actions, prevent avoidable returns and measure outcomes. |

### Platform Workflow

```text
                  BUSINESS OVERVIEW
              Spot losses and priority issues
                           |
                           v
                 RETURN INTELLIGENCE
            Find patterns and inspect orders
                           |
               +-----------+-----------+
               |                       |
               v                       v
      GROWTH INTELLIGENCE      CUSTOMER INTELLIGENCE
      Review ad performance    Understand complaints
         after refunds         and identify help needed
               |                       |
               +-----------+-----------+
                           |
                           v
              PRODUCT & CREATIVE AUDIT
           Check claims, listings and corrections
                           |
                           v
                PREVENTION & ACTIONS
         Assign changes, review COD and assistance,
                 and measure later outcomes
                           |
                           v
              CEO REVIEWS BUSINESS OUTCOMES
```

Connect data → Identify problems → Investigate evidence → Verify causes → Assign corrective actions → Implement interventions → Measure outcomes.

### Example User Journey

1. The CEO identifies high Commuter returns.
2. Operations investigates returned orders and warehouse QC grades.
3. CX identifies laptop-fit complaints.
4. Growth examines associated advertising performance after refunds.
5. Product verifies the 16-inch versus 15.6-inch discrepancy.
6. Growth corrects the advertisement following Product approval.
7. Subsequent mature order cohorts are evaluated to assess improvement.

## 6. Technical Implementation & Scope

The prototype is implemented using HTML, CSS, vanilla JavaScript and browser localStorage.

### Data Sources

The synthetic dataset represents the six sources offered during discovery:

- Shopify
- Meta Ads — read-only
- Warehouse returns spreadsheet
- Freshdesk exports
- Amazon reports
- Myntra reports

### Functional Capabilities

- Shared data records and order matching.
- Return, RTO, retained revenue and refund-adjusted advertising calculations.
- Search, filtering, sorting, pagination and connected investigations.
- Rule-based complaint classification and product-claim verification.
- Creative approvals, corrective actions and customer assistance workflows.
- Simulated incoming events that update shared records.
- Persistent browser state.

### Implementation Decision

I selected a self-contained HTML prototype to prioritise business usability, technical feasibility and a complete demonstration without introducing unnecessary infrastructure complexity.

External integrations are simulated, while the underlying calculations, data relationships and interactions are functional within the prototype.


## 7. Success Metrics

| Metric | Baseline | Target |
| --- | --- | --- |
| Contribution margin | 9% | At least 18% within two quarters |
| Website customer-initiated returns | 21–22% | Below 12% within two quarters |
| COD RTO | 17–18% | Measurable reduction |
| Return-adjusted advertising efficiency | Unavailable | Establish baseline and improve |
| Actionable return-reason coverage | Limited | Increase specific, evidence-backed reasons |
| Order and advertising attribution | Incomplete | Improve reliable matching coverage |
| Reverse logistics expenditure | ₹140–180 per pickup | Reduce avoidable expenditure |

**Growth guardrails:** Monitor conversion, order volume, retained revenue, advertising expenditure and customer experience.

Interventions should be evaluated using comparable cohorts past the return window, rather than assuming that completing an action establishes improvement.

## 8. Assumptions & Limitations

- All transactional records and external integrations are synthetic.
- Rule-based analysis demonstrates proposed AI functionality; no live AI model is used.
- Missing or uncertain advertising attribution remains explicitly identified.
- Return-adjusted ROAS measures retained revenue efficiency, not actual profitability.
- Hypothetical improvements demonstrate the measurement approach, not achieved client results.

---

**Breltz Loop closes the feedback loop between customer acquisition, product promises, customer experience and return outcomes — helping teams move from understanding losses to preventing them.**
