# Idee — cosa puoi fare con MyCow

Non sai da dove partire? Qui trovi use case concreti, pronti da copiare e adattare.

---

## 📰 Rassegna stampa del mattino

**Cosa fa:** Ogni mattina cerca le notizie più importanti su un argomento che ti interessa (AI, finanza, sport, politica…) e ti invia un riassunto su Telegram.

**Quando:** Ogni giorno alle 8:00

**Cosa ricevi su Telegram:**
```
📰 Notizie di oggi — Mercoledì 5 aprile

1. Titolo notizia 1
   Fonte: Repubblica — Breve sintesi della notizia

2. Titolo notizia 2
   Fonte: Il Sole 24 Ore — Breve sintesi della notizia

3. Titolo notizia 3
   Fonte: Corriere — Breve sintesi della notizia
```

**Skill da installare:** `brave-search`

---

## 💰 Alert quando un prezzo scende

**Cosa fa:** Controlla il prezzo di un prodotto su un sito. Ti avvisa solo quando scende sotto una soglia che hai scelto tu.

**Quando:** Ogni ora (ma ti scrive solo se cambia qualcosa)

**Cosa ricevi su Telegram:**
```
🔔 Alert prezzo!
"Nike Air Max 90" è sceso a 89€ (era 129€)
👉 link al prodotto
```

**Skill da installare:** `web-fetch`

---

## 📋 Report settimanale

**Cosa fa:** Ogni lunedì mattina legge i tuoi appunti o file della settimana e genera un riassunto strutturato.

**Quando:** Ogni lunedì alle 9:00

**Cosa ricevi su Telegram:**
```
📋 Report settimana 14

✅ Completato: 8 task
⏳ In corso: 3 task
🔜 Da iniziare: 5 task

Highlight: Progetto X avanzato del 60%
Blocco: In attesa risposta da Mario
```

---

## 🌤️ Briefing del mattino personalizzato

**Cosa fa:** Ogni mattina ti manda un briefing con meteo, agenda del giorno e una notizia rilevante.

**Quando:** Ogni giorno alle 7:30

**Cosa ricevi su Telegram:**
```
🌤️ Buongiorno! Mercoledì 5 aprile

☀️ Milano: 18°C, soleggiato
📅 Oggi: Riunione 15:00 · Dentista 18:30
📰 Da sapere: [notizia del giorno]
```

---

## 📂 Archiviazione automatica file

**Cosa fa:** Ogni notte controlla una tua cartella, rinomina i file secondo le tue regole e li sposta nelle sottocartelle giuste.

**Quando:** Ogni notte a mezzanotte

**Cosa ricevi su Telegram:**
```
📂 Archiviazione notturna completata
Spostati: 7 file
Cartella: Documenti/Fatture/2026/Aprile/
```

---

## 🔍 Monitor di un sito web

**Cosa fa:** Controlla periodicamente un sito (concorrente, ente pubblico, fornitore) e ti avvisa quando cambia qualcosa — nuovi contenuti, prezzi aggiornati, bandi pubblicati.

**Quando:** Ogni 6 ore (ma ti scrive solo se c'è una novità)

**Cosa ricevi su Telegram:**
```
🔍 Novità su: comune-xyz.it
Rilevato aggiornamento: sezione "Bandi e Gare"
Nuovo: "Bando servizi informatici 2026"
👉 link alla pagina
```

**Skill da installare:** `web-fetch`

---

## 🛠️ Workflow per sviluppatori

### Report dei test notturni

**Cosa fa:** Ogni notte a mezzanotte, un agente scarica il codice più recente, esegue la tua suite di test e ti invia un riassunto su Telegram: quanti test sono passati, quali hanno fallito, e un link al log completo.

**Quando:** Ogni notte a mezzanotte

**Cosa ricevi su Telegram:**
```
✅ Test: 142 passati, 3 falliti
🔴 Falliti: auth.test.js (riga 45)
            payment.test.js (righe 12, 78)
📊 Copertura: 87%
👉 visualizza log completo
```

**Skill:** `git-workflow`, permessi bash

---

### Changelog automatico

**Cosa fa:** Ogni venerdì pomeriggio, un agente legge i commit della settimana, genera una voce di changelog leggibile, la scrive in `CHANGELOG.md` e apre una PR draft per la tua revisione.

**Quando:** Ogni venerdì alle 15:00

**Cosa ricevi su Telegram:**
```
📝 Changelog settimanale creato
PR: #847 — "Changelog settimana 14"
3 feature, 5 bug fix, 2 aggiornamenti docs
👉 visualizza e merge
```

**Skill:** `git-workflow`

---

### Promemoria revisione PR

**Cosa fa:** Ogni 2 ore, un agente controlla il tuo repository GitHub. Se una PR è aperta da più di 24 ore senza revisione, ti invia un promemoria su Telegram con il titolo e il link.

**Quando:** Ogni 2 ore

**Cosa ricevi su Telegram:**
```
⏰ PR in attesa di revisione
"Refactor: Semplifica middleware auth" (#823)
In attesa da: martedì 15:15
👉 revisionare adesso
```

**Skill:** `web-fetch` (per consultare GitHub), `telegram-notify`

---

### Digest degli aggiornamenti dipendenze

**Cosa fa:** Una volta a settimana, un agente scansiona il tuo `package.json` o `requirements.txt`, cerca pacchetti obsoleti, legge i loro changelog via web search e ti invia un digest curato di quali aggiornamenti vale la pena fare e perché.

**Quando:** Ogni lunedì alle 9:00

**Cosa ricevi su Telegram:**
```
📦 Aggiornamenti dipendenze disponibili

🟢 Non-breaking:
   typescript: 5.1 → 5.5 (minor perf fix)
   jest: 29.5 → 29.7 (bug fix)

🟡 Breaking:
   axios: 0.27 → 1.4 (major rewrite)
   
👉 visualizza aggiornamenti
```

**Skill:** `brave-search`, `web-fetch`

---

## Come adattare questi esempi

Ogni agente si crea dal wizard in pochi click. Puoi prendere uno di questi esempi e modificarlo:

- **Cambia l'argomento** — invece di notizie AI, notizie di calcio
- **Cambia l'orario** — invece delle 8:00, alle 12:00
- **Cambia la frequenza** — invece di ogni giorno, ogni settimana
- **Combina più cose** — notizie + meteo + promemoria in un unico messaggio

👉 Vai a [Il tuo primo agente](Primo-Agente) per iniziare subito.
