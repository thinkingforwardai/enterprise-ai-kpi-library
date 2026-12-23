# Energy & Utilities KPIs for Chief Operating Officer

## Measures to review

- **Equivalent Forced Outage Rate (EFOR)** — Share of generation capacity unavailable due to unplanned equipment failure.
- **SAIDI & SAIFI continuity indices** — Average interruption duration and frequency per connected customer.
- **Field crew utilisation & first-time fix** — Completed work orders per shift and avoidance of contractor overtime.

### VP Generation & Asset Reliability

Schedules condition-based maintenance windows before forced outages hit peak dispatch.

- **Equivalent Forced Outage Rate (EFOR)** — Forced outage MWh / (available + forced outage MWh). 20–40% reduction on monitored units (Monthly)
- **Alert lead time & false-alarm rate** — Days from validated anomaly to scheduled intervention. 14–45 days lead time; <10% nuisance alerts (Weekly)

### Head of Grid & Field Operations

Allocates vegetation trim, feeder patrol and storm restoration crews across distribution territories.

- **SAIDI / SAIFI minutes** — Total customer interruption minutes / total customers. 15–30% reduction on targeted feeders (Monthly / Quarterly)
- **Field first-time fix rate** — Work orders resolved on first visit / total orders. +8–15% first-time fix lift (Weekly)

## Which decisions could change these measures?

Illustrative planning example. Verify assumptions, timing and thresholds against your own records before making a decision.

### [Generation & transformer PdM](https://thinkingforward.ai/energy-utilities/generation-pdm.md)

Unplanned forced outages during high-price periods combine emergency repair bills with expensive replacement power.

- Owner — VP Generation / Asset Management
- Track — EFOR & maintenance cost per MW
- Verify — Compare forced outage hours and emergency maintenance spend against matched control units.
- Protect — Unidirectional OT-to-IT data diode (NIS2/IEC 62443); zero write-back to turbine or relay controls.

### [Grid vegetation & SAIDI risk prediction](https://thinkingforward.ai/energy-utilities/grid-reliability.md)

Calendar-based vegetation trimming and manual fault patrols leave fragile spans exposed, driving regulatory SAIDI penalties.

- Owner — Head of Grid Operations
- Track — SAIDI / SAIFI & vegetation O&M spend
- Verify — Measure weather-normalised feeder outage frequency and contractor spend per km trimmed.
- Protect — Field crew safety overrides and full traceability for energy regulator O&M justification.

### [Computer-vision line & blade inspection](https://thinkingforward.ai/energy-utilities/drone-vision.md)

Engineers spend thousands of hours reviewing raw drone and helicopter photos of transmission towers, solar arrays and wind blades.

- Owner — Head of Asset Inspection
- Track — Inspection cost per km/MW & defect capture
- Verify — Measure engineer review hours per 100 km inspected and verified critical defects caught.
- Protect — Qualified engineers review every Class-1 critical severity flag before generating live-line work orders.

### [Field-service & crew routing optimisation](https://thinkingforward.ai/energy-utilities/field-dispatch.md)

Suboptimal daily crew routing and missing spares cause low first-time fix rates, excess windshield time and contractor overflow.

- Owner — VP Field Operations
- Track — Jobs per shift & overtime hours
- Verify — Compare completed jobs per crew-day, fuel/drive miles and contractor overflow invoices.
- Protect — Hard constraints for working-time directives, switching safety certification and emergency outage overrides.

### [Thermal heat-rate & combustion advisory](https://thinkingforward.ai/energy-utilities/heat-rate-opt.md)

Ambient shifts, fouling and load swings push thermal and CHP plants off optimal heat rate, wasting fuel and carbon allowances.

- Owner — Plant Operations Director
- Track — Net heat rate (kJ/kWh) & EU ETS cost
- Verify — Measure fuel consumed per net MWh on load- and ambient-normalised operating hours.
- Protect — Advisory operator display only (open-loop); hard DCS interlocks enforce emission and boiler safety envelopes.

[KPIs by role](https://thinkingforward.ai/energy-utilities/kpis.md) · [Pilot economics](https://thinkingforward.ai/energy-utilities/value-case.md)

## Source and project contact

[Thinking Forward original](https://thinkingforward.ai/energy-utilities/#kpi-coo)

AI consulting and deployment lead at Thinking Forward — [Jakub Polec](https://thinkingforward.ai/team/#jakub-polec) · [Personal website](https://jakubpolec.com/)

[Discuss a project](https://thinkingforward.ai/get-started/)

[Document index](https://thinkingforward.ai/llms.txt)
