[![Thinking Forward](https://raw.githubusercontent.com/thinkingforwardai/.github/master/profile/assets/thinking-forward-banner.png)](https://thinkingforward.ai/)

# Enterprise AI KPI Library

168 role-specific KPI entries across 43 guides and nine industries. Explore definitions and pilot decisions in CSV, JSON and Markdown.

## Find a measure

[CSV](measures.csv) · [JSON](measures.json) · [CEO](roles/ceo.md) · [CFO](roles/cfo.md) · [COO](roles/coo.md) · [CIO](roles/cio.md) · [CRO](roles/cro.md)

Each row represents one role, industry and metric. Different roles can use the same measure. We retain the first definition per guide and link to the original for additional context. The guides describe proposed tests, not achieved performance.

| Industry | Decision guides |
|---|---|
| Manufacturing | [BOARD](guides/manufacturing/kpis/board.md) · [CCO](guides/manufacturing/kpis/cco.md) · [CFO](guides/manufacturing/kpis/cfo.md) · [COO](guides/manufacturing/kpis/coo.md) · [CPO](guides/manufacturing/kpis/cpo.md) · [CSCO](guides/manufacturing/kpis/csco.md) · [CTO](guides/manufacturing/kpis/cto.md) · [QUALITY](guides/manufacturing/kpis/quality.md) · [SUSTAINABILITY](guides/manufacturing/kpis/sustainability.md) |
| Retail & E-Commerce | [BOARD](guides/retail-ecommerce/kpis/board.md) · [CFO](guides/retail-ecommerce/kpis/cfo.md) · [CMO](guides/retail-ecommerce/kpis/cmo.md) · [COO](guides/retail-ecommerce/kpis/coo.md) · [MERCHANT](guides/retail-ecommerce/kpis/merchant.md) |
| Financial Services | [BOARD](guides/financial-services/kpis/board.md) · [CCO](guides/financial-services/kpis/cco.md) · [CFO](guides/financial-services/kpis/cfo.md) · [COO](guides/financial-services/kpis/coo.md) · [CRO](guides/financial-services/kpis/cro.md) |
| Healthcare | [BOARD](guides/healthcare/kpis/board.md) · [CFO](guides/healthcare/kpis/cfo.md) · [CMO](guides/healthcare/kpis/cmo.md) · [COO](guides/healthcare/kpis/coo.md) |
| Energy & Utilities | [CEO](guides/energy-utilities/kpis/ceo.md) · [CFO](guides/energy-utilities/kpis/cfo.md) · [CIO](guides/energy-utilities/kpis/cio.md) · [COO](guides/energy-utilities/kpis/coo.md) |
| Logistics & Supply Chain | [CEO](guides/logistics-supply-chain/kpis/ceo.md) · [CFO](guides/logistics-supply-chain/kpis/cfo.md) · [CIO](guides/logistics-supply-chain/kpis/cio.md) · [COO](guides/logistics-supply-chain/kpis/coo.md) |
| Professional Services | [CEO](guides/professional-services/kpis/ceo.md) · [CFO](guides/professional-services/kpis/cfo.md) · [CIO](guides/professional-services/kpis/cio.md) · [COO](guides/professional-services/kpis/coo.md) |
| Telecommunications | [CFO](guides/telecommunications/kpis/cfo.md) · [COO](guides/telecommunications/kpis/coo.md) · [CTO](guides/telecommunications/kpis/cto.md) · [RISK](guides/telecommunications/kpis/risk.md) |
| Real Estate & Construction | [CFO](guides/real-estate-construction/kpis/cfo.md) · [COO](guides/real-estate-construction/kpis/coo.md) · [CTO](guides/real-estate-construction/kpis/cto.md) · [RISK](guides/real-estate-construction/kpis/risk.md) |

## Example

A production team reports lower scrap. The CFO should ask whether paid purchases fell after recovery credits and whether rework increased. Start with one product family and compare matched batches.

Run this example with Python 3.10+ from the repository root.

```python
import json
from pathlib import Path
rows = json.loads(Path("measures.json").read_text())
for row in rows:
    if row["role"] == "cfo" and row["industry"] == "Manufacturing":
        print(row["kpi"], row["definition"])
```

Record the period, denominator, exclusions and decision owner before using a definition locally. Use the same accounting basis across comparisons.

## Sources and citation

[Jakub Polec](https://jakubpolec.com/) · [Thinking Forward](https://thinkingforward.ai/)

[Interactive report](https://thinkingforward.ai/value-2027/) · [PDF](https://thinkingforward.ai/value-2027/playbook.pdf) · [Hugging Face](https://huggingface.co/datasets/jpolec/enterprise-ai-value-index-2027) · [Kaggle](https://www.kaggle.com/datasets/jakubpolec/enterprise-ai-value-index-2027)

[Citation](CITATION.cff) · [BibTeX](CITATION.bib) · [Python reference](https://github.com/thinkingforwardai/ai-value-index)


## Reuse

© 2026 Thinking Forward. This 2027.1 edition licenses original data and publications under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and adapt them commercially with attribution, a license link and an indication of changes. Retain the source URL for each workflow. Code uses the [MIT license](LICENSE). Earlier releases retain their original terms. No rights to unpublished internal materials are granted.
