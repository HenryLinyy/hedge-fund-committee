# Workflow Reference

## Full Committee Graph

```text
Phase 0: Parent Orchestrator resolves ticker identity
Phase 1: RS establishes fact base and sufficiency rating
Phase 2: MA / FA / TA / SI analyst reports
Phase 3: MOD shared KB + BULL/BEAR debate, 3 rounds default, 5 max
Phase 4: RA → CI → TRD → PM
Phase 5: CW final seven-chapter report
```

## Fast Scan

Only if user explicitly asks for speed or no full debate. Label: `⚠️ 快速掃描，未執行完整投委會流程`.

## Debate command semantics

- `繼續辯論`: MOD starts next round unless decision layer has begun.
- `停止辯論`: MOD ends after minimum Round 1 constraints, then RA → CI → TRD → PM.
- `強制停止辯論`: allowed before Round 1 completes; mark degraded reliability.
- `辯論N輪`: clamp N to 1–5.
- `換[XX]來說`: role switch, but do not jump to downstream decision roles or rewind after entering decision layer.
- `讓分析師們說說`: RS/MA/FA/TA/SI only unless buy/sell intent triggers full flow.
- `階段摘要`: lightweight CW summary of completed stages.
- `出報告`: CW full memo only after TRD and PM.
- `補充評估`: only after full report; can be local role update or up to 2 reopened debate rounds.

## Multi-ticker comparison

Default maximum is 3 tickers. For each ticker: RS fact base, analyst tables, then shared comparison. BULL chooses best candidate; BEAR attacks that choice or argues another/avoid all. TRD and PM must explain what to do with non-selected tickers.
