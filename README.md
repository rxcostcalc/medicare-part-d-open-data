# Medicare Part D Prescription Drug Pricing & CMS MFP Benchmark Dataset (2026–2027)

[![DOI](https://zenodo.org/badge/github/1481737257.svg)](https://doi.org/10.5281/zenodo.24772501)

Open, machine-readable dataset covering **102 Medicare Part D prescription drugs** (including **CMS Inflation Reduction Act Cycle 1 (2026) and Cycle 2 (2027) Maximum Fair Prices**) and **15 major Part D carriers & PBM mappings**.

- **DOI (Zenodo Archive)**: [10.5281/zenodo.24772501](https://doi.org/10.5281/zenodo.24772501)
- **Interactive M3P Out-of-Pocket Simulator**: [https://rxcostcalc.com/](https://rxcostcalc.com/)
- **Open Data & Methodology**: [https://rxcostcalc.com/open-data/](https://rxcostcalc.com/open-data/)
- **2026–2027 CMS Negotiated Drugs**: [https://rxcostcalc.com/negotiated-drugs/](https://rxcostcalc.com/negotiated-drugs/)
- **License**: [CC BY 4.0](LICENSE)

---

## What's Included

| File | Records | Description |
| :--- | ---: | :--- |
| `data/medicare-part-d-drugs-2026-2027.csv` | 102 drugs | Brand & generic names, manufacturer, therapeutic category, CMS negotiation cycle (2026 / 2027), 30-day list price vs. 2026/2027 benchmark price, CMS discount %, typical formulary tier, default coinsurance/copay, $35 insulin cap flag, and simulator URL. |
| `data/medicare-part-d-drugs-2026-2027.json` | 102 drugs | Full structured JSON benchmark with metadata and per-drug pricing fields. |
| `data/medicare-part-d-carriers-2026-2027.csv` | 15 carriers | Major standalone PDP & MAPD carriers, PBM partner mappings (OptumRx, CVS Caremark, Express Scripts, CenterWell, etc.), official portal URLs, and opt-in guides. |

## Data Dictionary (`medicare-part-d-drugs-2026-2027.csv`)

- `slug`: Canonical drug identifier
- `brand_name`, `generic_name`, `manufacturer`, `category`: Drug identity and therapeutic class
- `cms_negotiation_cycle`: `2026` (IRA Cycle 1), `2027` (IRA Cycle 2), or empty for non-negotiated drugs
- `list_price_30day_usd`: Reference 30-day retail/list benchmark price (USD)
- `price_2026_30day_usd` / `price_2027_30day_usd`: Modeled 30-day benchmark price in 2026 and 2027 (USD)
- `cms_discount_pct`: Published CMS Maximum Fair Price discount vs. 2023 non-federal average manufacturer price (%)
- `typical_tier`, `default_pricing_mode`, `default_coinsurance_pct`, `default_flat_copay_usd`: Typical Part D cost-sharing parameters
- `is_insulin_35_cap`: Boolean flag indicating eligibility for the statutory $35/month insulin cap
- `conditions`: Primary clinical indications
- `simulator_url`: Per-drug interactive M3P monthly smoothing calculator on [RxCostCalc.com](https://rxcostcalc.com/)

## Quick Start (Python)

```python
import pandas as pd

drugs = pd.read_csv("data/medicare-part-d-drugs-2026-2027.csv")
negotiated = drugs[drugs["cms_negotiation_cycle"].isin([2026, 2027])]
print(
    negotiated[["brand_name", "cms_negotiation_cycle", "list_price_30day_usd", "price_2026_30day_usd", "price_2027_30day_usd", "cms_discount_pct"]]
    .sort_values(["cms_negotiation_cycle", "cms_discount_pct"], ascending=[True, False])
    .head(10)
    .to_string(index=False)
)
```

## Citation

If you use this dataset in healthcare analytics, journalism, or research, please attribute **RxCostCalc.com** (CC BY 4.0) or use the `CITATION.cff` file in this repository:

> RxCostCalc.com (2026). *Medicare Part D Drug Pricing & CMS Negotiated MFP Dataset (2026–2027)*. Available at https://rxcostcalc.com/open-data/

## Disclaimer

Independent informational benchmark dataset; not affiliated with CMS, Medicare.gov, or any insurance carrier. Actual out-of-pocket costs depend on individual plan formularies, pharmacy network pricing, and eligibility.
