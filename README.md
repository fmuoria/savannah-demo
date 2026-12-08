# Savannah pilot demo

This is a clickable walkthrough of the proposed 12-month predictive cash-pharmacy pilot between Savannah Inventory Partners and The Nairobi Hospital. It follows the Board and Technical Scoping Package and the pilot deck.

The repo holds two demos, each with a link at the top to switch to the other:

| Demo | Link | What it shows |
|---|---|---|
| The Nairobi Hospital pilot | `/` | The single-hospital, cash-pharmacy pilot in the scoping package (described below) |
| Platform overview | `/platform/` | The wider product: diagnoses and treatment demand, a Savannah credit line, a multi-hospital admin view, pooled buying and network-wide savings, using fictional hospitals |

**All figures are simulated, and no patient information is used.**

## Screens

The demo opens with the problem: $10.0M monthly revenue, of which 45% is pharmacy and 25% of pharmacy is paid in cash. Then it walks through seven steps.

1. **Integration (Head of ICT).** The data flow from the ERP, through the hospital-side edge filter that strips patient data, to Savannah and back as a draft PO. It lists the three endpoints (`GET /dispensing/cash-velocity`, `GET /inventory/stock-on-hand`, `POST /procurement/draft-po`), shows sample payloads and covers the 10–14 day sandbox-to-live plan.
2. **Formulary (Chief Pharmacist).** Cash SKUs scored on velocity, margin, lead time and expiry risk, a proposed 72-SKU Day-1 basket, and the seasonal demand signal from Savannah's 7-hospital dataset.
3. **Forecast.** Stockout-censored demand (the ERP logs zero while patients are turned away), a 5-day forecast, an accuracy backtest, expiry throttling and first-expiry-first-out alerts.
4. **Draft PO (Chief Pharmacist and Finance).** A 5-day draft PO totalling exactly the $140,977 float, how one line was sized, and the two-step approve-and-release flow with an audit log.
5. **Cash cycle (CFO).** The ring-fenced float revolving every 5, 7 or 10 days, and the monthly portal statement.
6. **Scorecard (Board).** The monthly Board health-economics scorecard: fill rate, stockouts, write-offs, forecast accuracy, inventory turns and liquidity, with 12-month cumulative scenarios of $3.73M, $2.70M and $1.89M.
7. **Phase 2 (Savannah admin).** The 7-hospital dataset network (5,447,075 anonymized datapoints) and an example of pooled buying.

## Pilot economics used

| Item | Value |
|---|---|
| Float | $140,977 |
| Sales per 5-day cycle | $187,500 (a 33% markup, or 24.8% gross margin) |
| Expiry and stockout savings | 8% of cost |
| Fee | 3% of transactions + 3% of verified savings |

These match slides 20–22 of the pilot deck.

## Using it

Use the **Next** and **Back** buttons or the arrow keys to move between screens. To open a screen directly, add `#step-1` to `#step-7` to the end of the URL.

The whole demo is one file, `index.html`, with no build step and no server.
