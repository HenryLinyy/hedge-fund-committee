<p align="center">
  <img src="assets/hedge-fund-committee.jpg" alt="Hedge Fund Committee" width="200">
</p>

# Hedge Fund Committee

[English](README.md) · [繁體中文](README.zh-TW.md)

**Turn one stock question into a full investment committee — analysts, a bull-vs-bear debate, an independent risk audit, a trader's call, and a portfolio-manager sign-off — all in a single conversation.**

A hedge-fund-style **investment research committee** that runs inside Claude / Hermes One as a skill. Ask "is this worth buying?" and instead of one vague take, it convenes thirteen specialized roles that each do their job, challenge each other, and gate the decision — ending with a PM approval and a written memo.

> **Research and education only. It never places trades and is not financial advice.**

---

## Why this exists

Most "AI stock analysis" hands you a single, confident-sounding opinion with no adversary and no risk discipline. Real desks don't work that way — they argue, audit, size positions, and make someone sign off.

This skill recreates that operating model: a **research layer** builds the facts, a **bull and a bear** fight over them under a moderator, a **risk auditor** and a **trader** turn the debate into a sized call, and a **portfolio manager** approves, adjusts, or rejects it. Only then does the writer produce the memo.

It's modeled on a hedge-fund committee spec, with [TradingAgents](https://github.com/TauricResearch/TradingAgents)-style graph discipline and a Portfolio Manager approval layer on top — but it is a **Hermes orchestration workflow, not a deployment of TradingAgents.**

Default output language is **zh-TW** (the committee deliberates in Traditional Chinese; finance terms and source names stay in English). You can ask in any language.

---

## The committee

| Code | Role | Mandate |
|---|---|---|
| **RS** | Research Specialist | Company fact base: fundamentals, news & catalysts, competitive landscape, management, **data-sufficiency rating** |
| **MA** | Macro Analyst | Rates, inflation, cycle, liquidity, factor rotation, macro risk |
| **FA** | Fundamental Analyst | Financials, valuation, growth, peer comparison, bull / base / bear scenarios |
| **TA** | Technical Analyst | Price structure, entry zones, support / resistance, risk controls — all probabilistic, with invalidation criteria |
| **SI** | Sentiment & Institutional Flow | Institutional flow, 13F, short interest, borrow cost, options skew, retail sentiment |
| **BULL / BEAR** | Bull / Bear Researchers | Strongest long / short case from the *same* fact base; point-by-point rebuttal; confidence 1–10 each round |
| **MOD** | Debate Facilitator | Runs the debate & shared state: new points, invalidated points, core disagreement, continue? |
| **RA** | Risk Auditor | Independent risk matrix (impact × probability), total risk score 1–10 |
| **CI** | Creative Insight | Non-consensus blind spots & long-tail scenarios — exactly 3 insights, reference-only, never drives the call |
| **TRD** | Trader | Call, position size, entry zone, stop, profit target, rationale — must answer RA's risk score |
| **PM** | Portfolio Manager / IC Chair | Final approval: rating, approve / adjust / reject, sizing discipline, review triggers |
| **CW** | Chief Writer | Seven-chapter memo + sources + disclaimer |

---

## Two modes

### Full Committee Mode — default for any buy/sell decision
Triggered by intent like *"is it worth buying", "can I buy now", "should I add / trim / exit", "what's the target price", "buy / sell / hold / avoid", "which of these is the better buy"*.

```yaml
research_roles: [RS, MA, FA, TA, SI]
debate_rounds: 3          # up to 5
decision_order: [RA, CI, TRD, PM]
report_role: CW
trade_execution: false
```

### Fast Scan Mode — only when explicitly asked
Triggered only by phrases like *"quick scan", "keep it short", "skip the full debate"*. Output is labeled as a quick scan — and is **never silently substituted** for a real buy/sell question.

---

## Workflow

```text
Phase 0  Resolve ticker identity from live sources
Phase 1  RS builds the fact base + data-sufficiency rating
Phase 2  MA / FA / TA / SI analyze in parallel
Phase 3  MOD assembles the shared knowledge base
Phase 4  BULL / BEAR debate (3 rounds default, 5 max)
Phase 5  RA risk audit → CI blind spots → TRD call → PM approval
Phase 6  CW writes the seven-chapter memo (or a stage summary)
```

For **2–3 tickers**, it builds a per-ticker fact base and side-by-side tables, then says why the chosen name beats the alternatives and what to do with the rest. More than three? It asks you to narrow scope or batch.

---

## How to use

This is a Claude / Hermes **skill**. Drop it into your skills directory and trigger it in natural language:

```
Is NVDA worth buying right now?
Compare TSM vs ASML — which is the better add?
Write the report
```

The skill convenes the committee by role, enforces each stage gate, and asks whether you want the full memo at the end.

---

## Sources & discipline

- Every number (revenue, EPS, FCF, valuation, flows, short interest…) needs a **dated source** or an explicit calculation — never fabricated.
- Source hierarchy: official filings / financials > major market-data providers > major financial media > sector media > social (sentiment only, never the sole basis for a fact).
- See [`references/source_policy.md`](references/source_policy.md) and [`references/workflow.md`](references/workflow.md).

---

## ⚠️ Disclaimer

This tool is for **investment research and education only**. It does not execute trades and does not constitute investment advice or an offer. All conclusions are probabilistic — verify independently and own your decisions.

## License

[MIT](LICENSE) © HenryLinyy
