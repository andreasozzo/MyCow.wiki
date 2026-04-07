# Concepts — Beginner's Glossary

Understanding these key terms will help you get the most out of MyCow.

---

## Agent 🤖

An **agent** is an AI that works for you automatically.

- It's like hiring an assistant that follows your instructions
- Agents work on fixed schedules or by themselves (depending on how you set them up)
- Each agent lives in its own folder and can have different permissions and skills

**Example:** The "morning-news" agent runs every morning, searches the internet for news, and sends you a summary on Telegram.

---

## Cron ⏰

A **cron** is a scheduled task — something that runs at a fixed time.

- Crons always run at the exact time you specify
- Use crons for planned, predictable tasks (e.g., "send me a report every Monday at 9:00 AM")
- You can have multiple crons on the same agent

**Example:** 
```
Every Monday at 9:00 AM: send me a work summary
```

**Cron Schedule Format:**
```
0 8 * * *     = Every day at 8:00 AM
0 9 * * 1     = Every Monday at 9:00 AM
0 */6 * * *   = Every 6 hours
```

---

## Heartbeat 💓

A **heartbeat** is when an agent checks in regularly and *decides* whether to act.

- Heartbeats are for reactive, event-driven tasks
- The agent runs code, checks if anything changed, and only messages you if needed
- Use heartbeats for monitoring and alerts

**Example:** 
- Heartbeat every hour
- Agent checks if a product's price dropped
- Only sends you a Telegram message if the price is below your threshold

**Difference from Cron:**
- **Cron:** Always runs at the scheduled time
- **Heartbeat:** Runs on schedule, but only acts if needed

---

## Skill 🧩

A **skill** is a special ability you can enable for an agent.

- Skills are like plugins that give agents new powers
- You install skills once, then enable them on specific agents

**Available skills:**

| Skill | What it does |
|-------|-------------|
| **brave-search** | Lets the agent search the internet (requires API key) |
| **web-fetch** | Lets the agent read the content of web pages |
| **telegram-notify** | Lets the agent format Telegram messages nicely |
| **git-workflow** | Lets the agent make commits and create GitHub PRs |

---

## Permission 🔒

**Permissions** are what an agent is allowed to do.

You decide what each agent can or cannot access:

| Permission | What it means |
|-----------|------------|
| **Web search** | Agent can search the internet (requires brave-search skill) |
| **Read/Write files** | Agent can read and write files in its folder |
| **System commands** | Agent can run bash/command-line commands |
| **Send Telegram without asking** | Agent can send Telegram messages without your approval |

**Good practice:** Only enable the permissions an agent actually needs.

**Example:** A news reader agent needs web search, but doesn't need system commands or file write access.

---

## .env File 📝

The **.env file** is where you store secrets and configuration.

Located in your MyCow folder: `MyCow/.env`

**What goes in .env:**
```
TELEGRAM_BOT_TOKEN=your-bot-token-here
TELEGRAM_CHAT_ID=your-chat-id-here
BRAVE_API_KEY=your-brave-api-key
```

**Rules:**
- Never share your .env file
- Never commit it to GitHub
- Never hardcode secrets in your agent's instructions

---

## Status Indicators 🔴 🟡 🟢

When you look at an agent on the dashboard, you'll see its status:

| Status | Meaning |
|--------|---------|
| 🟢 **Active** | Agent is running or scheduled to run |
| 🟡 **Running** | Agent is currently executing a task |
| 🔴 **Error** | Agent failed on its last run |
| ⚫ **Paused** | Agent is paused and won't run |
| ⚪ **Idle** | Agent is enabled but not currently doing anything |

---

## Log 📋

A **log** is a record of what an agent did.

Logs show:
- When the agent ran
- What triggered it (cron, heartbeat, manual)
- Whether it succeeded or failed
- How long it took
- What it output

Check logs to understand what happened if an agent fails.

---

## You're ready!

Now that you understand the basics, go create your first agent:

👉 [Hello World Agent](Hello-World-Agent)
