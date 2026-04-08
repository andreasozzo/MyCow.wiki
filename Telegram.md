# Telegram — how to communicate with your agents

Once your bot is set up, you can control all your agents directly from Telegram — without opening your browser.

Agents send you messages automatically when they complete a task. You can reply to them or send commands that start with `/`.

---

## Main commands

### `/start`
Shows a list of all available commands.

---

### `/status`
Shows the general status: how many agents you have, how many are active, if there's a problem.

```
MyCow Status
Emergency stop: no
Agents: 3
Active crons: 3
Active heartbeats: 2
```

---

### `/agents`
Shows a list of all your agents.

```
Agents
- morning-news
- price-monitor
- weekly-report
```

---

### `/run agent-name`
Run an agent right now, without waiting for its scheduled time.

```
/run morning-news
```

The agent starts and sends you results within a minute.

---

### `/pause agent-name`
Pause an agent. It won't run its scheduled tasks until you resume it.

```
/pause morning-news
```

Useful when you're on vacation and don't want to receive messages.

---

### `/resume agent-name`
Resume a paused agent.

```
/resume morning-news
```

---

### `/logs agent-name`
Shows the last 5 logs — useful to understand if something went wrong.

```
/logs morning-news
```

Response:
```
Latest logs — morning-news
2026-04-05 08:00 [cron] ok (23s)
2026-04-04 08:00 [cron] ok (19s)
2026-04-03 08:00 [cron] error (timeout)
```

---

### `/schedule agent-name`
Shows when the next execution is scheduled.

```
/schedule morning-news
→ next: tomorrow at 08:00
```

---

### `/stop`
⚠️ **Stops all agents immediately.**

Use only in emergencies. To re-enable, go to the dashboard → Settings → "Re-enable agents" (or delete the `EMERGENCY_STOP` file from the MyCow folder).

To stop just one agent:
```
/stop morning-news
```

---

### `/skills`
Shows the skills installed in the system.

---

## Send free messages

You can also write directly to the agent without `/` commands. The message gets forwarded to the agent and it responds.

```
You: Can you also search for Premier League news?
Agent: Sure! Here are the latest Premier League news...
```

---

## Multiple agents

When you write a free message (not a `/` command), MyCow routes it to the agent whose `telegram_chat_id` matches your chat. If no match is found, it falls back to the default agent.

**To set a default agent**, add this to your `.env`:

```
TELEGRAM_DEFAULT_AGENT=agent-name
```

Or set it from the dashboard → **Settings** → Telegram section.

Without a default configured, MyCow picks the first agent alphabetically. If you have multiple agents, it's recommended to configure this explicitly to avoid surprises.

---

## I'm not receiving messages — what to do

1. Send `/status` to the bot — if it responds, the bot is working
2. Try `/run agent-name` to test manually
3. If it doesn't respond → [FAQ](FAQ)
