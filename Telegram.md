# Telegram — come comunicare con gli agenti

Una volta configurato il bot, puoi controllare tutti i tuoi agenti direttamente da Telegram — senza aprire il browser.

Gli agenti ti mandano messaggi automaticamente quando completano un task. Tu puoi rispondergli o mandargli comandi che iniziano con `/`.

---

## Comandi principali

### `/start`
Mostra l'elenco di tutti i comandi disponibili.

---

### `/status`
Mostra lo stato generale: quanti agenti hai, quanti sono attivi, se c'è un problema.

```
MyCow Status
Emergency stop: no
Agenti: 3
Cron attivi: 3
Heartbeat attivi: 2
```

---

### `/agents`
Mostra la lista di tutti i tuoi agenti.

```
Agenti
- notizie-mattina
- monitor-prezzi
- report-settimanale
```

---

### `/run nome-agente`
Esegui subito un agente, senza aspettare l'orario programmato.

```
/run notizie-mattina
```

L'agente si avvia e ti manda i risultati entro un minuto.

---

### `/pause nome-agente`
Metti in pausa un agente. Non eseguirà più i task programmati finché non lo riprendi.

```
/pause notizie-mattina
```

Utile quando vai in vacanza e non vuoi ricevere messaggi.

---

### `/resume nome-agente`
Riprendi un agente messo in pausa.

```
/resume notizie-mattina
```

---

### `/logs nome-agente`
Mostra gli ultimi 5 log — utile per capire se c'è stato un problema.

```
/logs notizie-mattina
```

Risposta:
```
Ultimi log — notizie-mattina
2026-04-05 08:00 [cron] ok (23s)
2026-04-04 08:00 [cron] ok (19s)
2026-04-03 08:00 [cron] errore (timeout)
```

---

### `/schedule nome-agente`
Mostra quando è programmata la prossima esecuzione.

```
/schedule notizie-mattina
→ prossimo: domani alle 08:00
```

---

### `/stop`
⚠️ **Ferma immediatamente tutti gli agenti.**

Usalo solo in caso di emergenza. Per riabilitare, vai nella dashboard → Settings → "Riabilita agenti" (oppure cancella il file `EMERGENCY_STOP` dalla cartella MyCow).

Per fermare un solo agente:
```
/stop notizie-mattina
```

---

### `/skills`
Mostra le skill installate nel sistema.

---

## Scrivi messaggi liberi

Puoi anche scrivere direttamente all'agente senza comandi `/`. Il messaggio viene inoltrato all'agente e lui ti risponde.

```
Tu: Puoi cercarmi anche le notizie di Serie A?
Agente: Certo! Ecco le ultime notizie di Serie A...
```

---

## Non ricevo messaggi — cosa fare

1. Manda `/status` al bot — se risponde, il bot funziona
2. Prova `/run nome-agente` per testare manualmente
3. Se non risponde nulla → [Domande frequenti](FAQ)
