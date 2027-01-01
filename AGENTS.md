# AGENTS.md

## Scopo
EcoBilancio Pro: PWA di finanza personale in italiano (spese per macro/micro categorie, previsioni, consigli IA).
Stack: HTML/CSS/JS vanilla senza build, Supabase (auth, Postgres con RLS, Edge Functions), frontend su GitHub Pages. Futuro: app Android nativa.

## Comandi
| Azione | Comando |
|---|---|
| Sintassi JS | `node --check script.js` (anche `js/*.js`) |
| Avvio locale | `python -m http.server 8765` dalla root |
| Cercare simboli | `codegraph explore "<simbolo o domanda>"` |
| Aggiornare il grafo | `codegraph sync` |

Non esistono ancora test, lint o typecheck: non dichiarare che passano.

## Regole
- Modifica minima. Nessun refactor non richiesto, nessuna nuova dipendenza.
- Soldi: leggi gli importi con `parseAmountInput()`/`getSheetAmount()` e arrotonda con `roundMoney()`. Mai `parseFloat` diretto su un input.
- ID: confronta con `sameId(a, b)`, mai `===` (dal cloud tornano stringhe).
- Click: `data-act` + `data-args`, mai `onclick` inline. Dialoghi: `showPromptDialog`/`showConfirmDialog`/`showToast`.
- Dopo una modifica a JS o CSS alza `?v=` in `index.html` e `CACHE_NAME` in `service-worker.js`.
- Nuova tabella o colonna: migration con RLS e policy, più allowlist in `js/supabase-adapter.js`.
- Nessun segreto nel repo: è pubblicato. Chiavi IA solo nei secret di Supabase.

## Esplorazione
1. Apri `.agents/index.md` e leggi solo i file del tuo task.
2. CodeGraph. Se non basta: `git grep -n "<pattern>" -- <file>` (`rg` e `fd` non sono installati nella shell).
3. Leggi solo l'intervallo di righe che serve: `script.js` ha 8800 righe, `style.css` 7300.
4. Non aprire più di 3 file senza una nuova ipotesi.

## Memoria
- Solo fatti stabili, in `.agents/<argomento>.md`; indice in `.agents/index.md`.
- Regole di scrittura: `.agents/memory-protocol.md`.

## Ruoli
- Opus: pianificazione, architettura, debugging difficile, sicurezza, migrazioni, review.
- DeepSeek via OpenCode: sviluppo ordinario su brief chiuso. Vedi `.agents/opencode.md`.
- Chi sviluppa su brief non fa commit, push, deploy o migrazioni: consegna il diff.

## Done
- `node --check` passa e il flusso toccato è stato provato nel browser a 390px e 1280px, o è scritto che non è stato provato.
- Diff minimo. Memoria aggiornata solo se è cambiato un fatto stabile.
