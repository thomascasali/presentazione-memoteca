# Presentazione Memoteca: un metodo per lavorare con gli agenti AI

Mazzo bilingue IT/EN che spiega come funziona Memoteca (repo `thomascasali/memoteca`). Pubblicato su GitHub Pages a ogni push su `main`.

## Stack
- reveal.js 5.1.0 da cdnjs (più il plugin notes), nessuna build, nessun npm. I file si aprono anche da `file://`.
- Codice comune: `shared.css` (tema e layout), `shared.js` (lingua, navigazione, tasti), `sim.js` (simulatore).
- Font: Fraunces (titoli), Public Sans (testo), IBM Plex Mono (codice e etichette).
- Export PDF con `?print-pdf`.

## File
| File | Contenuto |
|---|---|
| `index.html` | rimando a `presentazione.html` (conserva query e hash) |
| `presentazione.html` | mazzo principale, 28 slide |
| `sotto-il-cofano.html` | estratti dai file reali del toolkit, 19 slide |
| `sessione-vera.html` | simulatore di dieci sessioni, 3 slide; dati degli scenari in `sim.js` |
| `atto*.html`, `appendice-*.html` | rimandi dai vecchi indirizzi alle pagine nuove |
| `v1/` | versione precedente (cinque atti in React), congelata: non si modifica |
| `assets/` | logo e favicon `memoteca-*.svg`, `og-memoteca.png`, `qr-repo.png` |

Il conteggio slide aggiornato sta nel `README.md`: quando aggiungi o togli slide, aggiorna lì.

## Struttura di una slide
- Ogni `<section>` ha un `id` parlante (es. `skill`, `gate`, `provalo`) e una classe di gruppo che fissa il colore d'accento:
  `g-problem` terracotta, `g-know` teal (conoscenza), `g-agents` blu (orchestrazione), `g-quality` oro (qualità), `g-end` viola (chiusura), `g-app` verde.
- Eyebrow con numero e titolo breve, `<h2>`, corpo in `.body`, note del relatore in `<aside class="notes">`.
- Ogni testo visibile esiste in due versioni: `<span lang="it">` e `<span lang="en">` (anche nelle note: `<div lang="it">` e `<div lang="en">`). Mai una lingua sola.
- Gli indirizzi usano gli `id` delle sezioni: dopo un riordino un vecchio `#/3` porta a un'altra slide, un `#/skill` no. Non rinominare un `id` senza motivo.
- Palette in `shared.css` (`--bg #15120f`, `--text #f4eee3`, accenti `--gold --teal --terra --blue --purple --green`). Contrasto: standard KB `UI-CONTRAST-ACCESSIBILITY.md`.

## Navigazione
Frecce e Spazio per le slide; `I` indice, `L` lingua, `Esc` panoramica, `S` note del relatore. Nel simulatore: Invio o freccia giù per avanzare, `1`-`9` e `0` per lo scenario.

## Verifica prima del push
- Slide a tutto schermo: il contenuto non deve uscire dal canvas. Controlla con uno screenshot headless a 1280×720 nelle due lingue (Chrome `--headless=new --window-size=1280,720 --screenshot`, URL con `?lang=it|en#/<id>`), più la vista mobile se tocchi il layout.
- Simulatore: `_audit.js` (escluso dal repo) si incolla nella console della pagina del simulatore e verifica i dieci scenari nelle due lingue; atteso `ALL OK`.
- Dopo il push: deploy Pages verde (`gh run list --limit 1`) e `curl` sulla pagina pubblica per le stringhe nuove.
- Il push lo decide Thomas: commit in locale, poi si chiede.

## Vincoli di contenuto
- Gli estratti in `sotto-il-cofano.html` si copiano dai file reali del repo Memoteca alla versione indicata, mai riscritti a memoria. Quando esce una versione nuova, allinea il numero (copertina, note, README) e i conteggi di agenti, skill e comandi.
- Nessun percorso privato, IP, porta, id, token, nome di cartella personale o comando di produzione. Gli estratti da progetti privati si ripuliscono.
- Mai nomi di persone terze (solo "il prof", "io", "voi studenti").
- Mai nomi, sigle o abbreviazioni di progetti non pubblici. Citabili, cliccabili con `target="_blank"`: fivbeach.com, maraffaonline.it, tornei.app, beacharena.it, palabvu.it, aibvc.app, clubseries.app, centrosportivo.online. App da store, senza link: FiChess, TeamToDo (e le versioni mobile di BeachArena e ClubSeries). MaraffaOnline non è negli store.
- I conteggi non sono un vanto; i numeri di una storia al passato restano solo se datati.
- Linguaggio piano: chi guarda si avvicina ora alla programmazione agentica. Tono sobrio, regole di `kb:testi-umani`.

## Link
https://thomascasali.github.io/presentazione-memoteca/
