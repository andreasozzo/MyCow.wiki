# Developer Agents — Coding workflows with MyCow

Code doesn't write itself, but with MyCow agents, you can automate testing, code quality checks, and repository maintenance while you sleep. This guide shows you how to set up developer-focused agents.

---

## Why developer agents?

Traditional automation (GitHub Actions, GitLab CI) is great for pipelines. But MyCow agents are different:

- **Heartbeat-based reactions** — monitor your repo and act when something needs attention, not just on push
- **Two-way Telegram** — get alerts AND reply directly from your phone to pause, resume, or inspect
- **Personalized workflows** — agents know your project's specific needs and report summaries that matter to you
- **Works while offline** — agents keep running and notify you when you're back online

---

## Prerequisites

You'll need:
- `git-workflow` skill installed and added to the agent
- `bash` permissions scoped to `git *` and your test/build commands
- Your repository cloned in the agent's working directory (or check out via git)

**Install the skill:**
```bash
mycow skill install git-workflow
mycow skill add git-workflow --agent your-agent-name
```

**Permissions in `cron.yaml`:**
```yaml
permissions:
  bash: true
  system_commands: ["git *", "npm test", "npm run lint"]
  internet: true
  telegram_without_approval: true
```

---

## Example 1: Nightly Test Runner

**Use case:** Every night, pull latest code and run the test suite. Wake up knowing what broke.

**File: `agents/test-watcher/cron.yaml`**
```yaml
name: test-watcher
enabled: true
schedule: "0 0 * * *"           # every night at midnight
model: claude-haiku-4-5-20251001
permissions:
  bash: true
  internet: false
  telegram_without_approval: true
  system_commands: ["git *", "npm test"]

crons:
  - id: nightly-tests
    schedule: "0 0 * * *"
    prompt: |
      You are a test runner agent. Do this:
      1. Run: git fetch origin main && git checkout main && git pull
      2. Run the test suite: npm test
      3. Parse the output and count:
         - Total tests run
         - Tests passed
         - Tests failed
         - Coverage percentage (if available)
      4. If tests failed, list the 3 most critical failures
      5. Send a Telegram message summarizing results with emojis
      
      Always use the Bash tool with clear command sequences.
      Keep the Telegram message under 300 characters.
```

**File: `agents/test-watcher/CLAUDE.md`**
```markdown
# Test Watcher Agent

## Identity
I'm a nightly test validator. I pull the latest code, run tests, and notify you of failures.

## Goals
- Execute the test suite every night at midnight
- Report pass/fail counts to you
- Flag the most critical failures for immediate attention
- Keep you informed without spam (only message if tests fail)

## Behaviors
- Always fetch and pull before running tests
- Parse test output for accurate counts
- Use clear, actionable language in Telegram messages
- Never retry failed tests automatically
```

---

## Example 2: Automated Weekly Changelog

**Use case:** Every Friday, read the week's commits, generate a changelog, and open a PR.

