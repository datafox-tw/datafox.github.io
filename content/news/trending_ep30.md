---
title: "2026/12/06 本週 GitHub AI 趨勢"
date: 2026-12-06
draft: false
tags: ["GitHub趨勢", "AI週報", "開源專案", "AI開發工具", "程式開發"]
ShowToc: true
description: "本週 GitHub Trending 前 15 名中篩選出的 AI/LLM 相關專案整理"
---

本週從 GitHub Trending 前 15 名中，篩選出 **15 個** AI/LLM 相關專案：

---

## 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

> [→ GitHub 連結](https://github.com/anthropics/formal-math)

這是 Anthropic 開源的 Lean 4 形式化數學專案，收錄了多項經由機器嚴格檢驗的前沿數學與計算理論證明，部分成果甚至源自 Claude 的自主推演。傳統 LLM 在處理高難度科學推理時常受限於幻覺與邏輯疏漏，該專案藉由 Lean 4 與 Mathlib 構建了可全自動核驗的嚴密防線。對 AI 社群而言，這象徵著 LLM 與形式化驗證（Formal Verification）的深度結合，是大模型跨越機率性生成、邁向可保證正確性之嚴謹科研的重要里程碑。

---

## 2. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

> [→ GitHub 連結](https://github.com/VoltAgent/awesome-design-md)

當使用 Cursor 或 Claude 等 AI 代理生成前端時，模型常因缺乏視覺規範而產出風格拼湊的介面。awesome-design-md 收錄了 Stripe、Linear、Anthropic 等知名品牌的 `DESIGN.md` 設計規範。有別於難以被 LLM 直接解析的 Figma，它將色彩 Token、排版與元件規則轉化為純文字 Markdown。只需放進專案，AI 就能生成風格一致的高質感 UI，是當前 Agent 開發極具啟發性的設計引導實踐。

---

## 3. [p-e-w/heretic](https://github.com/p-e-w/heretic)

> [→ GitHub 連結](https://github.com/p-e-w/heretic)

Heretic 是一款無需重新微調即可修改 LLM 行為的工具，解決開發者在消費級 GPU 上難以自訂模型特性的痛點。過往若要移除拒絕機制、減少討好語氣或抑制作文廢話，往往需龐大算力。Heretic 結合獨創的任意階消融（ARA）與 Optuna 優化，搭配外掛評分器，讓使用者能在家用顯卡上於半小時內完成權重引導。其創新的輕量可複現機制（Grimoire），更為開源模型的行為改造提供了一套極精準且高效的工程解法。

---

## 4. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> [→ GitHub 連結](https://github.com/mvanhorn/last30days-skill)

last30days-skill 是一套為 Claude Code、Cursor 等 Agent 打造的跨平台社群搜尋技能，專注檢索過去 30 天的即時動向。現有搜尋引擎常充斥 SEO 垃圾，而主流 LLM 也受限於各平台的資料封閉高牆。該專案透過平行檢索 Reddit、X、YouTube、HN 乃至 Polymarket，以真實互動量與預測賠率重新加權合成報告。在 LLM 領域中，它示範了 Agentic Search 跳脫模型封閉生態的演進，讓 AI 能獲取高信噪比的最新情報。

---

## 5. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> [→ GitHub 連結](https://github.com/zhouxiaoka/autoclip)

AutoClip 是一款開源且本地優先（Local-first）的 AI 短影音剪輯工具，主打作為 OpusClip 的免費替代方案。它能將 Podcast、訪談或直播自動切出精華片段，並完成講者追蹤取景、上字幕與文案生成，解決了傳統轉製耗時且依賴高額 SaaS 訂閱的痛點。在 AI 應用層面，其亮點在於兼具隱私與自動化彈性：既能以 Ollama 搭配 Whisper 達成全離線運算，更原生內建 MCP 伺服器，讓開發者可透過 Claude Code 或 Cursor 等 AI Agent 程式化調度剪輯流程，展現了開源多模態工作流的高度實用性。

---

## 6. [stablyai/orca](https://github.com/stablyai/orca)

> [→ GitHub 連結](https://github.com/stablyai/orca)

隨著 Claude Code 等終端 Agent 普及，開發者常面臨多代理調度與環境隔離的痛點。Orca 是一款開源的 Agent IDE，主打「自備一切（BYO）」理念，讓你能直接串接既有的各類 CLI Agent 與模型訂閱。它能將大型任務拆解並指派給多個隔離的 Git worktree 平行作業，並支援遠端主機、Slack 觸發與手機端介入審查。在 AI 開發邁向多代理自主協作的趨勢下，Orca 為工程實踐提供了一套兼具彈性與掌控力的調度中樞。

---

## 7. [thesysdev/openui](https://github.com/thesysdev/openui)

> [→ GitHub 連結](https://github.com/thesysdev/openui)

OpenUI 是一個專為生成式 UI（Generative UI）打造的跨框架開源標準。在開發 AI Copilot 時，讓 LLM 輸出結構化 JSON 來動態渲染介面，往往面臨 Token 浪費與高延遲瓶頸。OpenUI 的核心在於為串流特化的 OpenUI Lang，相較傳統 JSON 最高可減少 67% 的 Token 消耗。它能根據既有前端元件庫自動生成 Prompt 指令，並支援 React、Vue 等主流框架的漸進式串流渲染，兼顧了型別安全、推論成本與互動流暢度，是極具實用價值的介面層方案。

---

## 8. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

> [→ GitHub 連結](https://github.com/elementalsouls/Claude-BugHunter)

Claude-BugHunter 是專為 Claude Code 與開源 Agent 設計的資安紅隊與漏洞懸賞（Bug Bounty）技能包。傳統 LLM 在資安滲透時常流於泛泛的 OWASP 條列，或產出難以落地的幻覺測試。該專案將 681 份真實公開的 HackerOne 報告歸納為 85 項結構化技能與 16 個指令，讓 Agent 能依上下文自動掛載對應的攻擊鏈與 VRT 評估標準。這展現了領域專用 Agent 發展的重要趨勢：結合 MCP 協議與標準化 Skill 架構，把實戰經驗深度模組化，讓通用程式碼助理精準演進為具備嚴格範圍控管的專業資安分析師。

---

## 9. [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)

> [→ GitHub 連結](https://github.com/kunkundi/crossdesk)

CrossDesk 是一款輕量、跨平台的開源遠端桌面工具，支援 Web、終端 CLI 與私有化部署。在 AI 領域，它最引人注目的是原生整合了 MCP（Model Context Protocol）。這讓 LLM Agent（如 Codex 或 DeepSeek 架構）能透過標準協定直接操作遠端環境，執行螢幕觀測、鍵鼠控制與檔案傳輸，並支援人類即時接管。它為開發「電腦操作型 Agent」（Computer-Using Agent）提供了一套安全、跨平台且可自架的實用基礎設施。

---

## 10. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> [→ GitHub 連結](https://github.com/cathrynlavery/diagram-design)

diagram-design 是一款專為 Claude Code、Cursor 等 Coding Agent 設計的圖表生成 Skill。過去讓 LLM 生成 Mermaid 常面臨排版僵硬、缺乏美感的痛點，手動進 Figma 調整又耗時。該專案將出版級設計系統（嚴格 4px 網格、單一強調色、無陰影）化為規範，讓 Agent 能依網站品牌色，直出 54 種自包含的 HTML+SVG 圖表。其亮點在於把「設計品味」工程化為 Agent Skill，解決了 AI 直出圖表難登大雅之堂的問題。

---

## 11. [obra/superpowers](https://github.com/obra/superpowers)

> [→ GitHub 連結](https://github.com/obra/superpowers)

obra/superpowers 是一套專為 Coding Agent（如 Claude Code、Cursor）設計的技能框架與開發方法論。它解決了 AI 常未經思考就直接寫 Code、忽略測試與架構的痛點。透過自動注入技能庫，強制 Agent 在開發前先溝通需求與拆解計畫，並嚴格執行 TDD、Subagent 協作與 Code Review。此專案將傳統軟體工程的嚴謹流程轉化為 Agent 可自動執行的防護機制，跨平台將 AI 從自動補全工具，升級為具備工程紀律的數位開發團隊。

---

## 12. [yc-software/qm](https://github.com/yc-software/qm)

> [→ GitHub 連結](https://github.com/yc-software/qm)

市面上多數 Agent 工具仍圍繞「個人助理」設計，一旦導入團隊協作，記憶共享與權限劃分就極易失控。由 Y Combinator 推出的 QM 專為團隊打造，是一套可自託管的多人 Agent 運行架構。它支援 Slack 與 Web 端，每個成員與頻道都擁有獨立的沙盒環境、作用域記憶及精確的安全性策略，並具備常駐排程能力。QM 不綁定特定模型，從工程層面解決了企業落地自主 Agent 的隔離與協同難題，極具參考價值。

---

## 13. [cursor/plugins](https://github.com/cursor/plugins)

> [→ GitHub 連結](https://github.com/cursor/plugins)

cursor/plugins 是 Cursor 官方推出的外掛規格與開源生態庫，讓開發者能透過標準化的配置、Agent Skills 與 MCP（Model Context Protocol）架構，將 AI 程式碼編輯器無縫整合至上百種開發工具與企業 SaaS。它解決了 AI 難以直接跨系統讀取上下文與自動化操作外部服務的痛點。這項專案值得關注之處，在於 Cursor 正藉此從輔助編程工具進化為能調度複雜任務的 Agent 平台，也為 MCP 協定的實際工程落地樹立了標準範式。

---

## 14. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)

> [→ GitHub 連結](https://github.com/bitcoin/bitcoin)

Bitcoin Core 是比特幣網路的核心參考實作，提供全節點驗證與 P2P 網路同步，為全球去中心化帳本奠定安全基石。雖然它屬於傳統分散式系統領域，但在 AI Agent 快速發展的今天卻展現出全新價值。當自主 AI 代理需要進行跨國界的 API 調用、資源採購或互相協作時，一套無須人工開戶且抗審查的原生數位貨幣成為剛需。比特幣網路正逐漸被視為 AI 代理間進行微支付（Micropayments）與算力結算的最佳底層。深入理解其共識與網路協議，對於構建下一代 AI 自主經濟生態至關重要。

---

## 15. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> [→ GitHub 連結](https://github.com/google-labs-code/stitch-skills)

google-labs-code/stitch-skills 是 Google Labs 推出的開源 Agent 技能庫，專為配合 Google Stitch MCP 伺服器設計。它提供 16 種模組化技能，涵蓋「代碼轉設計」、React/React Native 組件生成與設計系統（DESIGN.md）提取，解決了 AI Code Agent 在 UI/UX 開發時缺乏視覺脈絡與雙向工作流銜接的痛點。

這專案在 AI 領域值得關注，在於它採用 Agent Skills 開放標準，讓 Claude Code、Cursor、Copilot 等主流 Agent 能無縫載入統一技能。這標誌著 MCP 生態正延伸至雙向 UI 設計自動化，大幅強化 AI 在前端開發與設計維護上的落地能力。
