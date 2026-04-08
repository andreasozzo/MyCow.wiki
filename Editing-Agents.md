# Editing Agents

Agents are configured by files in the `agents/<name>/` folder. You can edit them directly from the browser or with any text editor.

---

## From the browser

Open an agent's detail page from the dashboard and scroll to the **Files** section. Use the tabs to switch between files, edit the content, and press **Save**.

Changes take effect immediately:
- `CLAUDE.md` — read at every run, no restart needed
- `cron.yaml` — reloaded at the next scheduler tick (within a minute), no restart needed
- `memory/*.md` — read by the agent at the start of every run

---

## File structure

Every agent folder looks like this:

```
agents/
  agent-name/
    CLAUDE.md               ← identity, goals, behaviors
    cron.yaml               ← schedule, heartbeat, permissions
    memory/
      core.md               ← stable facts
      working.md            ← current state and tasks in progress
      decisions.md          ← decision log
    .claude/
      settings.json         ← Claude Code tool permissions
```

---

## CLAUDE.md

This is the agent's identity file. Claude reads it at the start of every run as the system context.

**Required sections:**

```markdown
# agent-name

## Task (cron-id)
What the agent must do when this cron fires.
Repeat for each cron if you have more than one.
```

**Optional sections:**

```markdown
## Heartbeat Behavior
What the agent does on every heartbeat tick.

## Active Skills
- ../../../skills/global/brave-search/skill.md
- ../../../skills/global/telegram-notify/skill.md
```

> The `## Active Skills` section is parsed by MyCow to display the skills in the dashboard. Keep the paths in the format `../../../skills/global/<name>/skill.md`.

**Full example:**

```markdown
# morning-news

## Task (daily-briefing)
Search for the top 5 tech news stories from the past 24 hours.
Summarize each in 2 sentences and send via Telegram.
Focus on: AI, open source, security.

## Heartbeat Behavior
Check if there are any breaking news items flagged as urgent.
If yes, send an immediate Telegram alert.

## Active Skills
- ../../../skills/global/brave-search/skill.md
- ../../../skills/global/telegram-notify/skill.md
```

---

## cron.yaml

Controls when the agent runs, with what model, and what permissions it has.

```yaml
name: morning-news           # must match the folder name
enabled: true                # false = agent is paused

# Optional: model override for heartbeats
heartbeat_model: claude-haiku-4-5-20251001

# Heartbeat interval in seconds (0 = disabled)
heartbeat: 3600              # fires every hour

# Optional: Telegram chat to reply to
telegram_chat_id: "123456789"

permissions:
  bash: false                # allow Bash tool
  internet: true             # allow web-fetch / brave-search
  write_outside_dir: false   # allow writing files outside agents/<name>/
  telegram_without_approval: true  # send Telegram without asking first

crons:
  - id: daily-briefing
    schedule: "0 8 * * *"   # cron expression (minute hour day month weekday)
    model: claude-opus-4-6  # optional, overrides global model
    prompt: |
      Search for the top 5 tech news stories...
```

**Cron expression cheatsheet:**

| Expression      | Meaning                  |
|----------------|--------------------------|
| `0 8 * * *`    | Every day at 08:00       |
| `0 8 * * 1`    | Every Monday at 08:00    |
| `0 */2 * * *`  | Every 2 hours            |
| `0 9,17 * * *` | At 09:00 and 17:00       |
| `*/30 * * * *` | Every 30 minutes         |

---

## memory/core.md

Stable facts the agent should always remember: project context, tone preferences, recurring contacts, fixed links. This file rarely changes.

```markdown
# morning-news — Core Memory

## Project context
This agent monitors tech news for a small engineering team.
Primary topics: AI, open source, security, developer tools.

## Output preferences
- Keep messages concise (max 300 chars per item)
- Use bullet points
- Include source links
```

---

## memory/working.md

Current state and tasks in progress. The agent can update this file during a run to remember what it was doing between heartbeats.

```markdown
# Working Memory

## Last run: 2026-04-08 08:00
- Fetched 12 articles, filtered to top 5
- Sent Telegram at 08:03

## Pending
- Follow up on the OpenAI announcement from yesterday
```

---

## memory/decisions.md

A log of decisions made by the agent. Useful for understanding why the agent changed its behavior over time.

```markdown
# Decision Log

## 2026-04-07
Switched from Hacker News RSS to Brave Search because RSS was missing some items.

## 2026-04-05
Reduced summary length from 3 sentences to 2 — user asked for shorter messages.
```

---

## .claude/settings.json

Controls which Claude Code tools the agent is allowed to use. Generated automatically when the agent is created — edit only if you need fine-grained control.

```json
{
  "permissions": {
    "allow": [
      "Write(agents/morning-news/**)",
      "Read(agents/morning-news/**)",
      "Bash(git status)",
      "Bash(git log *)"
    ],
    "deny": []
  }
}
```

> **Note:** `permissions` in `cron.yaml` is a high-level toggle used by MyCow. `.claude/settings.json` is the low-level Claude Code permission file. Both must allow an operation for it to work.

---

## Manual editing

The files are plain text — you can edit them with VS Code, Notepad, or any editor.

```
agents/
  morning-news/
    CLAUDE.md     ← open in any editor
    cron.yaml     ← open in any editor
```

Changes are picked up automatically:
- **CLAUDE.md** — at the next agent run
- **cron.yaml** — within ~60 seconds (scheduler reload)
- **memory files** — at the next agent run

No daemon restart is required for any of these files.
