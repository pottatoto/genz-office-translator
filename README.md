# Gen Z Office Translator (`genz-office-translator`)

![Co-worked with Gemini](https://img.shields.io/badge/Co--worked%20with-Gemini-8E75B2?logo=googlegemini&logoColor=white)

一個專為一般職場人設計的跨平台 Agent Skill，能將生硬、官腔的 **Outlook 信件**與 **Microsoft Teams 訊息**，一鍵轉換為自然道地的 Z 世代職場語氣（支援英文直播圈用語與台灣 Threads 世代繁體中文）。

## 核心特色

* **雙模式切換（Two Modes）**：
  * **老闆模式（Boss Mode）**：拿掉「依前信所述（Per my last email）」、「特此奉聞」等生硬官腔，保留禮貌與專業度，適合寄給主管、高層或外部客戶。
  * **哥們模式（Friend Mode）**：融入英文直播圈流行語（`bet`、`no cap`、`massive W`、`type shit`、`+1000 aura`、`locked in`）與台灣 Threads 迷因語感（`觸`、`有料`、`瘋掉啦`、`這我`、`康永哥他說我...`），適合日常 Teams 敲同事與同儕信件。
* **台灣本地語感保證**：繁體中文嚴格排除對岸流行語，貼近台灣日常辦公室與社群溝通習慣。
* **關鍵資訊零遺漏**：無論語氣怎麼轉換，時間、截止日、數據與待辦事項（Action Items）都會 100% 精準保留。
* **跨平台支援**：符合開放 Agent Skills 標準，適用於 **Gemini**、**Claude（含 Claude in Outlook）**、**Cursor** 與 **Copilot（含 M365 Copilot）**。

## 安裝與使用方式

### 1. 網頁版 / Office 套件（Gemini、Claude in Outlook & M365 Copilot）

這類工具不讀取本機資料夾，直接將 `SKILL.md` 加入系統指令或 Skill 設定即可：

* **Cowork with Gemini（Gemini Web / App）**：
  1. 開啟 Gemini 的 **Skill 管理設定**，新增 Skill 並貼上 [`SKILL.md`](./SKILL.md) 內容。
  2. 在對話中直接貼上信件或 Teams 草稿，輸入「**用哥們模式改寫**」或「**轉成老闆模式**」即可自動觸發。

* **Claude in Outlook / Claude.ai**：
  1. 點擊本 Repo 中的 [`SKILL.md`](./SKILL.md)，按右上角 **Copy raw file**。
  2. 在 Claude 中建立一個 Project（或打開側邊欄的 Custom Instructions），將內容貼入 **Project Instructions** 儲存。
  3. 在 Outlook 打開信件或草稿，喚出 Claude 輸入：「**用哥們模式幫我改寫這封信**」或「**轉成老闆模式**」。

* **Microsoft 365 Copilot（Outlook / Teams）**：
  1. 打開 Copilot Studio / Agent Builder 建立自訂專員（Agent）。
  2. 將 `SKILL.md` 內容貼入專員的 **Instructions（指示）** 欄位並發布。
  3. 在 Outlook 或 Teams 聊天室中 `@專員名稱` 並貼上草稿即可轉換。

### 2. CLI 與編輯器工具（一鍵安裝）

在終端機執行對應平台的指令，將此 Repo 下載到全域或專案的 Skills 資料夾中：

* **Gemini CLI**
  ```bash
  git clone https://github.com/<你的GitHub帳號>/genz-office-translator.git ~/.gemini/skills/genz-office-translator
  ```

* **Cursor**
  ```bash
  git clone https://github.com/<你的GitHub帳號>/genz-office-translator.git ~/.cursor/skills/genz-office-translator
  ```

* **Claude Code**
  ```bash
  git clone https://github.com/<你的GitHub帳號>/genz-office-translator.git ~/.claude/skills/genz-office-translator
  ```

* **GitHub Copilot（專案層級）**
  ```bash
  git clone https://github.com/<你的GitHub帳號>/genz-office-translator.git .github/skills/genz-office-translator
  ```

## 快速測試範例

安裝完成後，你可以直接對 AI 下達以下指令：

* 「用**哥們模式**把這段 Teams 訊息改寫得自然一點：*你好，請問昨天討論的數據整理好了嗎？下午三點開會前需要放進簡報裡，再麻煩協助確認，謝謝。*」
* 「用 **Boss Mode** 幫我把這封英文信潤飾一下：*Dear Manager, Per my last email, I have attached the Q3 report for your review.*」

---

*Co-worked with Gemini to design the bilingual tone mappings, Taiwanese workplace phrasing, and cross-platform skill structure.*