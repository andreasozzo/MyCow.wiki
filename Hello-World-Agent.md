# Hello World Agent

This is the simplest possible first agent. It just sends "Hello from MyCow" to Telegram to prove everything works.

Takes 2 minutes. No code, no setup, no secrets needed.

---

## Prerequisites

- MyCow is installed and running: `mycow start`
- Your browser is open to: `http://localhost:3333`
- You have your Telegram bot token and chat ID ([see installation guide](Installation))

---

## Create the Agent

### Step 1 — Open the Wizard

Click **"+ New agent"** in the top right of the dashboard.

---

### Step 2 — Give it a name

| Field | Value |
|-------|-------|
| **Name** | `hello-world` |
| **Description** | `My first MyCow agent` |
| **Emoji** | 👋 |

Click **Next**.

---

### Step 3 — When should it run?

We'll make this a manual agent (no schedule).

**Leave all options empty or unchecked** — we'll run it manually.

Click **Next**.

---

### Step 4 — Autonomous behavior

Skip this (leave heartbeat disabled).

Click **Next**.

---

### Step 5 — Permissions

You only need Telegram:

| Permission | Setting |
|----------|-------------|
| Web search | ❌ Off |
| Read/Write files | ❌ Off |
| System commands | ❌ Off |
| Send Telegram without asking | ✅ On |

Click **Next**.

---

### Step 6 — Skills

No skills needed for this agent.

Click **Next**.

---

### Step 7 — Confirm

Review and click **"Create agent"**.

---

## Test it

1. On the agent's page, click **▶ Run now**
2. Wait a few seconds
3. Check your Telegram chat with your bot

You should see a message from MyCow saying "Hello from MyCow" 👋

If you don't receive it, check:
- Your Telegram bot token is correct in `.env`
- Your Chat ID is correct in `.env`
- You've started a conversation with the bot (click **Start** in Telegram)

---

## What just happened?

Your first agent:
1. Started automatically when you clicked "Run now"
2. Executed the default instruction (send a simple message)
3. Connected to Telegram
4. Sent you the message

This proves that **Claude is running**, **MyCow is connected to Telegram**, and **everything works**.

---

## Next Steps

Now that your first agent works, try something more interesting:

👉 [Your First Agent](Your-First-Agent) — create an agent that sends you news every morning

👉 [Ideas](Ideas) — see what else you can build

👉 [Concepts](Concepts) — understand how agents work
