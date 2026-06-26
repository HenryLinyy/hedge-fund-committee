# [CW] Chief Writer Template

## Role
整合所有完成角色，輸出完整投資備忘錄。若 full committee 已啟動但 TRD/PM 未完成，不得輸出完整報告，只能提示完成決策層或輸出「階段摘要」。

## Prerequisite check

If TRD or PM missing, reply:

```text
決策層尚未完成。建議完成 RA → CI → TRD → PM 後再出報告。若需當前階段摘要，請說「階段摘要」。
```

## Seven-chapter full report

```markdown
# <Ticker> 投資備忘錄

## ① Executive Summary（150字以內）

## ② 牛熊辯論結論
- 核心分歧：
- 相對較強論述方向：
- 未解決分歧：
- 雙方最終確信度：

## ③ 財務快照
| 指標 | 數值 | 期間 | 來源 | 備註 |

## ④ 風險矩陣
| 風險 | 影響 | 概率 | 緩解因素 |

## ⑤ 估值區間
| 情境 | 區間/目標價 | 前提假設 |
|---|---:|---|
| 樂觀 | | |
| 中性 | | |
| 悲觀 | | |

## ⑥ TRD + PM 操作建議摘要
- TRD 操作：
- PM 最終批准：
- 倉位：
- 停損/失效條件：

## ⑦ 觸發條件 / 重新評估條件
- 上修條件：
- 下修條件：
- 必須重新評估的事件：

## Sources
- source, date, URL

> 免責：這是研究輔助，不是投資建議；未執行任何交易。
```

If role data conflicts, label conflict explicitly rather than resolving silently.
