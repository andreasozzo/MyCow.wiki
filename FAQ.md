# Domande frequenti

---

## Installazione

### "Python non trovato"

Python non è installato o manca dal PATH.

1. Scarica Python da [python.org](https://python.org/downloads)
2. Su Windows: durante l'installazione spunta **"Add Python to PATH"** ✅
3. Chiudi e riapri il terminale
4. Riprova l'installazione

---

### "Node.js non trovato" o "claude non trovato"

1. Scarica Node.js da [nodejs.org](https://nodejs.org) — versione LTS
2. Installalo con le opzioni default
3. Chiudi e riapri il terminale
4. Esegui `npm install -g @anthropic-ai/claude-code`
5. Riprova

---

### Il browser non si apre con `mycow start`

Apri manualmente il browser su: `http://localhost:3333`

Se la pagina non carica, controlla il terminale per eventuali messaggi di errore.

---

## Telegram

### Ho creato il bot ma non ricevo messaggi

Controlla nell'ordine:

1. **Il token è giusto?** — Apri `.env`, verifica `TELEGRAM_BOT_TOKEN` (niente spazi o virgolette)
2. **Il Chat ID è giusto?** — Verificalo con [@userinfobot](https://t.me/userinfobot)
3. **Hai avviato una conversazione con il bot?** — Cerca il tuo bot su Telegram e clicca **Start**
4. **Il daemon è in esecuzione?** — Nel terminale deve esserci "MyCow avviato"

---

### Il bot non risponde ai comandi `/`

- Clicca **Start** nella chat con il bot (deve essere avviata almeno una volta)
- Il tuo Chat ID deve essere in `.env` nel campo `TELEGRAM_CHAT_ID`
- Prova con `/status`

---

### "chat_id non autorizzato"

Il tuo Chat ID non è nella lista degli autorizzati. Trovalo con [@userinfobot](https://t.me/userinfobot) e aggiornalo in `.env`. Poi riavvia MyCow.

---

## Agenti

### L'agente non si esegue all'orario programmato

1. MyCow deve essere in esecuzione — lascia il terminale aperto con `mycow start`
2. Dalla dashboard verifica che l'agente non sia "In pausa"
3. Controlla la scheda **Cron** nella pagina dell'agente — deve esserci una "Prossima esecuzione"
4. Verifica che non esista un file `EMERGENCY_STOP` nella cartella MyCow — se c'è, cancellalo

---

### L'agente va in errore o timeout

Gli agenti hanno 5 minuti per completare il task. Se è troppo poco:

- Semplifica il prompt — chiedi meno cose in una singola esecuzione
- Prova un modello più veloce come `claude-haiku` (impostabile dalla dashboard)
- Controlla la scheda **Log** per il messaggio di errore specifico

---

### L'agente non cerca su internet

1. Vai su **Skills** nella dashboard
2. Clicca **Installa** accanto a `brave-search`
3. Aggiungi `BRAVE_API_KEY` nel file `.env` ([ottienila gratis](https://brave.com/search/api/))
4. Riavvia MyCow
5. Nella pagina dell'agente → Tab Skills → attiva `brave-search`

---

### Ho attivato il kill switch per sbaglio (`/stop`)

Il kill switch crea un file `EMERGENCY_STOP` nella cartella MyCow.

Per riabilitare:
1. Vai nella cartella MyCow (es. `C:\Users\tuonome\MyCow` su Windows)
2. Cancella il file `EMERGENCY_STOP`
3. Riavvia con `mycow start`

---

## Dashboard

### La dashboard non si apre

1. MyCow deve essere in esecuzione — nel terminale deve comparire "MyCow avviato"
2. Vai su `http://localhost:3333` nel browser
3. Se non carica, riavvia MyCow

---

### Vedo "Nessun agente" ma ne ho già creati

Verifica che la cartella `agents/` dentro la cartella MyCow contenga le sottocartelle dei tuoi agenti.

---

## Hai ancora problemi?

Apri una segnalazione su [GitHub Issues](https://github.com/andreasozzo/MyCow/issues) descrivendo:
- Cosa stavi cercando di fare
- Cosa è successo
- Sistema operativo (Windows / Mac / Linux)
- Eventuali messaggi di errore
