# Installation

Follow these steps in order. Takes about 10 minutes the first time.

---

## Before you start — what you need

### 1. Node.js
Node.js is a program needed to run Claude Code.

👉 [Download Node.js](https://nodejs.org) — choose the **LTS** version (the recommended one, on the left)

After installing it, you don't need to do anything else — it works in the background.

---

### 2. Claude Code
Claude Code is the AI tool that MyCow uses to make agents work.

After installing Node.js, open **Terminal** (on Mac) or **Command Prompt** (on Windows) and paste this command:

```
npm install -g @anthropic-ai/claude-code
```

> **How to open Terminal:**
> - **Windows**: press `Windows + R`, type `cmd`, press Enter
> - **Mac**: press `Cmd + Space`, type `Terminal`, press Enter

Then run this to log in with your Anthropic account:

```
claude
```

Follow the on-screen instructions.

---

### 3. Python 3.11 or newer
Python is MyCow's engine.

👉 [Download Python](https://python.org/downloads) — click the yellow button at the top of the page

**Important on Windows:** during installation, check the **"Add Python to PATH"** box before clicking Install.

---

## Install MyCow

### Windows

Open **PowerShell** (right-click on Start menu → "Windows PowerShell") and paste:

```powershell
irm https://raw.githubusercontent.com/andreasozzo/mycow/master/install/install.ps1 | iex
```

The installer does everything: downloads MyCow, installs dependencies, creates config file.

---

### Mac / Linux

Open **Terminal** and paste:

```bash
curl -fsSL https://raw.githubusercontent.com/andreasozzo/mycow/master/install/install.sh | bash
```

> **Only on Ubuntu/Debian:** if you see an error about `python3-venv`, the installer installs it automatically and asks for your sudo password. This is normal.
>
> If you prefer to do it manually first:
> ```bash
> sudo apt install python3.12-venv -y
> ```

---

## Configure Telegram

After installation, open the `.env` file in the MyCow folder (with Notepad on Windows or TextEdit on Mac) and fill in:

```
TELEGRAM_BOT_TOKEN=your-token-here
TELEGRAM_CHAT_ID=your-chat-id-here
```

**How to create a Telegram bot:**
1. Open Telegram and search for **@BotFather**
2. Write `/newbot`
3. Follow the instructions — it will give you a **token** (a long string like `123456:ABC-DEF...`)
4. Paste it in the `TELEGRAM_BOT_TOKEN` field

**How to find your Chat ID:**
1. Search for **@userinfobot** on Telegram
2. Write `/start`
3. It replies with your **Id** — paste it in `TELEGRAM_CHAT_ID`

If you want web search in your agents, also add:
```
BRAVE_API_KEY=your-brave-key
```
👉 [Get a free Brave Search API key](https://brave.com/search/api/) (Free plan: 2000 searches/month)

---

## Start MyCow

Open the terminal, go to the MyCow folder and type:

```
mycow start
```

Your browser automatically opens to `http://localhost:3333` — this is your dashboard.

---

## Something didn't work?

Check the [FAQ](FAQ) page.
