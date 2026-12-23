# Telecommunications KPIs for Operations

## Measures to review

- **Minutes to identify the fault** — Median minutes from first alarm to verified fault.
- **Repeat visits per repair** — Return visits divided by repairs.
- **Order recovery time** — Median hours from blockage to recovery.
- **Failed installation rate** — Failed visits divided by scheduled visits.

### Incident commander

Escalate conflicting topology to the duty engineer. Never reset a site.

- **Minutes to identify the fault** — Median minutes from first alarm to verified fault. Improve on the matched baseline without extra exceptions. (Weekly during the pilot)
- **Repeat visits per repair** — Return visits divided by repairs. Improve on the matched baseline without extra exceptions. (Weekly during the pilot)
- **Order recovery time** — Median hours from blockage to recovery. Improve on the matched baseline without extra exceptions. (Weekly during the pilot)
- **Failed installation rate** — Failed visits divided by scheduled visits. Improve on the matched baseline without extra exceptions. (Weekly during the pilot)

## Which decisions could change these measures?

Illustrative planning example. Verify assumptions, timing and thresholds against your own records before making a decision.

### [Outage triage](https://thinkingforward.ai/telecommunications/outage-triage.md)

Alarm bursts hide the shared fault behind multiple cell outages.

- Owner — Incident commander
- Track — Median minutes from first alarm to verified fault
- Protect — Escalate conflicting topology to the duty engineer. Never reset a site.

### [Repair dispatch](https://thinkingforward.ai/telecommunications/field-repair.md)

A second visit is needed when crews arrive without the right spare.

- Owner — Field service lead
- Track — Return visits divided by repairs
- Protect — Flag a stale stock count for dispatch review. Do not assign a crew.

### [Order recovery](https://thinkingforward.ai/telecommunications/order-fallout.md)

An order stops between sales and network provisioning without an owner.

- Owner — Provisioning lead
- Track — Median hours from blockage to recovery
- Protect — Escalate duplicate service IDs. Do not activate lines.

### [Fibre installation](https://thinkingforward.ai/telecommunications/fibre-install.md)

Installers find blocked access after travelling to a property.

- Owner — Installation manager
- Track — Failed visits divided by scheduled visits
- Protect — Missing access consent blocks the proposed appointment.

[KPIs by role](https://thinkingforward.ai/telecommunications/kpis.md) · [Pilot economics](https://thinkingforward.ai/telecommunications/value-case.md)

## Source and project contact

[Thinking Forward original](https://thinkingforward.ai/telecommunications/#kpi-coo)

AI consulting and deployment lead at Thinking Forward — [Jakub Polec](https://thinkingforward.ai/team/#jakub-polec) · [Personal website](https://jakubpolec.com/)

[Discuss a project](https://thinkingforward.ai/get-started/)

[Document index](https://thinkingforward.ai/llms.txt)
