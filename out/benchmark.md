# Benchmark results

25 questions · generator = MODEL_STRONG (`gpt-4o`) · judge = same model, judge cost excluded

prices (USD per 1M tokens in / out, as recorded per row): strong 2 / 10 · fast 0.1 / 0.5

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 30% | 0% | 1.42 | 1.0 | 52 / 82 | 0.0009 | 0 |
| flat | 92% | 93% | 1.25 | 1.0 | 1005 / 60 | 0.0026 | 0 |
| agentic | 94% | 92% | 2.80 | 2.3 | 1917 / 92 | 0.0022 | 0 |
| wiki | 50% | 86% | 1.04 | 1.0 | 1008 / 29 | 0.0023 | 0 |
| graph | 84% | 72% | 1.22 | 1.0 | 2589 / 49 | 0.0057 | 0 |
| hybrid | 90% | 98% | 1.32 | 1.0 | 2802 / 61 | 0.0062 | 0 |

## Accuracy by question type

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (n=2) | 25% | 75% | 100% | 0% | 50% | 75% |
| conflict (n=1) | 0% | 50% | 50% | 100% | 50% | 50% |
| cross_component (n=3) | 50% | 100% | 83% | 67% | 67% | 50% |
| multi_hop (n=4) | 25% | 88% | 100% | 38% | 88% | 100% |
| single_hop (n=13) | 27% | 96% | 96% | 46% | 92% | 100% |
| unanswerable (n=2) | 50% | 100% | 100% | 100% | 100% | 100% |

## One-off indexing cost

| index | LLM calls | tokens in / out | LLM time (s) | cost (USD) |
|---|---|---|---|---|
| wiki | 22 | 70330 / 11724 | 98.4 | 0.2579 |
| graph | 100 | 105670 / 63284 | 418.0 | 0.8442 |

## Per-question scores

| id | type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|---|
| q01 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q02 | single_hop | 0.5 | 0.5 | 1.0 | 0.5 | 1.0 | 1.0 |
| q03 | single_hop | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q04 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q05 | single_hop | 0.5 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q06 | multi_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q07 | aggregation | 0.0 | 0.5 | 1.0 | 0.0 | 0.0 | 0.5 |
| q08 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q09 | cross_component | 0.5 | 1.0 | 0.5 | 1.0 | 1.0 | 0.5 |
| q10 | cross_component | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q11 | conflict | 0.0 | 0.5 | 0.5 | 1.0 | 0.5 | 0.5 |
| q12 | single_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q13 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q14 | cross_component | 0.0 | 1.0 | 1.0 | 0.0 | 0.0 | 0.0 |
| q15 | single_hop | 0.0 | 1.0 | 1.0 | 0.5 | 1.0 | 1.0 |
| q16 | single_hop | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q17 | multi_hop | 0.5 | 0.5 | 1.0 | 0.0 | 1.0 | 1.0 |
| q18 | multi_hop | 0.0 | 1.0 | 1.0 | 0.5 | 0.5 | 1.0 |
| q19 | single_hop | 0.0 | 1.0 | 0.5 | 0.0 | 0.0 | 1.0 |
| q20 | single_hop | 0.0 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q21 | aggregation | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q22 | single_hop | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q23 | multi_hop | 0.5 | 1.0 | 1.0 | 0.0 | 1.0 | 1.0 |
| q24 | unanswerable | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| q25 | unanswerable | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |

Prices come from PRICE_* in .env at run time (placeholders unless you set them); indexing cost is priced when the index is built. Latency = max(wall time, recorded LLM time): cache hits replay the original call latency.
