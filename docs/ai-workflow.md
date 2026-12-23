# AI Workflow｜AI 排班運算流程

![AI workflow](../images/ai-workflow.png)

| Step 步驟 | Description 說明 |
|---|---|
| ① Input 輸入條件 | Scheduling period, staff, requested days off, holidays, staffing needs. 排班期間、人員、預約休假、假日、人力需求。 |
| ② Diagnosis 智慧診斷 | Identify staffing gaps before scheduling and suggest adjustments. 排班前找出人力缺口並提出建議。 |
| ③ Optimization 排程最佳化 | Constraint-based heuristic optimization. 以約束為基礎的啟發式最佳化。 |
| ④ Reconciliation 自動對帳 | Re-check labor-law rules and remaining gaps. 重新檢查勞基法規則與剩餘缺口。 |
| ⑤ Statistics 管理統計 | Quality indicators for nursing managers. 提供護理主管品質指標。 |

## Agentic, with human-in-the-loop 代理式流程，保留人類確認
The system guides the head nurse step by step through *diagnose → plan → execute → verify*. Suggestions are shown as cards; after approval, the system applies the adjustment and re-checks automatically. The head nurse keeps the final decision.

系統逐步引導護理長完成「診斷 → 規劃 → 執行 → 對帳」；建議以卡片呈現，經護理長同意後自動調整並重新檢查，最終決定權保留在護理長。

## Lightweight AI 輕量化
- Runs on-device in the browser; no GPU, no server. 在瀏覽器內運算，不需 GPU 與伺服器。
- Data stays on the user's computer or phone. 資料只存在使用者的電腦或手機。
