# Agent Skills 大禮包

> **1,582 個 agent skill**，依用途分 24 類，適用於 Claude Code / Hermes / 各類 AI coding agent。

---

## 快速開始

```bash
git clone https://github.com/Hank0503oUo/agent-skills-collection.git ~/.agents/skills
```

clone 完即可在支援 `SKILL.md` 的 agent harness（Claude Code、Hermes 等）中直接使用。

---

## 分類總覽

| 資料夾 | 說明 | 數量 |
|---|---|---|
| `_ai-ml/` | AI / ML / Agent 開發 | 244 |
| `_cloud-devops/` | Cloud & DevOps（Docker、K8s、CI/CD…） | 151 |
| `_cloud-azure/` | Azure 全系列 SDK | 132 |
| `_security/` | 資安滲透測試、OSINT、漏洞分析 | 103 |
| `_science-research/` | 科學研究（生物資訊、量子、天文…） | 105 |
| `_web-frontend/` | Web / Frontend（React、Angular、Next…） | 94 |
| `_meta-tooling/` | Skill / MCP / Agent 工具本身 | 79 |
| `_creative-media/` | 創作、影音、設計 | 64 |
| `_writing-docs/` | 學術寫作、文件、翻譯、潤稿 | 63 |
| `_backend-api/` | 後端 API、GraphQL、REST | 60 |
| `_marketing-growth/` | SEO、行銷、成長駭客 | 58 |
| `_data-database/` | 資料庫（SQL、NoSQL、向量 DB…） | 58 |
| `_data-analytics/` | 資料分析、ETL、視覺化 | 47 |
| `_programming-languages/` | 語言專家（Rust、TypeScript、Go…） | 47 |
| `_code-quality-architecture/` | 程式碼品質、重構、架構設計 | 43 |
| `_mobile/` | Android / iOS / Flutter | 26 |
| `_testing-qa/` | 自動化測試、E2E、無障礙 | 21 |
| `_productivity-saas/` | Notion、Slack、Airtable… | 19 |
| `_cloud-aws/` | AWS 全系列 | 15 |
| `_blockchain/` | Solana、EVM、DeFi | 14 |
| `_health-wellness/` | 健康、營養、復健分析 | 14 |
| `_business-legal-hr/` | 法律、HR、商業分析 | 10 |
| `_finance/` | 財務模型、DCF、LBO | 7 |
| `_other/` | 其他未分類 | 111 |

詳細每個 skill 的名稱與描述見 [`_CATALOG.md`](_CATALOG.md)。  
全機 skill 庫分布見 [`_MACHINE_INVENTORY.md`](_MACHINE_INVENTORY.md)。

---

## 結構說明

每個 skill 是一個獨立資料夾，包含 `SKILL.md`（定義觸發條件、系統提示、工具列表）以及選用的參考文件、範例腳本：

```
_ai-ml/
└── agent-orchestrator/
    ├── SKILL.md              # 必要：skill 定義
    ├── references/           # 可選：額外參考
    └── scripts/              # 可選：輔助腳本
```

---

## 還原扁平結構

若你的 harness 不支援子資料夾，可用 `_UNDO_manifest.json` 一鍵還原回原始扁平布局：

```python
import json, shutil, os
ROOT = os.path.expanduser("~/.agents/skills")
for new_rel, orig_name in json.load(open(f"{ROOT}/_UNDO_manifest.json")):
    src = os.path.join(ROOT, new_rel)
    dst = os.path.join(ROOT, orig_name)
    if os.path.exists(src): shutil.move(src, dst)
```

---

授權：MIT（各 skill 原始授權以其 `SKILL.md` 標注為準）
