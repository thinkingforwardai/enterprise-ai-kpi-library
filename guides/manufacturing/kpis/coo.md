# Manufacturing KPIs for COO

Where can my team recover good output or avoid unnecessary work?

## Measures to review

- **Overall equipment effectiveness** — Availability × performance × quality × 100, with each factor expressed as a fraction. Rises when recovered machine time produces conforming units. (Daily · MES, SCADA)
- **Good throughput** — Conforming output ÷ elapsed production hours. Rises when the constrained line ships more units per production hour. (Daily · MES)

### Plant director

Compare available hours at the constrained machine before approving the next shift plan.

- **OEE availability** — Run time ÷ planned production time × 100. Rises as the line loses fewer hours to faults and transitions. (Shift · MES, historian)

## Which decisions could change these measures?

Illustrative planning example. Verify assumptions, timing and thresholds against your own records before making a decision.

### [Root-cause analysis](https://thinkingforward.ai/manufacturing/quality.md)

Another lot fails for a familiar reason. Quality reopens the complaint and production sorts the material again.

- Owner — Production manager
- Track — Scrap rate
- Verify — Compare subsequent matched lots. Deduct sorting costs and recovery credits, and count the same avoided loss only once.
- Protect — Customer quality. Fewer scrapped parts must not create extra rework or customer complaints.

### [Energy optimisation](https://thinkingforward.ai/manufacturing/energy.md)

Compressors run unloaded during shift changes while the team still needs to protect pressure at the most distant workstation.

- Owner — Energy manager
- Track — Energy intensity
- Verify — Price the measured kWh reduction using the variable tariff at comparable output. Record one saving for the circuit and period.
- Protect — Minimum pressure and production output. A shared meter must not hide another line’s demand.

### [Predictive maintenance](https://thinkingforward.ai/manufacturing/maintenance.md)

A bearing stops a constrained machine mid-run. The crew waits for a spare while unfinished customer orders queue.

- Owner — Maintenance manager
- Track — Equipment availability
- Verify — Count recovered hours only when they produce accepted shipments or reduce paid shifts. Deduct running and support costs.
- Protect — Safe repair procedures. A technician must confirm each warning before taking action.

### [Production scheduling](https://thinkingforward.ai/manufacturing/scheduling.md)

A rush job is inserted between incompatible colours. An extra clean consumes part of the next shift.

- Owner — Production manager
- Track — Changeover duration
- Verify — Match shorter transitions to actual overtime or subcontract costs avoided. Check that the delivery schedule still holds.
- Protect — Delivery commitments and mandatory clean-downs. This application uses optimisation, not AI.

[KPIs by role](https://thinkingforward.ai/manufacturing/kpis.md) · [Pilot economics](https://thinkingforward.ai/manufacturing/value-case.md)

## Source and project contact

[Thinking Forward original](https://thinkingforward.ai/manufacturing/#kpi-coo)

AI consulting and deployment lead at Thinking Forward — [Jakub Polec](https://thinkingforward.ai/team/#jakub-polec) · [Personal website](https://jakubpolec.com/)

[Discuss a project](https://thinkingforward.ai/get-started/)

[Document index](https://thinkingforward.ai/llms.txt)
