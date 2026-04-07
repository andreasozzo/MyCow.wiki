# Ideas — what you can do with MyCow

Not sure where to start? Here are concrete use cases, ready to copy and adapt.

---

## 📰 Morning press briefing

**What it does:** Every morning searches for the most important news on a topic you care about (AI, finance, sports, politics…) and sends you a summary on Telegram.

**When:** Every day at 8:00 AM

**What you receive on Telegram:**
```
📰 News today — Wednesday April 5

1. News headline 1
   Source: Reuters — Brief summary of the news

2. News headline 2
   Source: The Guardian — Brief summary of the news

3. News headline 3
   Source: BBC — Brief summary of the news
```

**Skill to install:** `brave-search`

---

## 💰 Alert when a price drops

**What it does:** Checks a product's price on a website. Alerts you only when it drops below a threshold you choose.

**When:** Every hour (but only messages you if something changes)

**What you receive on Telegram:**
```
🔔 Price alert!
"Nike Air Max 90" dropped to $89 (was $129)
👉 link to product
```

**Skill to install:** `web-fetch`

---

## 📋 Weekly report

**What it does:** Every Monday morning reads your notes or files from the week and generates a structured summary.

**When:** Every Monday at 9:00 AM

**What you receive on Telegram:**
```
📋 Report week 14

✅ Completed: 8 tasks
⏳ In progress: 3 tasks
🔜 To start: 5 tasks

Highlight: Project X advanced 60%
Blocker: Waiting for John's response
```

---

## 🌤️ Personalized morning briefing

**What it does:** Every morning sends you a briefing with weather, today's agenda and a relevant news item.

**When:** Every day at 7:30 AM

**What you receive on Telegram:**
```
🌤️ Good morning! Wednesday April 5

☀️ New York: 64°F, sunny
📅 Today: Meeting 3:00 PM · Dentist 6:30 PM
📰 To know: [news of the day]
```

---

## 📂 Automatic file archiving

**What it does:** Every night checks a folder of yours, renames files according to your rules and moves them to the right subfolders.

**When:** Every night at midnight

**What you receive on Telegram:**
```
📂 Night archiving completed
Moved: 7 files
Folder: Documents/Invoices/2026/April/
```

---

## 🔍 Website monitor

**What it does:** Periodically checks a website (competitor, public agency, supplier) and alerts you when something changes — new content, updated prices, published tenders.

**When:** Every 6 hours (but only messages you if there's news)

**What you receive on Telegram:**
```
🔍 Update on: city-xyz.gov
Detected change: "Tenders and Bids" section
New: "2026 IT services bid"
👉 link to page
```

**Skill to install:** `web-fetch`

---

## 🛠️ Developer Workflows

### Nightly test report

**What it does:** Every midnight, an agent pulls the latest code, runs your test suite, and sends you a Telegram summary: how many tests passed, which failed, and a link to the full log.

**When:** Every night at midnight

**What you receive on Telegram:**
```
✅ Tests: 142 passed, 3 failed
🔴 Failed: auth.test.js (line 45)
           payment.test.js (lines 12, 78)
📊 Coverage: 87%
👉 view full log
```

**Skills:** `git-workflow`, bash permissions

---

### Automated changelog

**What it does:** Every Friday afternoon, an agent reads the week's git commits, generates a human-readable changelog entry, writes it to `CHANGELOG.md`, and opens a draft PR for your review.

**When:** Every Friday at 3:00 PM

**What you receive on Telegram:**
```
📝 Weekly changelog created
PR: #847 — "Week 14 changelog"
3 features, 5 bug fixes, 2 docs updates
👉 view and merge
```

**Skills:** `git-workflow`

---

### PR review reminder

**What it does:** Every 2 hours, an agent checks your GitHub repository. If a PR has been open for more than 24 hours without a review, it sends you a Telegram nudge with the title and link.

**When:** Every 2 hours

**What you receive on Telegram:**
```
⏰ PR waiting for review
"Refactor: Simplify auth middleware" (#823)
Waiting since: Tuesday 3:15 PM
👉 review now
```

**Skills:** `web-fetch` (to query GitHub), `telegram-notify`

---

### Dependency update digest

**What it does:** Once a week, an agent scans your `package.json` or `requirements.txt`, checks for outdated packages, reads their changelogs via web search, and sends you a curated digest of what's worth upgrading and why.

**When:** Every Monday at 9:00 AM

**What you receive on Telegram:**
```
📦 Dependency updates available

🟢 Non-breaking:
   typescript: 5.1 → 5.5 (minor performance fix)
   jest: 29.5 → 29.7 (bug fixes)

🟡 Breaking:
   axios: 0.27 → 1.4 (major rewrite)
   
👉 review updates
```

**Skills:** `brave-search`, `web-fetch`

---

## How to adapt these examples

Every agent is created from the wizard in a few clicks. You can take one of these examples and modify it:

- **Change the topic** — instead of AI news, football news
- **Change the time** — instead of 8:00 AM, noon
- **Change the frequency** — instead of every day, weekly
- **Combine multiple things** — news + weather + reminder in a single message

👉 Go to [Your first agent](Your-First-Agent) to get started now.
