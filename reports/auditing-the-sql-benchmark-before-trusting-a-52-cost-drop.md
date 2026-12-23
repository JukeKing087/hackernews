# Auditing the SQL benchmark before trusting a 52% cost drop

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [polycracker](https://news.ycombinator.com/user?id=polycracker) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51025267) |
| **Posted** | Wed, 23 Dec 2026 16:29:46 GMT |

## Link
https://polycracker.dev/blog/sql-agent-benchmark-audit-and-50-turn-ab/

## Article Preview
Auditing the SQL benchmark before trusting a 52% cost drop · Polycracker 🦜 Polycracker Home Docs Blog Engineering Blog Auditing the SQL benchmark before trusting a 52% cost drop December 22, 2026 · 4 min read Benchmarks Prompt Caching AI Agents LLM Cost Prompt caching does not make multi-turn agent growth free, and long runs get pricier once a model starts rewriting work it already finished. Before publishing numbers from a 50-turn PostgreSQL schema-evolution run on claude-haiku-5-5 , we stopped hitting rerun and audited the test harness. Once the grader stopped flagging valid SQL as drift, a sealed A/B cut total cost 51.82% ($1.238912 to $0.596860) and collateral churn 97.3%, while wall time ran 12.5% longer. Fixing the ruler When a benchmark trips in the same spot across runs, blaming the model wastes API credits. Auditing polydyno ( v0.7.1 to v0.7.2 , live on GitHub and PyPI; canonical SQL hash 14cf3e5afb9a ) exposed contract gaps in the ruler itself. Turn specs omitted required in

---
_Auto-generated · Wed, 23 Dec 2026 16:31:36 GMT_
