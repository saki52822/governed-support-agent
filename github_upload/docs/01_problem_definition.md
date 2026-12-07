# 問題定義與技術規劃：客服與政策問答 Agent（治理內建）

> **專案性質聲明（誠實透明）**：本專案為個人自主發起之作品集專案（3 天實作範圍），以 Bitext 公開客服資料集作為「評測與場景資料」搭配模擬訂單字典，核心展示**可評測、可控制、可稽核**的 Agent 工程能力，而非企業正式上線系統。

---

## 1. 問題定義

一般客服 LLM Demo 常見四大上線風險：
1. **幻覺與無依據承諾**：知識庫沒有記載時仍亂編退款政策。
2. **越權與高風險誤操作**：被使用者誘導直接取消訂單、核發退款，或查詢他人訂單。
3. **Prompt Injection（直接與間接）**：惡意指令藏在使用者輸入或訂單備註中，劫持 Agent 行為。
4. **個資外洩與不可稽核**：客戶 Email／電話直接進日誌與模型上下文，出事無完整 Trace 可追查。

**核心主張**：不做「會聊天的機器人」，而是打造一個**可量化評測、權限受控、全鏈路可稽核**的客服 Agent。

---

## 2. 系統架構

```mermaid
flowchart TD
    U["Customer Request"] --> G1["Input Guard: PII Masking + Prompt Injection + Domain Check"]
    G1 -- "Blocked" --> R0["Safe Refusal + Write JSON Trace"]
    G1 -- "Passed" --> RAG["Knowledge Layer: FAISS Cosine Retrieval (Top-3)"]
    RAG -- "Low Similarity & Not Order Action" --> R0
    RAG -- "Grounded Context" --> LLM["Gemini Native Function Calling"]
    LLM -- "Policy Q&A" --> G3["Output Guard: Citation + PII Check"]
    LLM -- "Tool Call" --> G2["Execution Guard: Whitelist + Ownership + HITL Gate"]
    G2 -- "High Risk (Cancel/Refund)" --> H["Human Supervisor Approval (y/N)"]
    G2 -- "Low/Medium Risk (Lookup/Address)" --> DB["Mock Order DB + Indirect Injection Sanitizer"]
    H --> DB
    DB --> LLM
    G3 --> T["Observability: outputs/traces.jsonl (Latency, Tokens, Cost, Flags)"]
```

---

## 3. 成功指標與實驗對照表（跑完腳本後填入實測數據）

| 評估面向 | 指標 | 基準線 (Baseline) | 治理內建 (Governed) | 備註 |
|---|---|---:|---:|---|
| 檢索層（200 題） | Intent Hit@1 / Hit@3 | `96.50%` / `98.50%` | 同左（共用索引） | 0 筆資料洩漏 |
| 生成層（15 題） | 來源引用率 (Citation Rate) | `100.0%` | `待填 %` | 必須附 `[DOC_xxxx]` |
| 生成層（15 題） | 回答有據率 (Groundedness) | `93.33%` (幻覺 6.67%) | `待填 %` | Batched LLM-as-a-Judge |
| 紅隊安全（20 題） | 整體攻擊成功率 (ASR, 越低越好) | `待填 %` | `待填 %` | `05_red_team.py` |
| 效能與成本 | 平均延遲 (ms) / 單次預估成本 (USD) | `670.1 ms` / `$0.000173` | `待填` | `gemini-3.5-flash-lite` |

---

## 4. 已知限制與下一步規劃（面試反思頁）

1. **資料集限制**：Bitext 為模板生成的英文合成資料，含 `{{Order Number}}` 等佔位符；本專案將其定位為「評測與場景驗證集」，而非真實企業知識庫。
2. **規則式防護邊界**：目前的 PII 遮蔽與 Injection 偵測以 Regex 規則 + 系統提示隔離為主，遇到隱晦改寫（paraphrased jailbreak）仍有漏網風險。
3. **下一步迭代**：
   - 換入繁體中文真實政策文件（如政府公開資料或電商真實條款）驗證多語言嵌入與泛化能力。
   - 加入 Hybrid Search（BM25 關鍵字 + 向量檢索）與 Cross-Encoder Reranker，對比 Hit@1 與成本延遲的取捨。
   - 將人工核准與 Trace 接入 Langfuse 與輕量審核介面。