**File: `agents/changelog-bot/cron.yaml`**
```yaml
name: changelog-bot
enabled: true
schedule: "0 15 * * 5"          # Every Friday at 3 PM
model: claude-opus-4-6           # Use Opus for better writing quality
permissions:
  bash: true
  internet: false
  telegram_without_approval: true
  system_commands: ["git *"]
  write_outside_dir: true        # allow writing to repo root

crons:
  - id: weekly-changelog
    schedule: "0 15 * * 5"
    prompt: |
      You are a changelog writer. Do this:
      
      1. Run: git log --since="7 days ago" --oneline --pretty=format:"%s"
         to get all commits from the past week
      
      2. Categorize commits into:
         - Features (feat:, new:)
         - Fixes (fix:, bugfix:)
         - Docs (docs:)
         - Refactoring (refactor:)
      
      3. Write a human-friendly changelog entry in Markdown format.
         Example format:
         ```markdown
         ## Week 14 (April 7-13)
         
         ### Features
         - New export format for reports
         - Added dark mode toggle
         
         ### Fixes
         - Fixed auth timeout issue (#234)
         - Corrected calculation in reports
         
         ### Documentation
         - Updated API docs
         ```
      
      4. Append this to CHANGELOG.md (don't overwrite, append)
      
      5. Create a new branch: git checkout -b changelog/week-14
         Add, commit: git add CHANGELOG.md && git commit -m "chore: week 14 changelog"
      
      6. Push and create PR via git-workflow skill
         Use the skill to create a draft PR with title "Week 14 Changelog"
      
      7. Send Telegram: "📝 Changelog PR created! [link]"
```

---

## Example 3: PR Review Monitor

**Use case:** Every 2 hours, check for PRs that have been waiting >24 hours for review.

**File: `agents/pr-monitor/cron.yaml`**
```yaml
name: pr-monitor
enabled: true
heartbeat: 7200                 # check every 2 hours
model: claude-haiku-4-5-20251001
permissions:
  internet: true
  telegram_without_approval: true
  system_commands: ["git config"]

crons:
  - id: pr-monitor
    heartbeat: true
    prompt: |
      You are a PR review monitor. Do this:
      
      1. Check the GitHub repository status:
         - Use curl or the web-fetch skill to query:
           https://api.github.com/repos/[owner]/[repo]/pulls?state=open
         
      2. For each open PR, check:
         - Created date
         - If created >24 hours ago
         - Review count
         - Last activity
      
      3. If a PR is waiting >24 hours without reviews:
         - Send Telegram alert with:
           * PR title and number
           * Hours waiting
           * Link to PR
           
      4. Format: "⏰ PR #123: [title] waiting 34 hours 👉 [link]"
```

---

## Example 4: Dependency Update Scout

**Use case:** Weekly digest of outdated packages with upgrade recommendations.

**File: `agents/dependency-scout/cron.yaml`**
```yaml
name: dependency-scout
enabled: true
schedule: "0 9 * * 1"           # Every Monday at 9 AM
model: claude-opus-4-6           # Use Opus for analysis
permissions:
  bash: true
  internet: true
  telegram_without_approval: true
  system_commands: ["npm outdated", "npm list"]

crons:
  - id: dependency-check
    schedule: "0 9 * * 1"
    prompt: |
      You are a dependency update advisor. Do this:
      
      1. Run: npm outdated
         (or pip list --outdated if Python project)
      
      2. For each outdated package:
         - Parse the version gap (current vs latest)
         - Mark as breaking (major version bump) or safe (minor/patch)
      
      3. Use the web-fetch or brave-search skill to check the top 3 
         outdated packages' changelogs for important bug fixes or 
         security issues
      
      4. Summarize in Telegram:
         ```
         📦 Dependency Update Digest
         
         🟢 Safe to upgrade (no breaking changes):
         - axios: 1.4.0 → 1.6.2 (security fix)
         - jest: 29.5 → 29.7 (bug fixes)
         
         🟡 Breaking changes (review first):
         - lodash: 4.x → 5.x (API rewrite)
         
         👉 Upgrade priority: axios, jest
         ```
      
      5. Keep the message under 500 characters
```

---

## Security Best Practices

### Scoped bash permissions

**Bad:**
```yaml
permissions:
  bash: true  # allows ANYTHING
```

**Good:**
```yaml
permissions:
  bash: true
  system_commands: 
    - "git *"
    - "npm test"
    - "npm run lint"
```

### Read-only operations by default

If your agent only monitors, disable `write_outside_dir`:
```yaml
permissions:
  bash: true
  write_outside_dir: false  # can't write to parent dirs
```

### Secret management

Store credentials in `.env`:
```bash
GITHUB_TOKEN=ghp_xxxxx
NPM_TOKEN=npm_xxxxx
```

Then reference in `CLAUDE.md`:
```markdown
## Environment
- `GITHUB_TOKEN` — for authenticated GitHub API requests
- `NPM_TOKEN` — for private npm packages
```

---

## Troubleshooting

### "Agent timed out"
Your test suite takes too long. Either:
- Split into multiple agents (unit tests, integration tests separately)
- Increase timeout in `cron.yaml` (but keep it <5 minutes for safety)
- Run only critical tests at night, full suite on demand

### "Permission denied: bash"
Add the command to `system_commands` in `cron.yaml`:
```yaml
system_commands: ["git *", "npm test"]  # must list each command
```

### "git: command not found"
On Windows, ensure Git is in PATH. On Mac/Linux, verify `git --version` works in your shell.

### Agent not notifying on Telegram
Check:
1. `telegram_without_approval: true` in `cron.yaml`
2. `.env` has valid `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`
3. Agent logs show the Telegram send was attempted (check `/logs` command)

---

## Next Steps

1. Pick one example above
2. Create the agent with the wizard (dashboard → **+ New Agent**)
3. Open the agent's detail page → **Files** tab to edit `CLAUDE.md` and `cron.yaml` directly from the browser
4. Test with `/run agent-name` on Telegram or the **Run** button in the dashboard
5. Adjust the prompt based on your project's structure
6. Enable the cron and let it run

For the full file reference (all fields, memory files, permissions), see [Editing Agents](Editing-Agents).
