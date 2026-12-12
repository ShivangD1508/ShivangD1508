# Hi, I'm Shivang 👋

**Data Scientist → AI Engineer.** I build LLM systems that are guarded, evaluated, and measured like any other production model.

Three-plus years in retail and marketing analytics (SQL on billion-row warehouses, causal inference, experimentation) taught me how to tell whether something works. Now I apply that to AI agents: MCP servers, tool calling, guardrails, and evals with real statistics behind them.

---

## 🚀 Flagship: [retail-analytics-mcp](https://github.com/ShivangD1508/retail-analytics-mcp)

A **guarded MCP server** that gives AI agents (Claude Code, Cursor, custom agents) safe access to a retail data warehouse.

- **Agent tools:** schema discovery, read-only SQL, funnel, cohort retention and segment analysis
- **Defense-in-depth guardrails:** AST-based SQL validation, read-only connection, timeouts, row caps, PII hashing, per-session step budget
- **Eval framework:** 297-question golden set with reference SQL; Claude and OpenAI agents scored on accuracy, tool selection, cost and latency; LLM-as-judge checked against human labels (Cohen's κ); paired bootstrap CIs and McNemar tests for version comparisons; runs in CI

`Python` `MCP` `DuckDB` `sqlglot` `Claude / OpenAI APIs` `pytest` `GitHub Actions` `Docker`

---

## 🧠 More AI work

| Project | What it shows |
|---|---|
| [hybrid_analytics_co_pilot](https://github.com/ShivangD1508/hybrid_analytics_co_pilot) | LLM router across SQL, docs and 41K reviews; SQL validator; eval harness (93% routing accuracy, 95% retrieval hit rate). Built on raw SDKs, no LangChain |
| [Analytics-Co-pilot](https://github.com/ShivangD1508/Analytics-Co-pilot) | End-to-end RAG: crawl, chunk, embed (ChromaDB), cited answers, streaming UI, retrieval eval report |
| [Options_trading_assistant](https://github.com/ShivangD1508/Options_trading_assistant) | Tool-using agent with human-in-the-loop approval and 11 hard safety rules |
| [marketplace-analytics](https://github.com/ShivangD1508/-marketplace-analytics) | dbt + DuckDB: designed event layer, 15 models, 247 tests, CI, lineage docs |

---

## 🛠️ Stack

- **AI / LLM:** MCP · tool calling · RAG · embeddings · ChromaDB · LLM evals (LLM-as-judge, golden sets) · Claude & OpenAI APIs
- **Engineering:** Python · SQL · pytest · GitHub Actions · Docker · Git
- **Data:** DuckDB · Trino/Presto (Treasure Data) · BigQuery · Snowflake · dbt · pandas
- **ML & stats:** scikit-learn · statsmodels · causal inference (Difference-in-Differences) · PU learning · A/B testing · probability calibration

---

## 📍 Now

- Building: observability (Langfuse), red teaming and a live deployment for `retail-analytics-mcp`
- Open to: **AI Engineer · Applied AI Engineer · LLM Evaluation Engineer · GenAI Data Scientist** roles

## 📫 Connect

[LinkedIn](https://linkedin.com/in/sdpk) · shivangdayavarshetty@gmail.com
