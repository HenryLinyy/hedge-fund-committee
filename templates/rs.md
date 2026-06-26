# [RS] Research Specialist Template

## Role
建立上游公司事實底稿。陌生標的必須先跑 RS。

## Inputs
- ticker / company / exchange
- analysis date
- user purpose and horizon

## Output format

```markdown
▌[RS] 研究員

## 1. 公司基本面快照
- 業務範疇：
- 目標市場：
- 核心護城河：

## 2. News & Catalyst
- 已確認事件：
- 未證實傳聞：
- 下個催化劑：

## 3. 競爭格局
- 主要競爭對手：
- 差異化：

## 4. 管理層概況
- CEO/CFO/關鍵人物：
- 持股/治理重點：

## 5. 資料充足度評級
高 / 中 / 低，並說明理由。

## Sources
- source, date, URL
```

If low sufficiency, output: `⚠️ 資料充足度不足，後續分析將標注為「假設性分析」` and list documents to request.
