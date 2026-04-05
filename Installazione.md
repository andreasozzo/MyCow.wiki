# Installazione

Segui questi passi nell'ordine. Ci vogliono circa 10 minuti la prima volta.

---

## Prima di iniziare — cosa ti serve

### 1. Node.js
Node.js è un programma che serve per far funzionare Claude Code.

👉 [Scarica Node.js](https://nodejs.org) — scegli la versione **LTS** (quella consigliata, a sinistra)

Dopo averlo installato, non devi fare nient'altro — ti serve solo in background.

---

### 2. Claude Code
Claude Code è lo strumento AI che MyCow usa per far lavorare gli agenti.

Dopo aver installato Node.js, apri il **Terminale** (su Mac) o il **Prompt dei comandi** (su Windows) e incolla questo comando:

```
npm install -g @anthropic-ai/claude-code
```

> **Come aprire il Terminale:**
> - **Windows**: premi `Windows + R`, scrivi `cmd`, premi Invio
> - **Mac**: premi `Cmd + Spazio`, scrivi `Terminal`, premi Invio

Poi esegui questo per accedere con il tuo account Anthropic:

```
claude
```

Segui le istruzioni sullo schermo.

---

### 3. Python 3.11 o più recente
Python è il motore di MyCow.

👉 [Scarica Python](https://python.org/downloads) — clicca sul bottone giallo in cima alla pagina

**Importante su Windows:** durante l'installazione, spunta la casella **"Add Python to PATH"** prima di cliccare Install.

---

## Installa MyCow

### Windows

Apri **PowerShell** (tasto destro sul menu Start → "Windows PowerShell") e incolla:

```powershell
irm https://raw.githubusercontent.com/andreasozzo/mycow/master/install/install.ps1 | iex
```

L'installer fa tutto da solo: scarica MyCow, installa le dipendenze, crea il file di configurazione.

---

### Mac / Linux

Apri il **Terminale** e incolla:

```bash
curl -fsSL https://raw.githubusercontent.com/andreasozzo/mycow/master/install/install.sh | bash
```

---

## Configura Telegram

Dopo l'installazione, apri il file `.env` nella cartella MyCow (con Blocco Note su Windows o TextEdit su Mac) e compila:

```
TELEGRAM_BOT_TOKEN=il-tuo-token-qui
TELEGRAM_CHAT_ID=il-tuo-chat-id-qui
```

**Come creare un bot Telegram:**
1. Apri Telegram e cerca **@BotFather**
2. Scrivi `/newbot`
3. Segui le istruzioni — ti darà un **token** (una stringa lunga tipo `123456:ABC-DEF...`)
4. Incollalo nel campo `TELEGRAM_BOT_TOKEN`

**Come trovare il tuo Chat ID:**
1. Cerca **@userinfobot** su Telegram
2. Scrivi `/start`
3. Ti risponde con il tuo **Id** — incollalo in `TELEGRAM_CHAT_ID`

Se vuoi la ricerca web negli agenti, aggiungi anche:
```
BRAVE_API_KEY=la-tua-chiave-brave
```
👉 [Ottieni una chiave Brave Search gratuita](https://brave.com/search/api/) (piano Free: 2000 ricerche/mese)

---

## Avvia MyCow

Apri il terminale, vai nella cartella MyCow e scrivi:

```
mycow start
```

Si apre automaticamente il browser su `http://localhost:3333` — questa è la tua dashboard.

---

## Qualcosa non ha funzionato?

Consulta la pagina [Domande frequenti](FAQ).
