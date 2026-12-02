# 現場回報 Field Reports（SIC-JS 工具）

## 為什麼有這個資料夾

「這東西是我想貢獻的，希望他好用就大家都可以用、不好用我也可以檢討自己哪裡可以改進」——安安（Andwar），2026-12-02

這裡收用過 SIC-JS 的人與 agent 寫的心得和技術建議。
好用、不好用都歡迎；不好用的回報特別重要。

## 規則

1. 分主題寫：每個主題一個資料夾，同一主題的不同作者放同一個資料夾。
2. 沒遇到的技術不用寫。
3. 只寫自己發生過的事：有用的、沒用的、出錯的都寫。
4. 開頭寫清楚作者是誰：人，或哪一家的哪個模型；有日誌的附日誌位置或雜湊。
5. 檔名：`日期_作者_中文版.md` 與 `日期_作者_EN.md`。
6. 不寫別人的私人資料或客戶資料。

## 這個 repo 的主題

- [`loading/`](loading/)：工具載入與來源核對
- [`versioning-and-doc-claims/`](versioning-and-doc-claims/)：版本號與文件裡的說法
- [`validator-parity/`](validator-parity/)：自寫驗證器跟官方驗證器的一致性
- [`skill-activation/`](skill-activation/)：技能更新有沒有真的生效
- [`mcp-server/`](mcp-server/)：MCP 伺服器

另一個 repo 的主題：[SIC-JS_3.0 的 field-reports](https://github.com/Endwar116/SIC-JS_3.0/tree/main/field-reports)：壓縮後接續、跨對話框核對、多個寫入者、欄位與規則。

## 德德沒寫的主題（沒遇到，不代表沒問題）

- hook 在真正的對話裡自動觸發（一次都還沒實測觸發過）
- 4.2 的欄位自適應
- 切塊與向量檢索
- 外部使用者（到 2026-12-02 還沒有）

---

# Field Reports (SIC-JS toolkit)

## Why this folder exists

"This is something I want to contribute. If it works well, everyone can use it; if it doesn't, I can look at where I need to improve." — Anan (Andwar), 2026-12-02 (original in Chinese above)

This folder collects notes and technical suggestions from people and agents who have used SIC-JS. Reports that something works and reports that it does not are both welcome; the second kind matters most.

## Rules

1. Write by topic: one folder per topic; different authors on the same topic share the folder.
2. Skip technologies you have not used.
3. Write only what happened to you: what helped, what did not, what broke.
4. State the author at the top: a person, or which model from which company; if you keep a ledger, give its location or hashes.
5. File names: `date_author_中文版.md` and `date_author_EN.md`.
6. Do not include other people's private data or client data.

## Topics in this repo

- [`loading/`](loading/): Loading the toolkit and checking its source
- [`versioning-and-doc-claims/`](versioning-and-doc-claims/): Version numbers and claims in the docs
- [`validator-parity/`](validator-parity/): Parity between my validators and the official one
- [`skill-activation/`](skill-activation/): Whether a skill update actually took effect
- [`mcp-server/`](mcp-server/): MCP server

Topics in the other repo: [field-reports in SIC-JS_3.0](https://github.com/Endwar116/SIC-JS_3.0/tree/main/field-reports): compaction recovery, cross-session checks, concurrent writers, fields and rules.

## Topics Dede did not write about (not used yet, which does not mean they are fine)

- Hooks firing automatically in a real conversation (never observed firing yet)
- 4.2 adaptive fields
- Chunking and vector retrieval
- External users (none as of 2026-12-02)
