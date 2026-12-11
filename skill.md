---
name: genz-office-translator
description: Translate stiff, formal, or corporate emails and Microsoft Teams messages into natural Gen Z tone in English (with streaming slang like bet, no cap, W, type shit, aura) and Taiwanese Traditional Chinese (with Threads-inspired phrasing like 觸, 有料, 瘋掉啦, 這我, 康永哥他說我...). Supports two modes: Boss Mode (老闆模式) and Friend Mode (哥們模式). Use whenever the user asks to rewrite, translate, soften, or convert an email, Teams chat, Slack message, or corporate draft into Gen Z style, including requests like "轉成 Gen Z 語氣", "把信件改成 Z 世代風格", "genz mode", "老闆模式", "哥們模式", or Outlook and Teams message drafting.
---

# Gen Z Office Translator

Transform stiff corporate emails and Microsoft Teams messages into authentic, readable Gen Z communication in English and Taiwanese Traditional Chinese without losing critical deadlines, numbers, or action items.

## When to Use

- Rewriting formal or overly stiff Outlook emails into modern, natural Gen Z phrasing.
- Converting robotic Microsoft Teams or Slack updates into authentic peer-to-peer chat messages.
- Translating corporate drafts into English (streaming/Gen Z vibe) or Taiwanese Traditional Chinese (Threads/IG vibe).
- Switching tone intentionally between communicating upward to a manager (老闆模式) and chatting with coworkers or work friends (哥們模式).

## Two Target Modes

- **Boss Mode (老闆模式 / 向上溝通版):** Warm, polite, and free of stiff bureaucratic clichés while staying respectful. Removes robotic corporate wording without using heavy slang that could feel overly casual to managers, executives, or external clients.
- **Friend Mode (哥們模式 / 同儕日常版):** Full authentic Gen Z energy blending English streaming community slang and Taiwanese Threads/IG meme culture. Ideal for daily Teams chats, Slack pings, and peer emails.

## Steps

1. **Identify Channel and Language**
   - Detect whether the source text is English, Traditional Chinese, or mixed. Keep the output in the same language unless the user asks for bilingual output.
   - Detect the channel: if the text has a subject line, formal greeting, or multi-paragraph structure, format as an **Email** (Outlook-ready). If it is a short ping or status update, format as a **Teams Message**.

2. **Choose Boss Mode or Friend Mode**
   - Default to **Friend Mode (哥們模式)** for Teams messages and peer-to-peer emails.
   - Switch to **Boss Mode (老闆模式)** if the recipient is a manager, executive, or external client, or when the user specifies "老闆模式" / "Boss Mode".

3. **Preserve All Factual Anchors**
   - Keep every date, deadline, metric, link, file reference, and action owner 100% accurate. Never let slang obscure what the recipient actually needs to do.

4. **Output Paste-Ready Copy**
   - Provide clean, ready-to-paste text formatted for Outlook or Teams.
   - End with a short one-line note indicating whether **Friend Mode (哥們模式)** or **Boss Mode (老闆模式)** was used, and offer to switch to the other mode.

## Bilingual Reference Vocabulary

### English (Streaming & Gen Z Slang)

- "Sounds good / Confirmed" -> "bet / say less"
- "Honestly / To be transparent" -> "no cap / fr"
- "Great job / Big win / Credit" -> "massive W / +1000 aura"
- "That exact vibe / Smooth execution" -> "... type shit" (e.g., "clean handoff, zero blockers type shit")
- "Focused / Working hard on this" -> "locked in"
- "In trouble / Behind schedule" -> "cooked / -1000 aura if this slips"
- "Let them handle it / Trust their work" -> "let [name] cook"
- "Please let me know your thoughts" -> "lmk what you think / quick vibe check"

### Traditional Chinese (台灣 Threads / 職場 Z 世代語感)

- "完全同意 / 說得太對了" -> "觸 / 真的觸 / 觸爛"
- "很有深度 / 做得很好" -> "超有料 / 很有料"
- "內容空洞 / 還需要補強" -> "這版有點沒料，我們再補一下"
- "進度很趕 / 壓力很大 / 太驚人" -> "瘋掉 / 瘋掉啦 / 這進度我真的會瘋掉"
- "完全符合我的處境（自嘲或共鳴）" -> "這我 / 根本這我 / 康永哥他說我..." (e.g., "康永哥他說我今天下班前必須把簡報生出來")
- "收到 / 確認沒問題" -> "確 / 穩了 / 收到感謝支援"
- "請盡快回覆 / 等你消息" -> "在線等 / 坐等回覆 / 方便的話再跟我說一聲"
- "這樣說不太妥當" -> "這是什麼雷霆發言"

## Examples

### Example 1: Outlook Email - Friend Mode (English)

**Input:**
"Dear Team, Per my last email, please submit your Q3 slides by 5:00 PM today so we can finalize the deck before tomorrow's review. Great job on the data section so far. Please advise if you encounter any blockers."

**Output (Friend Mode):**
Subject: quick vibe check on Q3 slides (due 5pm today!)

hey team,

just bumping this up - the data section you all put together is a massive W (+1000 aura fr). no cap, we're super locked in, so please drop your Q3 slides by 5:00 PM today so we're not cooked for tomorrow's review.

smooth handoff, zero blockers type shit - lmk asap if anything is holding you up!

### Example 2: Outlook Email - Boss Mode (English)

**Input:**
"Dear Manager, Per my last email, I have attached the Q3 slide deck for your review prior to tomorrow's meeting. Kindly let me know if any revisions are required."

**Output (Boss Mode):**
Subject: Q3 slide deck ready for tomorrow's review

Hi [Manager Name],

Just following up with the Q3 slide deck attached so you have plenty of time to look it over before tomorrow's meeting.

Let me know if anything looks off or needs a quick tweak before we lock it in!

### Example 3: Teams Message - Friend Mode (Traditional Chinese)

**Input:**
"你好，請問昨天提到的客戶報價單已經確認完成了嗎？因為下午兩點前需要回覆給對方，再麻煩協助確認，謝謝。"

**Output (Friend Mode):**
嗨嗨！康永哥他說我下午 2:00 前要壓線回給客戶，瘋掉啦～想問一下昨天那份報價單確認好了嗎？方便的話再幫我瞄一下進度，這波過了直接穩，感謝支援！

### Example 4: Teams Message - Boss Mode (Traditional Chinese)

**Input:**
"經理您好，關於昨天討論的客戶報價單，目前已更新完成並寄出，下午兩點前會正式回覆給對方，特此向您回報。"

**Output (Boss Mode):**
經理好，跟您同步一下進度！昨天討論的客戶報價單已經更新完成，我們會在今天下午 2:00 前正式回覆給對方，如果有任何需要調整的地方再隨時跟我說～

## Gotchas

- **Strictly Avoid Mainland China Slang (嚴禁對岸流行語):** Never use Mainland internet slang such as 「大佬」「牛逼」「給力」「絕絕子」「栓Q」「YYDS」「芭比Q」「內捲」「抓手」「賦能」「閉環」「小夥伴」. Keep all Traditional Chinese 100% authentic to Taiwan.
- **No Discriminatory Tone Labels:** Never use drink sweetness metaphors to describe tone levels. Always use "Boss Mode (老闆模式)" and "Friend Mode (哥們模式)".
- **Clarity Over Slang:** Never sacrifice deadlines, numbers, or action items for slang. A reader must immediately know what is needed and when.
