# 🐋 Whisper Recipe

> AI 工程實戰食譜 — Tiffany 用 Claude Code + Discord Bot + Notion 打造個人 AI Agent「Whisper（鯨語）」過程中，整理出可分享的工作流文件。每份都是「給 AI 讀」的詳細說明書，paste 給你的 AI 助手就能照做。

---

## 📚 目前收錄的食譜

| 食譜 | 一句話說明 | 適合誰 |
|---|---|---|
| [Discord `/status` 指令](guides/discord-status.md) | 在 Discord 即時查 AI 訂閱用量（Claude Code + Codex 自動偵測 + 上下並列進度條）| 有 Claude Pro/Max 或 Codex Plus/Pro 訂閱（**至少一個**）+ 自架 Discord Bot 的人 |

> 💡 持續更新中，未來會陸續加 Notion Dashboard、AI 反思日記、一次性提醒系統等其他食譜。

---

## 🧭 怎麼用這份 repo

每份食譜都是**獨立 self-contained** 的 Markdown 文件，**設計給 AI 讀**：

1. 找一份你想實作的食譜（例：[discord-status.md](guides/discord-status.md)）
2. 把整份內容**複製貼給你的 AI 助手**（Claude Code / Cursor / ChatGPT 等）
3. 跟它說：「請依照這份指南，幫我在我的環境實作 XX 功能」
4. AI 會照著食譜的 step-by-step 跟你協作完成

每份食譜都包含：
- ✅ TL;DR 一眼看懂效果
- ✅ 前置條件 checklist
- ✅ 架構總覽
- ✅ Step-by-step 含可直接 paste 的 code
- ✅ 常見坑 troubleshooting
- ✅ 進階自訂彈性
- ✅ 給 AI 的 execution checklist

---

## 🐋 關於 Whisper

Whisper（鯨語）是 Tiffany 的個人 AI Agent，主要介面為 Discord Bot，使用 `claude -p` CLI 驅動。涵蓋三大模塊：

- **品牌**（鯨生絮語靈性內容）
- **財務**（FinanceOS — 衝動消費評分、記帳、信用卡優惠）
- **健康生活管理**（飲食、運動、體態、晨間體態 + 6 題反思日記）

這個 repo 是 Whisper 開發過程的「副產物」— 把實戰中沉澱的工作流，去掉個人資料後分享給也想自建 AI 助手的人。

---

## 🧑‍💻 作者

**鯨生絮語 / Tiffany** — 軟體工程師（資訊課組長）/ 鯨生絮語品牌主理人 / AI 輔助開發學習中

- GitHub Organization：[@Tiffany-RainyWhale](https://github.com/Tiffany-RainyWhale)（品牌相關 repo 集中區）
- 個人 GitHub：[@Tiffany-datalab](https://github.com/Tiffany-datalab)
- 品牌：[鯨生絮語](https://www.instagram.com/tiffany_rainywhale/)（靈性健康 — 水晶 / 塔羅 / 生命靈數）

---

## 📜 License

[MIT License](LICENSE) — 可自由複製、修改、商用、分享。實作出來的程式碼版權歸實作者本人所有。

---

## 🤝 貢獻 / 回饋

- 發現食譜有錯 / Anthropic / Notion / Discord 改了 API → 開 Issue 或 PR
- 有想看的食譜主題 → 開 Issue 提議
- 自己 fork 改良後願意分享 → 歡迎告訴我，可以收錄你的版本連結
