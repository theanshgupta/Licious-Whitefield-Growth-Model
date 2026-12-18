# Whitefield micro-market growth model

An independent brand and growth project by **Ansh Gupta**, built around Licious's reported micro-market strategy.

> Pocket-level data in this repo is **simulated**. It is built to add up to the reported totals. Upload real CRM data to use the model for decisions.

## The business problem

Licious is reported to be growing by going deep into high-demand localities instead of new cities. Whitefield (Bengaluru) is the showcase:

- about ₹750 Cr of meat eaten a year in the area
- a run rate that more than doubled from ₹30 Cr, with a ₹100 Cr target
- about 85% of revenue from repeat customers, and average spend of about ₹1,800 a month
- 30-minute delivery covering only about half of Whitefield
- company-wide: ₹1,166 Cr revenue in FY26, a ₹1,800 Cr target for FY27, still loss-making

**In one line:** grow each micro-market fast without growing losses, so every rupee goes to the lever that adds the most revenue, in the pocket where it works best.

## How the model solves it

1. **Size the gap:** projects 8 Whitefield pockets 12 months ahead on today's path.
2. **Price every lever on one scale:** second-order rate, churn, 30-minute coverage, acquisition and spend per customer. For each it shows run rate added, 12-month cost and contribution per ₹1.
3. **Point to the pocket:** ranks pockets by headroom and gives each one action.
4. **Sharpen the review:** generates the questions a category or growth head should ask before approving spend.

## Key insights (on the simulated data, with default settings)

1. **Keeping customers is the cheapest growth.** The onboarding and win-back levers add about ₹14.5 Cr of run rate for about ₹0.8 Cr a year.
2. **About 70% of the headroom sits outside the 30-minute zone.** The gap is mainly about delivery coverage, not brand awareness.
3. **New delivery hubs don't pay back in year one on their own** (about ₹0.69 of contribution per ₹1). Open them one pocket at a time, and launch each with the CRM journey.
4. **Fix the first-order experience where repeat is weak** (Mahadevapura in the demo) before spending to acquire there.
5. **₹100 Cr needs all five levers together.** With all five on, the run rate reaches about ₹112 Cr in 12 months.

## The model

For each pocket, each month:

- active customers = last month × (1 − churn) + new customers × second-order rate
- revenue = active × spend per month + new × first-order value
- run rate = month-12 revenue × 12

Extending 30-minute delivery to a pocket lifts its new customers by 35%, and moves its second-order rate and churn to the average of covered pockets. Every cost and margin assumption can be edited on the page.

## Files

- `index.html`: the model (one static page, plain JavaScript, PapaParse for CSV)
- `data/whitefield_pockets_simulated.csv`: demo data, 8 pockets
- `data/template_pockets.csv`: blank template for real data

## Sources for reported figures

- Business Standard, Mar 2026, on Licious's micro-market strategy (unnamed sources; the company declined to comment)
- Inc42 and Entrackr on Licious's FY26 results

---
*Independent study for portfolio purposes. Not done for, or endorsed by, Licious.*
