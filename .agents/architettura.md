# Architettura

## File
- `index.html`: tutta la UI. Carica Supabase da CDN, poi `js/supabase-adapter.js`, `js/ui-dialogs.js`, `script.js`, in quest'ordine.
- `script.js`: tutta la logica, in un solo file globale. `style.css`: tutto lo stile.
- `js/supabase-adapter.js`: client, login e `window.db`, un'API in stile Dexie sopra Supabase.
- `service-worker.js`: network first con fallback in cache.
- `supabase/functions/`: `chat-openrouter` (testo), `process-receipt` (scontrini).

## Flusso dati
`initApp()` → `loadCategories()` → `loadMonthData()` riempie `currentData` → `updateUI()` disegna.
Scrittura: `db.<tabella>.put()` → Supabase. Se fallisce, la riga va nell'outbox in `localStorage` (`eb_outbox_*`) e si ritenta al login o al ritorno online.
Le letture uniscono sempre cloud e outbox (`_mergeOutbox`).

## Tab
`switchTab(id)`: `current-month-tab` (Mese), `history-tab` (Analisi), `investimenti-tab`, `future-tab` (Previsioni).
Impostazioni non è un tab: sta in `#accountDrawer`, con popup in `#accountPopups`.

## Dove guardare in `script.js`
- Spese: `saveTransactionFromSheet` (mobile), `addExpense` (desktop), `editExpense`, `payExpense`
- Categorie: `loadCategories`, `getCategoryMacroGroup`, `saveCategory`, `deleteCategory`
- Condivise: da `loadPeopleGroups` a `settleParticipantPortion`
- Analisi: `renderAnalisiMobile`; previsioni: `updateFutureDashboard`
- IA: `invokeAI`; scontrini: `startReceiptJob`
- Backup: `getCompiledBackupData`; Google Drive: `syncToDrive`

## Vincoli
- Lo script CDN di Supabase resta sincrono: l'adapter chiama `createClient()` al parse. Con `defer` l'app non parte.
- Chart.js si carica solo con `ensureChartJs()`; un canvas in un tab nascosto misura 0, quindi disegna a tab attivo.
- `const` e `let` globali in testa al file: dichiarati tardi causano ReferenceError nei callback.
- I tab restano dentro `#mainAppWrapper` > `#appMain` > `.container`: un `</div>` in più li rende bianchi.
- La ricerca aggiorna solo `renderEntriesList()`, mai `updateUI()`.
