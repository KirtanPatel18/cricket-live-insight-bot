# 🏏 Cricket Live Insight Bot

An autonomous n8n workflow that monitors live cricket matches, detects when a match status changes, generates short AI commentary using Groq's LLM API, and pushes it straight to Telegram — no human in the loop.

Built as a hands-on demonstration of agentic workflow automation (monitor → decide → generate → act) for Data Science / Founder's Office internship applications.

---

## What it does

1. **Polls** live match data from [CricketData.org](https://cricketdata.org) every 2 minutes
2. **Filters** the results down to matches that are currently in progress
3. **Detects change** — compares the current match status against the last-seen status (stored in n8n's workflow static data) to avoid repeating the same update
4. **Generates commentary** — if something changed, sends the match context to Groq's `llama-3.3-70b-versatile` model with a prompt tuned for short, punchy cricket commentary
5. **Delivers** the AI-generated insight as a Telegram message, straight to a phone

The result: a phone that buzzes with a fresh, AI-written cricket update exactly when something in a live match actually changes — fully autonomous.

## Screenshots

**n8n workflow canvas:**
![Workflow canvas](screenshots/workflow-canvas.png)

**Live Telegram output:**
![Telegram message](screenshots/telegram-example.jpeg)
---

## Architecture

```
Schedule Trigger (every 2 min)
        │
        ▼
HTTP Request → CricketData.org "currentMatches"
        │
        ▼
Split Out → breaks the match list into individual items
        │
        ▼
Filter → keeps only matches where matchStarted=true, matchEnded=false
        │
        ▼
Code (JavaScript) → compares current status vs. last stored status
        │
        ▼
IF → hasChanged?
   │              │
  true           false
   │               │
   ▼               ▼
HTTP Request     (stop — nothing
→ Groq API        sent, avoids
(AI commentary)    duplicate spam)
   │
   ▼
Edit Fields → extracts clean insight text
   │
   ▼
Telegram → sends message to phone
```

---

## Tech stack

| Component        | Tool                                      |
|-------------------|--------------------------------------------|
| Orchestration      | [n8n](https://n8n.io) (self-hosted, local) |
| Live cricket data | [CricketData.org](https://cricketdata.org) API (free tier, 100 req/day) |
| AI commentary      | [Groq](https://console.groq.com) — `llama-3.3-70b-versatile` |
| Delivery           | Telegram Bot API                          |

---

## Setup

### 1. Install and run n8n
```cmd
npx n8n
```
n8n runs locally at `http://localhost:5678`.

### 2. Get your API keys
- **CricketData.org** — sign up at [cricketdata.org](https://cricketdata.org), grab your free API key (100 requests/day, no credit card).
- **Groq** — sign up at [console.groq.com](https://console.groq.com), create a free API key.
- **Telegram bot** — message [@BotFather](https://t.me/BotFather) on Telegram, run `/newbot`, and save the bot token it gives you. Message your new bot once so it's allowed to message you back.

### 3. Get your Telegram Chat ID
Visit this URL in your browser (after messaging your bot once):
```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates
```
Your numeric chat ID will be in the response.

### 4. Import the workflow
Import `workflow.json` into n8n, add your credentials (CricketData.org key, Groq key as an `Authorization: Bearer <key>` header, Telegram bot token), and activate the workflow.

---

## A real bug I hit (and fixed)

The `HTTP Request` node initially returned the entire API response as a single n8n item, with all ~55 matches nested inside a `data[]` array. My `Filter` node was silently discarding everything, because it was checking for `matchStarted`/`matchEnded` on the outer object, where those fields don't exist — they're one level deeper, per match.

**Fix:** added a `Split Out` node between the HTTP Request and the Filter, splitting the `data` field into 55 separate items so the Filter could evaluate each match individually. This is a common trap when working with paginated/nested API responses in node-based automation tools — each item needs to be genuinely one record before per-record logic (filtering, conditionals) can work correctly.

---

## Known limitations / next steps

- Change detection currently compares the full match **status text** (e.g., "Day 2: Stumps - India Women lead by 269 runs"). This is simple and effective for avoiding duplicate spam, but doesn't distinguish *why* it changed (wicket vs. milestone vs. over update). A next iteration could parse specific event types (wickets, boundaries, milestones) for more targeted commentary.
- The Filter currently follows *whichever* match is "current" rather than staying locked to one specific match — a feature for a general-purpose bot, but would need a match-ID lock for tracking one specific fixture start to finish.
- CricketData.org's free tier (100 req/day) caps how frequently this can poll; a production version would need a paid tier or a smarter polling schedule (e.g., only poll frequently during known live windows).

---

## Author

**Kirtan Patel** — [github.com/KirtanPatel18](https://github.com/KirtanPatel18)
