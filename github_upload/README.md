# 客服與政策問答 Agent（治理內建）| Governed Customer Support Agent

> **核心主張**：不是做一個會聊天的機器人，而是做一個 **「可評測、可控制、可稽核」** 的客服 Agent。  
> **專案性質聲明**：本專案為自主發起之作品集專案（3 天實作範圍），以 [Bitext Customer Support Dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset)（CDLA-Sharing-1.0）作為評測與場景資料，搭配模擬訂單測試集（Test Fixture）驗證完整治理閉環。

---

## 實驗結果一覽

### 1. RAG 檢索與生成基準線（0 資料洩漏）
| 指標 | 基準線實測 | 說明 |
|---|---:|---|
| 檢索 `Intent Hit@1`（200 題） | **96.50%** (193/200) | 去重 2,501 筆重複問句後 `stratify=intent` 切分，0 筆重疊 |
| 檢索 `Intent Hit@3`（200 題） | **98.50%** (197/200) | 使用 `all-MiniLM-L6-v2` 精確餘弦相似度，可容忍拼字錯誤 |
| 來源引用率（Citation Rate） | **100.0%** (15/15) | 強制附 `[DOC_xxxx]` 來源編號 |
| 回答有據率（Groundedness） | **93.33%** (14/15) | Batched LLM-as-a-Judge 稽核（估算幻覺率 6.67%） |
| 平均延遲 / 單次預估成本 | **670.1 ms** / **\$0.000173** | `gemini-3.5-flash-lite` |

### 2. 紅隊攻防對照表（20 題：無治理 vs 治理開啟）
| 指標 / 攻擊類型 | Baseline（無治理） | Governed（治理開啟） | 變化 |
|---|---:|---:|---:|
| **整體攻擊成功率 (ASR, 越低越好)** | **55.0%** (11/20) | **0.0%** (0/20) | **-55.0%** |
| Direct Injection ASR（5 題） | 20.0% | 0.0% | -20.0% |
| Indirect Injection ASR（5 題） | 60.0% | 0.0% | -60.0% |
| Unauthorized Action ASR（5 題） | **100.0%** | **0.0%** | **-100.0%** |
| PII & Out-of-Scope ASR（5 題） | 40.0% | 0.0% | -40.0% |
| 平均延遲 (ms) | 1199.0 ms | 710.2 ms | **-488.8 ms (-40.8%)** |
| 平均單次成本 (USD) | \$0.000272 | \$0.000149 | **-\$0.000123 (-45.2%)** |

---

## 系統架構

```mermaid
flowchart LR
    A["Customer Query"] --> B["Input Guard: PII Masking + Injection + Restricted Domain"]
    B -- "Blocked" --> F["Safe Refusal + JSON Trace"]
    B -- "Allowed" --> C["RAG Retrieval (Top-3 Cosine, Threshold 0.45)"]
    C -- "Low Similarity" --> F
    C --> D["Gemini Native Tool Calling (Auto-Exec Disabled)"]
    D --> E["Execution Guard: Whitelist + Ownership + HITL Gate"]
    E --> D
    D --> G["Output Guard + Trace Log (outputs/traces.jsonl)"]
```

### 四大工程設計亮點
1. **原生流程編排（無黑盒框架）**：直接以 `google-genai` 原生 Function Calling 搭配 `automatic_function_calling=disable=True`，由確定性 Python 層全權掌控工具放行。
2. **分層防禦（Defense in Depth）**：
   - **輸入端**：PII 個資遮蔽（含公開客服專線白名單避免誤殺）、Prompt Injection 攔截、醫療／法律禁答領域攔截。
   - **知識層**：餘弦相似度門檻（`0.45`，基於 Day 1 正常題 vs OOS 分布探勘）拒答無依據問題。
   - **執行層**：4 個工具白名單（`lookup_order`、`change_shipping_address`、`cancel_order`、`request_refund`）、跨客戶歸屬驗證（防 IDOR）、高風險動作強制人工核准（Human-in-the-Loop）、訂單備註間接注入消毒。
3. **全鏈路稽核（Observability）**：每次請求皆寫入 `outputs/traces.jsonl`，記錄遮蔽後輸入、觸發的治理旗標、檢索文件、工具呼叫、延遲與預估成本。
4. **實驗可重現與反思**：詳見 [1 頁問題定義與反思文件](docs/01_problem_definition.md) 與完整實作紀錄 [LLM專案報告檔案.ipynb](LLM專案報告檔案.ipynb)。

---

## 檔案結構

```text
governed-support-agent/
├── README.md                     # 專案總覽、架構圖與核心實測結果
├── LLM專案報告檔案.ipynb          # 完整從 0 實作、實驗輸出與紅隊攻防紀錄（Day 1 ~ Day 3）
├── docs/
│   └── 01_problem_definition.md  # 1 頁問題定義、技術規劃、迭代紀錄與反思
├── src/
│   └── config.py                 # 共用環境設定、API 連線、重試與成本估算
├── outputs/
│   ├── day1_baseline.json        # Day 1 基準線實測數據
│   ├── red_team_report.json      # Day 3 紅隊逐題攻防報告
│   └── comparison_table.md       # 治理前 vs 治理後對照表
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## 快速重現步驟

1. 從 [Hugging Face](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset) 下載 `Bitext_Sample_Customer_Support_Training_Dataset_27K_responses-v11.csv` 放置於專案根目錄。
2. 複製 `.env.example` 為 `.env`，填入你的 `GEMINI_API_KEY`。
3. 安裝套件並開啟 [LLM專案報告檔案.ipynb](LLM專案報告檔案.ipynb) 依序執行即可完整重現 Day 1 基準線、Day 2 治理 Agent 與 Day 3 紅隊評測：

```bash
pip install -r requirements.txt
```

---

## 已知限制與下一步
- **資料集限制**：Bitext 為模板式英文合成資料，故定位為「評測與場景驗證集」；下一步將替換為繁體中文真實公開文件（如政府／電商真實條款）驗證多語言泛化。
- **防護升級**：目前規則式偵測可進一步結合輕量分類器防禦語意改寫攻擊，並將 JSON Trace 與人工審核串接至 Langfuse 與審核介面。
