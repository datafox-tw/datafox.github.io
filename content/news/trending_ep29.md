---
title: "2026/11/29 本週 GitHub AI 趨勢"
date: 2026-11-29
draft: false
tags: ["GitHub趨勢", "AI週報", "開源專案", "AI Agent", "開發工具"]
ShowToc: true
description: "本週 GitHub Trending 前 15 名中篩選出的 AI/LLM 相關專案整理"
---

本週從 GitHub Trending 前 15 名中，篩選出 **15 個** AI/LLM 相關專案：

---

## 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

> [→ GitHub 連結](https://github.com/backnotprop/plannotator)

Plannotator 是一款專為 AI Coding Agent 設計的本機瀏覽器審閱介面，支援 Claude Code、Codex 與 Gemini CLI 等主流工具。隨著 Coding Agent 具備自主規劃與多檔案改寫能力，「如何有效人類介入（Human-in-the-loop）」成為實務落地的痛點。Plannotator 透過 Hook 與 MCP 機制，在 Agent 提出架構規劃、修改 Diff 或生成 HTML 時自動跳出 UI，讓開發者進行標註、提出反對或給予結構化反饋，Agent 會即時迭代修正。其非同步收件匣機制更避免了審閱時的 Session 阻塞。它將傳統 Code Review 體驗延伸至 Agent 工作流，是目前解決 Agent 脫軌與黑箱決策相當優雅的關鍵拼圖。

---

## 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> [→ GitHub 連結](https://github.com/google-labs-code/stitch-skills)

stitch-skills 是 Google Labs 開源的 Agent 技能庫，遵循開放標準並結合 Stitch MCP 伺服器，全面相容 Cursor、Claude Code 等主流編碼 Agent。它專注解決前端開發與 UI 設計難以雙向自動化同步的斷層，讓 Agent 不僅能直接分析現有程式碼並抽取設計系統（DESIGN.md），還能根據自然語言生成介面，並將其轉譯為生產級的 React 或 React Native 元件。這項專案在 AI 領域值得關注之處在於，它透過標準化 MCP 協議將 LLM 深度帶入真實的前端設計工程迴圈，是 Agent 模組化落地極具啟發性的示範。

---

## 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

> [→ GitHub 連結](https://github.com/GoogleChrome/modern-web-guidance-src)

由 Google、Mozilla 與微軟等瀏覽器核心團隊共同打造的 Modern Web Guidance，旨在解決 Coding Agent 普遍依賴過時 Web 寫法的痛點。由於 LLM 訓練資料充斥舊代碼，AI 寫前端時常產出肥大 JS，忽略了 View Transitions、Popover 等現代原生 API。該專案透過極低 Token 開銷的 CLI 工具，將最新標準與最佳實踐動態注入 Agent 的 Context，並搭配閉環評測驗證，使模型在前端任務上的表現大幅提升。這示範了如何透過領域外掛彌補 LLM 知識滯後的關鍵架構。

---

## 4. [n8n-io/nod](https://github.com/n8n-io/nod)

> [→ GitHub 連結](https://github.com/n8n-io/nod)

nod 是自動化名廠 n8n 推出的開源個人 AI Agent。它自帶沙盒化的 Linux 與瀏覽器環境，能跨 Gmail、Slack 與真實網站，自動處理催款、取消訂閱或整理會議摘要等繁雜任務。在架構上，nod 針對 Agent 容易失控與外洩隱私的痛點，將安全策略與密碼庫（Vault）放在獨立伺服器端實作而非僅靠 Prompt 防護，並嚴格遵循「變更前必先確認」。兼具本地隱私與執行能力，是目前探索實用級電腦操作 Agent 的亮眼範例。

---

## 5. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

> [→ GitHub 連結](https://github.com/alibaba/open-code-review)

Open Code Review 是阿里巴巴開源的 AI 程式碼審查 CLI 工具，旨在解決通用 Agent（如 Claude Code）在審查程式碼時常見的漏審、行號偏移與品質波動問題。在 LLM 領域中，它最值得關注的是採用「確定性工程 × Agent 決策」的混合架構：利用硬性工程邏輯處理精準檔案過濾與定位，再讓 LLM 專注於上下文理解。這不僅大幅提升了審查的精準度（Precision），更將 Token 消耗降至通用 Agent 的九分之一，是特定場景 Agent 兼顧效能與成本的極佳範例。

---

## 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> [→ GitHub 連結](https://github.com/mvanhorn/last30days-skill)

mvanhorn/last30days-skill 是一款專為 Claude Code、Cursor 等 Agent 工具設計的跨平台情報檢索技能。傳統搜尋受限於 SEO 與新聞稿，而 LLM 知識斷層又無法反映最新變化；該專案透過平行搜尋 Reddit、X、YouTube、Polymarket 與 GitHub，並依據真實社群互動量（推數、按讚、預測賠率）進行權重排序，最後由 Agent 提煉成高含金量的 30 天即時摘要。在 AI 領域中，這代表了 Agent 突破「資料孤島」的極佳範例——不靠單一搜尋引擎，而是以 Agent 為橋樑將分散的社交與社群數據轉化為可信 Context，為 LLM 提供最接地氣的實時動態。

---

## 7. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

> [→ GitHub 連結](https://github.com/ChromeDevTools/chrome-devtools-mcp)

ChromeDevTools/chrome-devtools-mcp 是 Google 官方推出的 MCP 伺服器，讓 Claude、Cursor 等 AI coding agent 能直接接管並檢測真實的 Chrome 瀏覽器。過去 AI 寫前端往往局限於靜態程式碼推測，難以掌握複雜的執行期狀態；此專案透過 Puppeteer 與 DevTools API，賦予 Agent 攔截網路請求、追蹤 Source Map 錯誤、視覺截圖及診斷效能（如 LCP、記憶體洩漏）的能力。這讓 AI 開發助手真正邁向具備「動態除錯」實力的全自動工作流，值得前端與 Agent 開發者高度關注。

---

## 8. [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

> [→ GitHub 連結](https://github.com/tradermonty/claude-trading-skills)

tradermonty/claude-trading-skills 是專為美股與 ETF 投資者打造的 Claude Skills 工具庫。它不追求讓 AI 自動下單或提供買賣訊號，而是將焦點放在交易流程的系統化——涵蓋市場體制判斷、標的篩選、部位風控與交易日誌覆盤。在 LLM 應用層面，這是將 Agent 技術落地於垂直領域的絕佳範例；專案透過模組化 Skill 與嚴格的風控閘門約束模型行為，兼顧本機運算與外部數據整合，示範了如何把 LLM 塑造成高紀律的專業研究副駕駛。

---

## 9. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

> [→ GitHub 連結](https://github.com/ag-ui-protocol/ag-ui)

AI Agent 開發的痛點在於串流輸出、動態調用工具與人機互動等行為無法套用傳統 Request/Response 模式，導致前端與各框架的整合極為零散。AG-UI（Agent-User Interaction Protocol）為此提出了標準化的事件驅動雙向協定。它與負責工具介接的 MCP 及 Agent 協作的 A2A 形成互補，補齊了「Agent 到使用者介面」的最後一哩路。AG-UI 將生命週期、狀態與 UI 渲染抽象為標準事件，使同一套 Agent 能無縫對接 Web、App 或 Slack。隨著 1.0 穩定版釋出與各大主流框架相繼整合，是目前最值得關注的前端 AI 互動標準。

---

## 10. [meta/astryx](https://github.com/meta/astryx)

> [→ GitHub 連結](https://github.com/meta/astryx)

Astryx 是 Meta 開源的 React 19 設計系統，源自內部八年打造上萬款 App 的經驗。它解決了傳統 UI 庫樣式鎖定與擴充困難的痛點，可彈性結合 Tailwind 或純 CSS 使用。

此專案的核心亮點在於「原生支援 AI Agent」。Astryx 的 CLI 在初始化時會生成供 Claude 與 Cursor 讀取的脈絡指南（如 AGENTS.md），配合高度一致的 API 規範，使 AI 助手能像人類開發者般精準調用元件，大幅減少 LLM 生成 UI 時的猜測與幻覺，是專為 AI 協作時代設計的前端基建。

---

## 11. [pookjw/HermesEnabler](https://github.com/pookjw/HermesEnabler)

> [→ GitHub 連結](https://github.com/pookjw/HermesEnabler)

HermesEnabler 是一款能讓一般 Apple Watch 解鎖愛馬仕限定錶面的開源工具，透過修改 watchOS 的 MobileGestalt 系統設定檔規避硬體限制，支援 macOS 與 Windows 側載。儘管這屬於系統逆向微調工具，但在 AI 熱潮中躍上熱榜，反映了社群對設備自主權的渴望。當前許多開發者已開始結合 LLM 輔助逆向工程與自動化程式碼生成，快速分析硬體限制機制，此專案成為觀察 AI 輔助韌體探索與系統安全交集的極佳實例。

---

## 12. [we-promise/sure](https://github.com/we-promise/sure)

> [→ GitHub 連結](https://github.com/we-promise/sure)

`we-promise/sure` 是承接自知名開源專案 Maybe Finance 的社群分叉版本，主打可完全自建（Self-host）且掌控數據隱私的個人財務管理系統。它之所以在 AI 領域引人注目，在於其超越了傳統記帳功能，原生整合了 LLM Agent、OpenAI 及 pgvector 向量檢索，甚至支援外部 AI 網關串接。這展現了開源軟體如何將 LLM 深度融入個人資產分析，是觀察「AI Agent 賦能傳統 SaaS」相當具參考價值的實踐範例。

---

## 13. [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)

> [→ GitHub 連結](https://github.com/obsidianmd/obsidian-skills)

Obsidian 官方推出的 `obsidian-skills` 是一套專為 AI Agent 設計的技能套件，讓 Claude、ChatGPT、Cursor 等 Agent 能精準操作 Obsidian 的特有格式（如雙向連結、JSON Canvas、Bases 與 CLI）。它解決了過去 AI 難以原生理解與生成筆記結構的痛點。此專案遵循標準 Agent Skills 規範，跨平台打通個人知識庫（PKM）與各類 Agent，展現了 LLM 深度融入個人知識工作流程的具體實踐。

---

## 14. [dream-num/univer](https://github.com/dream-num/univer)

> [→ GitHub 連結](https://github.com/dream-num/univer)

Univer 是一個開源的嵌入式 Office SDK，讓開發者能在自家產品中快速建構具備協作功能的試算表與文檔編輯器，解決了傳統 Office 套件難以客製化與資料操作依賴 UI 的痛點。在 AI/LLM 領域，Univer 值得關注的是其 Headless 優先與結構化的 Facade API 設計。這使 AI Agent 能直接進行程式化讀寫、公式計算與渲染檢查，甚至能在 Worktree 中提交修改供人類審查，為 LLM 落地文檔自動化與 Agent 工作流提供了理想的基礎設施。

---

## 15. [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> [→ GitHub 連結](https://github.com/kajisho5/ffmpeg-skill)

`ffmpeg-skill` 是一套專為 Claude Code、Cursor 等 Coding Agent 設計的本地影音處理工具。過往 LLM 直接撰寫 FFmpeg 指令易產生參數幻覺且缺乏驗證；該專案透過 MCP 協定與動態合約（SPEC），將 41 個 FFmpeg 工具封裝為類型安全的介面。Agent 能遵循「探測、執行、再檢查」的流程，在本地精準完成字幕、剪裁與響度調校。這展示了如何以驗證驅動機制讓 LLM 可靠控制複雜 CLI，是 Agent 工具鏈極具價值的參考。
