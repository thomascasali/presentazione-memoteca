# Memoteca: un metodo per lavorare con gli agenti AI

Presentation available in English: https://thomascasali.github.io/presentazione-memoteca/?lang=en

▶️ **Vedi la presentazione**: https://thomascasali.github.io/presentazione-memoteca/

La versione precedente (cinque atti in React) resta online in [`v1/`](v1/index.html). I vecchi indirizzi (`atto1-il-problema.html` e simili) rimandano alle pagine nuove.

Presentazione interattiva su come funziona Memoteca (in precedenza `claude-kb-workflow`), rivolta a chi si avvicina alla programmazione: un flusso a tre livelli (sessioni → wiki → KB stabile) per far arrivare all'AI, su ogni progetto, quello che ha imparato lavorando sugli altri.

Bilingue italiano/inglese: italiano di default, `?lang=en` per l'inglese; la scelta si ricorda in `localStorage`.

## Contenuti

Il toolkit si chiama Memoteca (repository `thomascasali/memoteca`, in precedenza `claude-kb-workflow`): logo e favicon in `assets/memoteca-*.svg`, inline in versione scura nelle pagine.

Tre voci raggiungibili dall'indice `index.html`. Lingua italiana di default, `?lang=en` per l'inglese; `I` torna all'indice, `L` cambia lingua, `Esc` apre la panoramica, `S` le note del relatore.

| Voce | File | Contenuto | Slide |
|------|------|-----------|-------|
| Presentazione | `presentazione.html` | Cosa si porta in altri strumenti e corrispondenze con Codex, il problema, cosa offre già Claude Code, l'idea, i tre livelli e l'esame di promozione, comandi, inizio sessione e standard per contesto, lead e agenti (quattro livelli di modello), gate del reviewer, review log, skill, pattern, fonte unica, ripristino, il quadro completo, limiti, installazione come plugin | 28 |
| Sotto il cofano | `sotto-il-cofano.html` | Estratti dai file del toolkit 0.8.1: bootstrap, CLAUDE.md, orchestratore, agente, skill, agente e skill a confronto, un comando, skill e comando a confronto, riepilogo dei tre file, una regola che vale sempre, scheda di standard, pagina wiki, KB stabile, il giro completo | 19 |
| Una sessione vera | `sessione-vera.html` | Simulatore di dieci sessioni di lavoro in tre parti, conoscenza, orchestrazione e qualità (Invio o freccia giù per avanzare, 1-9 e 0 per lo scenario) | 3 |

Codice comune in `shared.css`, `shared.js` e `sim.js`. Solo reveal.js 5.1.0 da cdnjs, nessuna build. Export PDF con `?print-pdf`.

## Versione precedente (v1)

I file sono in `v1/`: stesso contenuto e stessi link relativi di prima.

| Atto | Titolo | Argomenti | Slide |
|------|--------|-----------|-------|
| 1 | Il problema | L'amnesia dell'AI, prodotti reali gestiti nei ritagli di tempo, l'idea di Karpathy | 6 |
| 2 | L'architettura | I tre livelli, l'esame di promozione, l'orchestra di agenti | 6 |
| 3 | Le tre storie | 10 agenti fantasma e il bug dei 4 caratteri; il recupero in un'ora e la memoria vista dall'alto; i 26 errori | 10 |
| 4 | La macchina completa | Il workflow end-to-end, l'orchestrazione parallela, wiki e KB anche per gli agenti, le skill in pratica, cosa c'è nel repo | 7 |
| 5 | Perché lo regalo | Mappa vs territorio, le 3 lezioni trasferibili, come provarlo | 6 |
| Appendice | Sotto il cofano | Estratti reali dal repo pubblico: bootstrap di sessione, CLAUDE.md globale e di progetto, orchestratore, agente, skill, pagina wiki, KB stabile | 10 |
| Appendice B | Una sessione vera | Simulatore a 3 scenari (Flutter, portale web, debug) con terminale e pannello attori | 3 |

## Caratteristiche (v1)

- **48 slide** interattive in 5 atti più due appendici
- **4 simulatori interattivi veri** (viaggio di un fatto attraverso l'esame, orchestra in azione, spot the bug, sessione reale a 3 scenari)
- Design moderno con tema scuro, palette diversa per ogni atto
- Navigazione da tastiera (frecce, spazio, ESC, tasti numerici 1-9)
- Responsive per mobile, tablet e proiettore/LIM

## Tecnologie (v1)

- HTML5 + CSS3
- React 18 (via CDN, zero build)
- Babel standalone (transpiler JSX in-browser)
- Google Fonts (Fraunces, Public Sans, IBM Plex Mono)

Nessun bundler, nessun `npm install`: ogni file HTML è autonomo e si apre anche direttamente da `file://`.

## Come usarla in locale

1. Apri `index.html` nel browser (doppio click, oppure trascinalo nel browser)
2. Naviga tra gli atti cliccando sulle card della dashboard
3. Dentro un atto usa le frecce ← → o i pulsanti in basso per navigare tra le slide
4. Premi ESC per tornare all'indice, oppure un tasto da 1 a 9 per saltare direttamente a una slide

Non serve un server locale: essendo tutto CDN-based, funziona anche offline se il browser ha già in cache gli script (altrimenti serve una connessione internet per caricare React/Babel/i font da CDN).

## Come pubblicarla su GitHub Pages

1. Crea un repository GitHub (es. `presentazione-kb-workflow`) e carica il contenuto di questa cartella sul branch `main`
2. Vai su **Settings → Pages** del repository e imposta la sorgente su **GitHub Actions**
3. Il workflow incluso in `.github/workflows/static.yml` fa il deploy automatico ad ogni push su `main`
4. Dopo il primo deploy la presentazione sarà raggiungibile su `https://<tuo-utente>.github.io/<nome-repo>/`

Il workflow non richiede build step: pubblica l'intera cartella così com'è, perché tutti i file sono già HTML statico pronto per il browser.

## Autore

Thomas Casali — [GitHub](https://github.com/thomascasali) · [LinkedIn](https://www.linkedin.com/in/thomascasali/)
