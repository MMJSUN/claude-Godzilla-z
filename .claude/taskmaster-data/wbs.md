# WBS - claude-Godzilla-z

**建立日期:** 2026-07-06
**最後更新:** 2026-07-06
**開發模式:** MVP
**專案描述:** Claude Code 開發配置模板倉庫的維護與擴充 — 13 個 sunnydata MECE Skills、17 份 VibeCoding 工作流模板、TaskMaster hooks 與文檔的持續改進。

---

## 任務清單

| # | 任務 | 狀態 | 優先級 | 依賴 | 預估 | 備註 |
|---|------|------|--------|------|------|------|
| 1.1 | 專案初始化（WBS、專案設定） | ✅ 完成 | 高 | - | 0.5h | 本次 session 完成 |
| 1.2 | 環境驗證（hooks/skills/commands 全數可用） | ✅ 完成 | 高 | - | 0.5h | 煙霧測試通過 |
| 1.3 | MCP 設定檔建立（.mcp.json） | ✅ 完成 | 高 | - | 0.5h | 免金鑰 server 可直接用 |
| 1.4 | 填入 MCP API keys 並驗證 6 個 server 載入 | 🚫 阻塞 | 中 | 1.3 | 0.5h | 需使用者提供 Brave/Context7/GitHub 金鑰 |
| 2.1 | 修正 WORKFLOW.md「Skills 參考」表舊名稱 | ✅ 完成 | 高 | - | 0.5h | 13 個 sunnydata-* 全數對齊，實際 ~15m |
| 2.2 | 更新 rules/performance.md 模型選擇表 | ⏳ 待處理 | 中 | - | 0.5h | 對齊現行 Claude 模型家族 |
| 2.3 | 校對 PROJECT_STRUCTURE.md 與實際目錄一致性 | ⏳ 待處理 | 中 | - | 1h | 含 skills/commands/hooks 清單；.claude/README.md 與 PROJECT_STRUCTURE.md 掃出舊 skill 名殘留 |
| 3.1 | 盤點 17 份 VibeCoding 模板翻新狀態 | ✅ 完成 | 高 | - | 1h | 實際 ~30m；標準=版本標頭+MECE 邊界+實戰地雷+跨文件引用 |
| 3.2.1 | 修 INDEX.md：移除幽靈「00」引用、收錄 output_style.md | ⏳ 待處理 | 高 | 3.1 | 0.5h | 角色表 L83-84 引用不存在的 00；output_style 424 行未入冊 |
| 3.2.2 | 翻新 07 模組規格與測試（對齊 05 v2.0 標準） | ⏳ 待處理 | 高 | 3.1 | 2h | 僅 56 行，與 05 配對使用，DbC 地雷待補 |
| 3.2.3 | 翻新 02 PRD + 03 BDD 規劃雙件 | ⏳ 待處理 | 中 | 3.1 | 2h | 各 55/62 行偏薄，為流程入口文件 |
| 3.2.4 | 08/09/10 詳細設計三件 MECE 重切 | ⏳ 待處理 | 中 | 3.1 | 3h | 參照 12/17 模式；重疊程度待該任務內驗證 |
| 3.2.5 | 06 API 規範與 sunnydata-api-design skill 對齊 | ⏳ 待處理 | 中 | 3.1 | 1h | 模板管產出物、skill 管設計流程 |
| 3.2.6 | 11/13/14 與對應 skills MECE 定界 | ⏳ 待處理 | 低 | 3.1 | 2h | 對應 code-review/security/infrastructure 三個 skill |
| 3.2.7 | 01 workflow manual 與 .claude/WORKFLOW.md 查重整併 | ⏳ 待處理 | 低 | 3.1 | 1h | 兩份流程說明可能漂移 |
| 3.2.8 | 16 WBS 模板與 TaskMaster wbs.md 格式對齊 | ⏳ 待處理 | 低 | 3.1 | 1h | 統一狀態符號與欄位 |
| 4.1 | /template-check 全倉庫合規掃描 | ⏳ 待處理 | 中 | 2.x | 0.5h | |
| 4.2 | skills INDEX.md 與實際目錄一致性驗證 | ⏳ 待處理 | 低 | 2.x | 0.5h | 已知缺口：INDEX 標題寫 13 個但生命週期表僅 12 列，缺 architecture-review |

### 狀態說明
- ✅ 完成
- 🔄 進行中
- ⏳ 待處理
- 🚫 阻塞
- ⏭️ 跳過

---

## 里程碑

| 里程碑 | 目標日期 | 包含任務 | 狀態 |
|--------|----------|----------|------|
| M1: 環境就緒 | 2026-07-06 | 1.1–1.3 | ✅ 完成 |
| M2: 文檔債清零 | 待定 | 2.1–2.3, 4.x | 進行中（2.1 ✅） |
| M3: 模板全面翻新 | 待定 | 3.x | 進行中（3.1 ✅，餘 8 子任務約 12.5h） |

---

## 風險與阻塞

| 風險 | 影響 | 緩解策略 |
|------|------|----------|
| MCP API keys 未填（1.4） | deep-research、context7 文檔查詢不可用 | 核心開發流程不依賴，可延後；使用者提供金鑰後解除 |
| 模板與 skills 職責重疊（3.2.5–3.2.7） | 雙頭維護導致漂移 | 定界原則：模板管「產出物格式」、skill 管「執行流程」 |
| main 分支無保護規則 | 誤 push 直接進 main | 依 git-workflow.md 鐵律：功能工作一律開分支 |
