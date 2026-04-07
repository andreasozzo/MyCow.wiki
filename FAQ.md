# Frequently Asked Questions

---

## Installation

### "Python not found"

Python is not installed or not in your PATH.

1. Download Python from [python.org](https://python.org/downloads)
2. On Windows: during installation check **"Add Python to PATH"** ✅
3. Close and reopen the terminal
4. Try the installation again

---

### "Node.js not found" or "claude not found"

1. Download Node.js from [nodejs.org](https://nodejs.org) — LTS version
2. Install it with default options
3. Close and reopen the terminal
4. Run `npm install -g @anthropic-ai/claude-code`
5. Try again

---

### Browser doesn't open with `mycow start`

Open your browser manually and go to: `http://localhost:3333`

If the page doesn't load, check the terminal for any error messages.

---

## Telegram

### I created the bot but don't receive messages

Check in order:

1. **Is the token correct?** — Open `.env`, check `TELEGRAM_BOT_TOKEN` (no spaces or quotes)
2. **Is the Chat ID correct?** — Verify it with [@userinfobot](https://t.me/userinfobot)
3. **Have you started a conversation with the bot?** — Search for your bot on Telegram and click **Start**
4. **Is the daemon running?** — The terminal should show "MyCow started"

---

### Bot doesn't respond to `/` commands

- Click **Start** in the chat with the bot (must be started at least once)
- Your Chat ID must be in `.env` in the `TELEGRAM_CHAT_ID` field
- Try with `/status`

---

### "chat_id not authorized"

Your Chat ID is not in the authorized list. Find it with [@userinfobot](https://t.me/userinfobot) and update it in `.env`. Then restart MyCow.

---

## Agents

### Agent doesn't run at the scheduled time

1. MyCow must be running — keep the terminal open with `mycow start`
2. From the dashboard verify the agent is not "Paused"
3. Check the **Cron** tab on the agent's page — there should be a "Next execution"
4. Verify no `EMERGENCY_STOP` file exists in the MyCow folder — if it does, delete it

---

### Agent errors or timeouts

Agents have 5 minutes to complete a task. If that's too short:

- Simplify the prompt — ask for fewer things in one run
- Try a faster model like `claude-haiku` (set from the dashboard)
- Check the **Logs** tab for the specific error message

---

### Agent can't search the internet

1. Go to **Skills** in the dashboard
2. Click **Install** next to `brave-search`
3. Add `BRAVE_API_KEY` to your `.env` file ([get it free](https://brave.com/search/api/))
4. Restart MyCow
5. On the agent's page → Skills tab → enable `brave-search`

---

### I accidentally activated the kill switch (`/stop`)

The kill switch creates an `EMERGENCY_STOP` file in the MyCow folder.

To re-enable:
1. Go to the MyCow folder (e.g. `C:\Users\yourname\MyCow` on Windows)
2. Delete the `EMERGENCY_STOP` file
3. Restart with `mycow start`

---

## Dashboard

### Dashboard won't open

1. MyCow must be running — the terminal should show "MyCow started"
2. Go to `http://localhost:3333` in your browser
3. If it doesn't load, restart MyCow

---

### I see "No agents" but I already created some

Verify that the `agents/` folder inside the MyCow folder contains subfolders for your agents.

---

## Still having problems?

Open an issue on [GitHub Issues](https://github.com/andreasozzo/MyCow/issues) describing:
- What you were trying to do
- What happened
- Your operating system (Windows / Mac / Linux)
- Any error messages
