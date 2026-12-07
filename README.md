# Renewal Risk Copilot

A churn-risk tool for Customer Success Managers at a field-service SaaS company. It ranks a book of business by renewal risk, explains each score in plain language, and drafts what the CSM needs before the renewal call: a save plan, an outreach email and a one-page business review.

**Live demo:** https://haydenandersondenver-create.github.io/renewal-risk-copilot/

> All accounts are fictional sample data.

## Why I built it

I spent five years at Housecall Pro in sales and customer success, most recently managing a team of 30+. The hardest part of renewals was rarely the call itself. It was spotting which accounts were slipping early enough to act, and then turning scattered signals into a plan. This tool is how I'd want a CSM's morning to start.

## What it does

- **Risk-ranked queue.** Every account gets a 0–100 health score. Accounts renewing within 45 days move up the queue because there's less time to act.
- **Explainable scores.** Each score lists the signals behind it and how many points each one cost, so a CSM can trust it and explain it to a manager.
- **Save plan.** Next steps ordered by urgency, such as fixing open tickets before selling anything, re-engaging after a long silence, or handling a competitive evaluation.
- **Outreach email.** A ready-to-send draft that matches the account's situation (at-risk check-in vs. growth conversation).
- **Business review.** Jobs completed, estimated revenue run through the app, estimated office hours saved, feature adoption and top recommendations.
- **Seasonality check.** Pool and landscaping accounts get flagged to compare with last year before a seasonal dip gets treated as churn.

## How the health score works

Each account starts at 100 and loses points for risk signals (clamped to 0–100):

| Signal | Rule | Max impact |
|---|---|---|
| Jobs booked trend | Last 2 months vs prior 2; 1 pt per 1% drop | −35 |
| Logins per week | Drop of 40%+ vs 3 months ago | −15 |
| Feature adoption | 6 pts per unused core feature (of 5) | −24 |
| Payments not live | Invoicing used, card payments off | −6 |
| Open support tickets | 5 pts each beyond the first | −15 |
| Last CSAT | Below 4 of 5 | −10 |
| CSM silence | No touch in 45+ days | −10 |
| Growth credit | Jobs up 10%+ | +5 |

**Tiers:** Healthy 75+, Watch 50–74, At risk under 50.

**Known limits:** the weights are hand-tuned from CSM practice, not trained on real churn outcomes. With real data, the next step would be fitting the weights against historical renewals.

## Run it

It's a single static HTML file with no build step and no dependencies. Open `index.html` in a browser, or view the live demo above.

## Ideas for next steps

- Load accounts from a CSV or CRM export instead of sample data
- Use an LLM to personalize emails and plans from free-text account notes
- Fit the score weights against historical renewal outcomes

## Related

- [Pipeline Copilot](https://github.com/haydenandersondenver-create/pipeline-copilot): the Account Executive side, covering lead prioritization, discovery prep, deal scoring and franchise deal planning

---

Built by [Hayden Anderson](https://www.linkedin.com/in/hayden-anderson-196a42140)
