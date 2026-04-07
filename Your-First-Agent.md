# Your first agent

In this guide you create an agent that sends you news every morning on Telegram. Takes about 5 minutes, all from the dashboard — no code.

**Before you start:** make sure MyCow is running (`mycow start`) and your browser is open to `http://localhost:3333`.

---

## Step 1 — Open the Wizard

From the dashboard click **"+ New agent"** in the top right.

The wizard opens — a series of guided screens. You can always go back.

---

## Step 2 — Identity

Give your agent a name and describe what it does.

| Field | What to write |
|-------|---------------|
| **Name** | `morning-news` *(lowercase letters and hyphens only)* |
| **Description** | `Searches for today's news and sends them to me on Telegram` |
| **Emoji** | 📰 |

Click **Next**.

---

## Step 3 — When should it work

Turn on the **"Run on fixed schedule"** toggle.

Choose the preset **"Every morning at 8"**.

In the **"What should it do?"** field write:

```
Find the 5 most important news today in your region and worldwide.
For each news: title, one paragraph explanation, and source with link.
Write everything in clear, informative tone.
```

Click **Next**.

---

## Step 4 — Autonomous behavior

For this first agent, **leave heartbeat disabled**. You can enable it later when you want to add urgent alerts.

Click **Next**.

---

## Step 5 — Permissions

| Permission | Setting |
|----------|-------------|
| Web search | ✅ Enabled |
| Read and write files | ✅ Enabled |
| System commands | ❌ Disabled |
| Send Telegram without asking | ✅ Enabled |

Click **Next**.

---

## Step 6 — Skills

Enable:
- ✅ **brave-search** — allows searching the internet

> If `brave-search` doesn't appear, you need to add `BRAVE_API_KEY` to your `.env` file ([get it free here](https://brave.com/search/api/)) and restart MyCow.

Click **Next**.

---

## Step 7 — Confirm

Review the summary and click **"Create agent"**.

You're taken to your agent's detail page.

---

## Test the agent right now

Don't wait until 8 AM — click **▶ Run now** on the agent's page.

After 20-60 seconds you'll receive a message on Telegram with today's news.

If nothing arrives within 2 minutes, go to the **Logs** tab to see what happened → [FAQ](FAQ).

---

## From now on

Every morning at 8:00 your agent wakes up, searches for news and sends them to you. Without you doing anything.

You can modify it, pause it, or stop it from the dashboard whenever you want.

---

**Next steps:**
- [Other agent ideas](Ideas)
- [How to talk to agents via Telegram](Telegram)
- [Something didn't work?](FAQ)
