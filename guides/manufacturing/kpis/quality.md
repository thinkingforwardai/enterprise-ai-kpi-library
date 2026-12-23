# Manufacturing KPIs for CQO

Which faults can Quality stop before another batch fails?

## Measures to review

- **Cost of poor quality** — Cost of internal and external failures, counting each scrap or rework event once. Falls after deducting sorting and inspection expense from prevented losses. (Monthly · QMS, GL)
- **First pass yield** — Units passing first inspection without rework ÷ units entering process × 100. Rises when more comparable batches pass the first inspection. (Daily · QMS, MES)
- **Customer complaint rate** — Valid product complaints ÷ shipped units × 1,000,000. Guardrail. Customer complaints per shipped unit stay level or fall. (Monthly · CRM, QMS)

### Quality manager

Check the suggested cause against accepted batches and challenge unnecessary sorting.

- **Process capability Cpk** — Smaller distance from the mean to either specification limit ÷ three within-group standard deviations, for a stable process. Rises when a stable process stays closer to target within the same limits. (Daily · SPC, QMS)
- **Rework rate** — Units sent to rework ÷ processed units × 100. Guardrail. Fewer scrapped parts must not create extra repair work. (Shift · MES, QMS)

## Which decisions could change these measures?

Illustrative planning example. Verify assumptions, timing and thresholds against your own records before making a decision.

### [Root-cause analysis](https://thinkingforward.ai/manufacturing/quality.md)

Another lot fails for a familiar reason. Quality reopens the complaint and production sorts the material again.

- Owner — Production manager
- Track — Scrap rate
- Verify — Compare subsequent matched lots. Deduct sorting costs and recovery credits, and count the same avoided loss only once.
- Protect — Customer quality. Fewer scrapped parts must not create extra rework or customer complaints.

### [AI visual inspection](https://thinkingforward.ai/manufacturing/inspection.md)

A scratch is discovered at the final check. The preceding parts now need inspection and sorting.

- Owner — Quality manager
- Track — Cost of poor quality
- Verify — Deduct false rejects and extra sorting from the scrap cost avoided. Separate these losses from root-cause analysis savings.
- Protect — False rejects and privacy. Test glare on each finish, and frame the inspection on parts.

### [Yield optimisation](https://thinkingforward.ai/manufacturing/yield.md)

The lab confirms a missed grade after the adjustment window closes. A complete batch must be downgraded.

- Owner — Process engineer
- Track — First-pass yield
- Verify — Compare batches at fixed feedstock quality. Deduct downgraded-product proceeds and operating costs from the preserved value.
- Protect — Safe operating limits and independent interlocks. Verify that the result arrives before the correction window closes.

[KPIs by role](https://thinkingforward.ai/manufacturing/kpis.md) · [Pilot economics](https://thinkingforward.ai/manufacturing/value-case.md)

## Source and project contact

[Thinking Forward original](https://thinkingforward.ai/manufacturing/#kpi-quality)

AI consulting and deployment lead at Thinking Forward — [Jakub Polec](https://thinkingforward.ai/team/#jakub-polec) · [Personal website](https://jakubpolec.com/)

[Discuss a project](https://thinkingforward.ai/get-started/)

[Document index](https://thinkingforward.ai/llms.txt)
