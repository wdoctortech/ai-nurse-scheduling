# WDoctor AI Nurse Scheduling｜護理排班智能 APP

> Lightweight, explainable AI planning & scheduling for hospital nurse rosters — runs entirely in the browser, data never leaves the device.
>
> 以 AI 規劃與排程技術自動產生護理班表，在瀏覽器內完成運算、資料不出裝置的輕量化 AI。

**Developer 開發者：** WDoctor Technology Co., Ltd.（威醫科技有限公司）, Taipei, Taiwan
**Website 官網：** https://www.wdoctortech.com/nurse-scheduling
**Crunchbase：** https://www.crunchbase.com/organization/wdoctor

---

## English

### The problem
Nurse scheduling is one of the hardest rostering problems in healthcare: three rotating shifts, chronic staff shortages, nurses' requested days off, and strict labor-law limits. In our survey of 34 nurse managers in Taiwan, 97.1% still build rosters by hand in Excel, taking a median of **18.5 hours per month**.

### What it does
- Generates a 28–31 day ward roster in about **30 minutes** of total manager time.
- Respects nurses' requested days off and Taiwan's Labor Standards Act.
- **Explainable diagnosis**: identifies staffing gaps and proposes adjustments with clear reasons.
- **Agentic workflow with human-in-the-loop**: diagnose → plan → execute → verify; the head nurse approves each step and the system applies changes automatically.
- **Quality-management statistics** for nursing managers.

### AI technique
AI Planning & Scheduling — constraint modeling combined with heuristic optimization and explainable, rule-based diagnosis. See [docs/ai-workflow.md](docs/ai-workflow.md).

![AI workflow](images/ai-workflow.png)

### Lightweight AI
- Progressive Web App (HTML/JavaScript); all computation runs **on-device in the browser**.
- No GPU, no server — a 31-day roster for 18 nurses is optimized in about 10–20 seconds on a normal laptop.
- Works on phones; roster and staff data stay **only on the user's device**.

### Results
See [docs/test-results.md](docs/test-results.md).

### Source code
The scheduling engine and its design details are trade secrets of WDoctor Technology Co., Ltd. and are **not open-sourced**. This repository introduces the product, its AI approach, and test results.

---

## 中文

### 解決的問題
護理排班牽涉三班輪替、人力不足、預約休假與勞基法限制，是醫療界最困難的排班問題之一。我們調查 34 位護理主管，97.1% 仍以 Excel 手動排班，每月排班時間中位數 **18.5 小時**。

### 主要功能
- 輸入起訖日期，自動產生 28–31 天病房班表，護理長總投入約 **30 分鐘**。
- 尊重護理人員預約休假，並符合勞基法。
- **可解釋的智慧診斷**：找出人力缺口並提出有理由的調整建議。
- **代理式流程（保留人類確認）**：診斷 → 規劃 → 執行 → 對帳，護理長核可後系統自動調整。
- **品質管理統計**，協助護理主管掌握班表品質。

### AI 技術
AI 規劃與排程：約束模型結合啟發式最佳化，以及可解釋的規則式診斷。

### AI 輕量化
以 PWA 撰寫，所有運算在使用者裝置的瀏覽器內完成；不需 GPU 與伺服器；手機可用；班表資料只存在使用者裝置，不上傳雲端。

### 程式碼
排班引擎與設計細節屬威醫科技有限公司營業秘密，不公開。本專案介紹產品、AI 方法與測試成果。

---

© 2026 WDoctor Technology Co., Ltd. All rights reserved.
