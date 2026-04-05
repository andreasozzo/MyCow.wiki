# Il tuo primo agente

In questa guida crei un agente che ogni mattina ti manda le notizie su Telegram. Ci vogliono circa 5 minuti, tutto dalla dashboard — niente codice.

**Prima di iniziare:** assicurati che MyCow sia in esecuzione (`mycow start`) e il browser aperto su `http://localhost:3333`.

---

## Passo 1 — Apri il Wizard

Dalla dashboard clicca **"+ Nuovo agente"** in alto a destra.

Si apre il wizard — una serie di schermate guidate. Puoi sempre tornare indietro.

---

## Passo 2 — Identità

Dai un nome al tuo agente e descrivi cosa fa.

| Campo | Cosa scrivere |
|-------|---------------|
| **Nome** | `notizie-mattina` *(solo lettere minuscole e trattini)* |
| **Descrizione** | `Cerca le notizie del giorno e me le manda su Telegram` |
| **Emoji** | 📰 |

Clicca **Avanti**.

---

## Passo 3 — Quando deve lavorare

Attiva il toggle **"Esegui a orario fisso"**.

Scegli il preset **"Ogni mattina alle 8"**.

Nel campo **"Cosa deve fare?"** scrivi:

```
Cerca le 5 notizie più importanti di oggi in Italia e nel mondo.
Per ogni notizia: titolo, un paragrafo di spiegazione, e la fonte con link.
Scrivi tutto in italiano, tono informativo e chiaro.
```

Clicca **Avanti**.

---

## Passo 4 — Comportamento autonomo

Per questo primo agente **lascia disattivato** il heartbeat. Lo puoi abilitare dopo quando vuoi aggiungere alert urgenti.

Clicca **Avanti**.

---

## Passo 5 — Permessi

| Permesso | Impostazione |
|----------|-------------|
| Ricerche web | ✅ Attivo |
| Leggi e scrivi file | ✅ Attivo |
| Comandi di sistema | ❌ Disattivo |
| Invia Telegram senza chiedermi conferma | ✅ Attivo |

Clicca **Avanti**.

---

## Passo 6 — Skill

Attiva:
- ✅ **brave-search** — permette di cercare su internet

> Se `brave-search` non appare, devi aggiungere `BRAVE_API_KEY` nel file `.env` ([ottienila gratis qui](https://brave.com/search/api/)) e riavviare MyCow.

Clicca **Avanti**.

---

## Passo 7 — Conferma

Controlla il riepilogo e clicca **"Crea agente"**.

Vieni portato alla pagina di dettaglio del tuo agente.

---

## Testa subito l'agente

Non aspettare le 8 di mattina — clicca **▶ Esegui ora** nella pagina dell'agente.

Dopo 20-60 secondi ricevi un messaggio su Telegram con le notizie del giorno.

Se non arriva nulla entro 2 minuti, vai nella scheda **Log** per vedere cosa è successo → [Domande frequenti](FAQ).

---

## Da questo momento

Ogni mattina alle 8:00 il tuo agente si sveglia, cerca le notizie e te le manda. Senza che tu faccia nulla.

Puoi modificarlo, metterlo in pausa, o fermarlo dalla dashboard quando vuoi.

---

**Prossimi passi:**
- [Altre idee di agenti](Idee)
- [Come parlare agli agenti via Telegram](Telegram)
- [Qualcosa non ha funzionato?](FAQ)
