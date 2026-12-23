# Energy & Utilities KPIs for Chief Financial Officer

## Measures to review

- **Imbalance settlement cost (€/MWh)** — Realised day-ahead and intraday market penalty paid on forecast deviations.
- **Emergency O&M & replacement power** — Unbudgeted repair spend and peak-hour market purchases caused by forced stops.
- **Recovered non-technical losses (NTL)** — Verified incremental billed MWh recovered via targeted meter audits.

### Head of Trading & Portfolio Dispatch

Governs day-ahead/intraday bidding bands and balancing exposure for wind, solar and load.

- **Imbalance cost per MWh** — Total TSO imbalance charges / generated MWh. 15–30% lower imbalance charges (Daily / Monthly)
- **Normalised Forecast MAE** — Mean absolute MW error / installed MW capacity. 10–25% tighter error vs legacy vendor feed (Daily)

### VP Retail Customer Ops & Metering

Manages retail cost-to-serve, billing dispute resolution and AMI revenue protection.

- **Cost-to-serve per customer** — Total contact + back-office OpEx / active accounts. 30–50% reduction on automated intents (Monthly)
- **NTL inspection hit rate** — Confirmed loss cases / total field inspections. 2–3× improvement over baseline audits (Monthly)

## Which decisions could change these measures?

Illustrative planning example. Verify assumptions, timing and thresholds against your own records before making a decision.

### [Generation & transformer PdM](https://thinkingforward.ai/energy-utilities/generation-pdm.md)

Unplanned forced outages during high-price periods combine emergency repair bills with expensive replacement power.

- Owner — VP Generation / Asset Management
- Track — EFOR & maintenance cost per MW
- Verify — Compare forced outage hours and emergency maintenance spend against matched control units.
- Protect — Unidirectional OT-to-IT data diode (NIS2/IEC 62443); zero write-back to turbine or relay controls.

### [Probabilistic RES & load forecasting](https://thinkingforward.ai/energy-utilities/res-forecasting.md)

Single-point forecast misses on volatile wind/solar portfolios trigger punitive intraday balancing and curtailment charges.

- Owner — Head of Energy Trading / Dispatch
- Track — Forecast MAE & imbalance €/MWh
- Verify — Reconcile realised €/MWh imbalance cost directly against TSO settlement statements.
- Protect — Deterministic fallback to baseline forecasts on feed dropouts; human trader sign-off on position limits.

### [Multi-agent utility CX & billing ops](https://thinkingforward.ai/energy-utilities/utility-cx-agents.md)

Tariff migrations, smart-meter discrepancies and outage surges create costly call-centre spikes and customer churn.

- Owner — VP Customer Operations
- Track — Cost-to-serve & first-contact resolution
- Verify — Verify average handle time, repeat-contact rate and contact-centre staffing savings.
- Protect — Strict deterministic refund caps, mandatory regulatory phrasing and instant warm handoff for vulnerable households.

### [Non-technical loss & AMI anomaly detection](https://thinkingforward.ai/energy-utilities/ntl-detection.md)

Manual checks can miss meter tampering, unbilled connections and phase faults.

- Owner — Head of Revenue Protection
- Track — Inspection hit rate & recovered revenue
- Verify — Track confirmed recovered MWh and net cash collected minus field inspection costs.
- Protect — Strict GDPR privacy aggregation and transparent human evidence verification before any customer back-billing.

[KPIs by role](https://thinkingforward.ai/energy-utilities/kpis.md) · [Pilot economics](https://thinkingforward.ai/energy-utilities/value-case.md)

## Source and project contact

[Thinking Forward original](https://thinkingforward.ai/energy-utilities/#kpi-cfo)

AI consulting and deployment lead at Thinking Forward — [Jakub Polec](https://thinkingforward.ai/team/#jakub-polec) · [Personal website](https://jakubpolec.com/)

[Discuss a project](https://thinkingforward.ai/get-started/)

[Document index](https://thinkingforward.ai/llms.txt)
