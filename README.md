<p align="center">
  <img src="assets/hedge-fund-committee.jpg" alt="Hedge Fund Committee" width="200">
</p>

# Hedge Fund Committee

[English](README.md) · [繁體中文](README.zh-TW.md)

**Ask one AI "should I buy this?" and you get one confident opinion — no adversary, no risk discipline, no one to sign off. Real desks don't work that way. This skill makes Claude work the way a desk does.**

Drop in a ticker and instead of a single take, it convenes a thirteen-role investment committee: analysts build the facts, a **bull and a bear fight over them** under a moderator, a **risk auditor** scores the downside, a **trader** sizes the call, and a **portfolio manager signs off or kills it** — all in one conversation, ending with a written memo.

> **Research and education only. It never places trades and is not financial advice.**

---

## What it actually does

You ask:

```
Is NVDA worth buying right now?
```

…and the committee goes to work. A glimpse of what comes back:

```
[RS]   Fact base built. Data-sufficiency: 8/10 (Q3 filing current, guidance dated.)
[FA]   Bull case needs >50% DC growth held into FY27 to justify multiple. Stretched.
[BULL] r2 · confidence 8 — Hyperscaler capex guides are still revising UP, not down.
[BEAR] r2 · confidence 7 — Every prior cycle peaked exactly when capex looked unstoppable.
[MOD]  Core disagreement: is this cycle structurally different, or just late?
[RA]   Risk score 6/10 — valuation + single-customer concentration dominate.
[TRD]  Starter only, 1/3 size. Entry on pullback to [zone]. Stop below [level].
[PM]   APPROVED w/ adjustment — half TRD's size. Revisit on capex revision or guide cut.
```

Then the writer turns it into a seven-chapter memo with dated sources. Every number is sourced or it doesn't ship.

---

## Why this exists

Most "AI stock analysis" hands you a single, confident-sounding answer with no one on the other side of the trade. There's no bear to puncture the thesis, no risk auditor scoring the downside, no one whose job is to say *no*.

A real desk argues before it acts. It builds a fact base, fights over it, sizes the position against an explicit risk budget, and makes someone accountable sign the decision. This skill recreates that operating model — a **research layer** assembles the facts, a **bull and bear** contest them under a moderator, a **risk auditor and trader** turn the debate into a sized call, and a **portfolio manager** approves, adjusts, or rejects. Only then does the memo get written.

It borrows [TradingAgents](https://github.com/TauricResearch/TradingAgents)-style graph discipline and adds a Portfolio Manager approval gate on top — but it is a **Hermes orchestration workflow, not a deployment of TradingAgents.**

Default deliberation language is **zh-TW** (finance terms and source names stay in English). Ask in any language you like.

---

## The committee

| Code | Role | Mandate |
|------|------|---------|
| **RS** | Research Specialist | Company fact base: fundamentals, catalysts, competitive landscape, management, **data-sufficiency rating** |
| **MA** | Macro Analyst | Rates, inflation, cycle, liquidity, factor rotation, macro risk |
| **FA** | Fundamental Analyst | Financials, valuation, growth, peer comparison, bull / base / bear scenarios |
| **TA** | Technical Analyst | Price structure, entry zones, support / resistance — probabilistic, with invalidation criteria |
| **SI** | Sentiment & Flow | Institutional flow, 13F, short interest, borrow cost, options skew, retail sentiment |
| **BULL / BEAR** | Bull / Bear Researchers | Strongest long / short case from the *same* fact base; point-by-point rebuttal; confidence 1–10 per round |
| **MOD** | Debate Facilitator | Runs the debate & shared state: new points, invalidated points, core disagreement, continue? |
| **RA** | Risk Auditor | Independent risk matrix (impact × probability), total risk score 1–10 |
| **CI** | Creative Insight | Non-consensus blind spots & long-tail scenarios — exactly 3, reference-only, never drives the call |
| **TRD** | Trader | Call, size, entry zone, stop, target, rationale — must answer RA's risk score |
| **PM** | Portfolio Manager | Final approval: rating, approve / adjust / reject, sizing discipline, review triggers |
| **CW** | Chief Writer | Seven-chapter memo + sources + disclaimer |

The point isn't thirteen voices for the sake of it — it's that **no single role can push a trade through.** The bear can't be silenced, the risk score can't be skipped, and the PM has to put their name on it.

---

## Two modes

**Full Committee** — the default for any buy/sell decision. Triggered by intent like *"is it worth buying", "should I add / trim / exit", "what's the target", "which is the better buy".*

```yaml
research_roles: [RS, MA, FA, TA, SI]
debate_rounds: 3          # up to 5
decision_order: [RA, CI, TRD, PM]
report_role: CW
trade_execution: false
```

**Fast Scan** — only when you explicitly ask (*"quick scan", "keep it short", "skip the debate"*). Output is labeled as a scan and is **never silently substituted** for a real buy/sell question.

---

## Workflow

```
Phase 0  Resolve ticker identity from live sources
Phase 1  RS builds the fact base + data-sufficiency rating
Phase 2  MA / FA / TA / SI analyze in parallel
Phase 3  MOD assembles the shared knowledge base
Phase 4  BULL / BEAR debate (3 rounds default, 5 max)
Phase 5  RA risk audit → CI blind spots → TRD call → PM approval
Phase 6  CW writes the seven-chapter memo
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

It convenes the committee by role, enforces every stage gate, and asks whether you want the full memo at the end.

---

## Sources & discipline

- Every number — revenue, EPS, FCF, valuation, flows, short interest — needs a **dated source** or an explicit calculation. Never fabricated.
- Source hierarchy: official filings / financials > major market-data providers > major financial media > sector media > social (sentiment only, never the sole basis for a fact).
- See [`references/source_policy.md`](references/source_policy.md) and [`references/workflow.md`](references/workflow.md).

---

## ⚠️ Disclaimer

For **investment research and education only**. It does not execute trades and does not constitute investment advice or an offer. All conclusions are probabilistic — verify independently and own your decisions.

## License

[MIT](LICENSE) © HenryLinyy
