# Getting Started

Before installing MyCow, make sure you have everything you need. This page helps you verify that all prerequisites are installed.

---

## Prerequisites Checklist

### 1. Node.js ✅

Node.js powers Claude Code. MyCow won't run without it.

**To check if you have it:**
```bash
node --version
npm --version
```

If both commands return a version number (e.g., `v18.0.0`), you're good.

**If not installed:**
👉 [Download Node.js](https://nodejs.org) — choose the LTS version

---

### 2. Claude Code CLI ✅

This is the AI engine that MyCow uses. You **must** install and log in before MyCow will work.

**To check if you have it:**
```bash
claude --version
```

If it returns a version, proceed to the login step.

**If not installed:**
```bash
npm install -g @anthropic-ai/claude-code
```

---

### ⚠️ CRITICAL: Log in to Claude Code

After installing Claude Code, you **must** log in to your Anthropic account. This is required before MyCow can run any agents.

**Run this command:**
```bash
claude
```

**Follow the on-screen instructions.** You'll be asked to open a browser and confirm your Anthropic account.

**MyCow will not work until this step is complete.**

---

### 3. Python 3.11+ ✅

Python powers MyCow's daemon.

**To check if you have it:**
```bash
python --version
```
or
```bash
python3 --version
```

If it returns a version **3.11 or higher**, you're good.

**If not installed:**
👉 [Download Python](https://python.org/downloads) — choose version 3.11 or newer

**On Windows:** Make sure to check **"Add Python to PATH"** during installation.

---

### 4. Telegram Bot Token ✅

Optional, but you'll need it for most MyCow features.

**How to get it:**
1. Open Telegram and search for **@BotFather**
2. Send `/newbot`
3. Follow the instructions — you'll receive a **token** (a long string)
4. Keep this token safe — you'll need it in the next step

---

## Verification

Run these commands to verify everything is ready:

```bash
# Check Node.js
node --version

# Check npm
npm --version

# Check Claude Code
claude --version

# Check Python
python --version
```

If all commands return versions, you're ready to proceed.

---

## You're Ready!

You have everything you need. Next steps:

1. **Install MyCow** → [Installation](Installation)
2. **Create your first agent** → [Hello World Agent](Hello-World-Agent)
3. **Learn the concepts** → [Concepts](Concepts)

---

**Already installed and logged in?** Go straight to [Installation](Installation).
