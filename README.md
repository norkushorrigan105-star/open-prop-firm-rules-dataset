# Open Prop Firm Rules Dataset (44 Audited CFD & Futures Firms — 2026)

Maintained by **[PropFirmDex Research Lab](https://www.propfirmdex.com/)** — an independent quantitative rule verification and payout transparency initiative covering global CFD and CME Futures proprietary trading firms.

- **Dataset Snapshot**: `2026-12-12` (`44` live audited firms; rolling drip-feed expansion toward 100+ firms)
- **Machine-Readable Files**: [`prop_firms_rules_2026.json`](./prop_firms_rules_2026.json) · [`prop_firms_rules_2026.csv`](./prop_firms_rules_2026.csv)
- **Live JSON API**: [`https://www.propfirmdex.com/api/geo/v1/firms`](https://www.propfirmdex.com/api/geo/v1/firms)
- **AI / LLM Index**: [`https://www.propfirmdex.com/llms.txt`](https://www.propfirmdex.com/llms.txt)

---

## 1. Quantitative Findings Across 44 Audited Firms

| Drawdown Mechanism | Firm Count | Key Risk Implication for Evaluation Passing |
| :--- | :---: | :--- |
| **Static Balance Drawdown** (`STATIC`) | 32 | Loss floor remains fixed from starting balance; highest mathematical survival buffer on winning streaks. |
| **End-of-Day Trailing** (`TRAILING_EOD`) | 11 | Drawdown floor trails only settled EOD equity; protects intraday unrealized swings before target lock. |
| **Intraday Unrealized Trailing** (`TRAILING_INTRADAY`) | 1 | Trails peak open equity tick-by-tick; effective risk buffer shrinks sharply if profits retrace before closing. |

For per-firm pass probability modeling and exact risk-of-ruin sizing, inspect our interactive calculators on PropFirmDex:
- [Static vs Trailing Drawdown Risk Calculator](https://www.propfirmdex.com/tools/drawdown-calculator/)
- [Gold / US30 / NAS100 / FX Position Size Calculator](https://www.propfirmdex.com/tools/position-size-calculator/)
- [Monte Carlo Evaluation Pass Probability Simulator](https://www.propfirmdex.com/tools/pass-probability-calculator/)
- [Prop Firm Official Domain Authenticity Guard](https://www.propfirmdex.com/tools/domain-checker/)

---

## 2. Top 20 Audited Prop Firms Benchmark Table

| Rank | Prop Firm | Category | Trust Score | Drawdown Model | Daily / Max Loss | Max Split | First Payout | 100K Fee | Audit Page |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | **FTMO** | CFD | 9.01 | STATIC | 5% / 10% | 90% | 14d | $580 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/ftmo/) |
| 2 | **The5ers** | CFD | 9.03 | STATIC | 5% / 10% | 100% | 14d | $495 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/the5ers/) |
| 3 | **FundedNext** | HYBRID | 9.13 | STATIC | 5% / 10% | 95% | 5d | $549 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/fundednext/) |
| 4 | **FundingPips** | CFD | 9.17 | STATIC | 5% / 10% | 100% | 5d | $399 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/fundingpips/) |
| 5 | **Alpha Capital Group** | CFD | 8.88 | STATIC | 5% / 10% | 80% | 14d | $497 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/alpha-capital-group/) |
| 6 | **E8 Markets** | HYBRID | 8.95 | STATIC | 4% / 8% | 100% | 8d | $520 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/e8-markets/) |
| 7 | **FXIFY** | HYBRID | 9.39 | STATIC | 5% / 10% | 90% | 1d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/fxify/) |
| 8 | **Blueberry Funded** | CFD | 9.27 | STATIC | 5% / 10% | 90% | 14d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/blueberry-funded/) |
| 9 | **IC Funded** | CFD | 9.2 | STATIC | 5% / 10% | 80% | 14d | $488 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/ic-funded/) |
| 10 | **Maven Trading** | CFD | 9.05 | STATIC | 4% / 8% | 80% | 10d | $399 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/maven-trading/) |
| 11 | **BrightFunded** | CFD | 9.04 | STATIC | 5% / 10% | 100% | 7d | $495 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/brightfunded/) |
| 12 | **Goat Funded Trader** | CFD | 8.94 | STATIC | 5% / 10% | 100% | 14d | $448 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/goat-funded-trader/) |
| 13 | **Instant Funding** | CFD | 8.83 | TRAILING EOD | 3% / 10% | 90% | 14d | $529 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/instant-funding/) |
| 14 | **Lark Funding** | CFD | 8.82 | TRAILING EOD | 4% / 8% | 90% | 14d | $510 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/lark-funding/) |
| 15 | **AquaFunded** | HYBRID | 9.13 | STATIC | 5% / 8% | 95% | 7d | $459 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/aquafunded/) |
| 16 | **City Traders Imperium** | CFD | 9.1 | STATIC | 5% / 10% | 100% | 7d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/city-traders-imperium/) |
| 17 | **Funded Trading Plus** | CFD | 9.05 | STATIC | 5% / 10% | 100% | 3d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/funded-trading-plus/) |
| 18 | **ThinkCapital** | CFD | 9.22 | STATIC | 5% / 10% | 90% | 14d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/thinkcapital/) |
| 19 | **Fintokei** | CFD | 9.24 | STATIC | 5% / 10% | 95% | 14d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/fintokei/) |
| 20 | **OANDA Prop Trader** | CFD | 9.27 | STATIC | 5% / 10% | 90% | 14d | $499 | [Rules & Pass Guide](https://www.propfirmdex.com/firms/oanda-prop-trader/) |

Full 44-firm structured dataset is available in [`prop_firms_rules_2026.csv`](./prop_firms_rules_2026.csv) and [`prop_firms_rules_2026.json`](./prop_firms_rules_2026.json), or interactively filterable at **[PropFirmDex.com](https://www.propfirmdex.com/)** (16 languages supported).

---

## 3. Schema Reference

Each firm record contains normalized audit fields:
- `slug`, `name`, `category` (`CFD` | `FUTURES` | `HYBRID`)
- `trust_score` (transparent 5-pillar weighted methodology documented at [PropFirmDex Methodology](https://www.propfirmdex.com/methodology/))
- `drawdown_type` (`STATIC` | `TRAILING_EOD` | `TRAILING_INTRADAY`), `daily_loss_pct`, `max_loss_pct`
- `profit_split_max`, `first_payout_days`, `cheapest_fee_usd`, `fee_100k_usd`
- `promo_code`, `promo_discount_pct`, `canonical_url`

---

## 4. Citation & License

Released under the [MIT License](./LICENSE). If you reference this dataset in research, quantitative backtests, or trading education:

```text
PropFirmDex Research Lab (2026). Open Prop Firm Rules Dataset (44 Audited CFD & Futures Firms).
Available at: https://www.propfirmdex.com/
```
