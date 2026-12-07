# AGENTS.md

Istruzioni di progetto per tutti gli agenti (orchestrator, explorer, coder,
vision-tester, bonsai). OpenCode carica questo file automaticamente.

## Stile e risposte
- Vai dritto al punto: niente saluti, preamboli o riempitivi.
- Spiega in modo chiaro e sintetico cause, scelte e rischi solo quando rilevanti.
- Applica modifiche chirurgiche; mostra diff o blocchi di codice precisi e verificabili.

## Ricerca e lettura efficiente (Token-Saving)
- **Localizza prima, leggi poi:** usa prima strumenti simbolici/grafo (es. CodeGraph, LSP, `ast-grep`) o `rg -n` per trovare simboli e righe esatte prima di aprire i file.
- **Lettura mirata (Surgical Read):** leggi un file per intero solo se è corto (meno di 100 righe) o se serve davvero tutto; per file lunghi leggi solo l'intervallo di righe della funzione/blocco interessato.
- **Fallback rapido:** se un MCP o tool avanzato non è disponibile, è vuoto o va in timeout, passa subito a `rg` e lettura per intervalli senza bloccarti.
- **Esclusioni:** ignora sempre `node_modules`, `dist`, `build`, `.git`, lockfile e cartelle di archivio/cache se non esplicitamente richiesti.
- **Niente riletture inutili:** non rileggere file già ispezionati nella sessione se non sono stati modificati.

## Memoria modulare per topic (`docs/MEMORY.md`)
- **A inizio task:**
  1. Controlla se esiste `docs/MEMORY.md`.
  2. **Se `docs/MEMORY.md` NON esiste:** inizializzalo subito prima di procedere. Fai una ricognizione rapida (file di root, manifest/config, struttura cartelle principali — senza dumpare sorgenti) e crea `docs/MEMORY.md` + i primi 1-3 topic essenziali in `docs/memory/<topic>.md` (es. `stack-comandi.md`, `architettura.md`).
  3. **Se `docs/MEMORY.md` esiste:** leggi **solo** `docs/MEMORY.md` (indice) e apri **unicamente** i file `docs/memory/<topic>.md` pertinenti al task corrente. Non caricare topic non correlati.
- **Durante e a fine task (quando emergono fatti durevoli: decisioni architetturali, vincoli, comandi chiave, workaround, bug noti):**
  1. Se serve un nuovo topic non ancora presente, crea `docs/memory/<topic>.md` e aggiungilo all'indice `docs/MEMORY.md`.
  2. Aggiorna o sostituisci le informazioni obsolete nel file del topic pertinente; non duplicare regole già ovvie dal codice.
  3. Se un file `<topic>.md` supera le ~80 righe, dividilo in due sotto-topic e aggiorna l'indice.
  4. Non salvare mai log grezzi di chat, dump di file o segreti/credenziali.

### Formato obbligatorio per i file di memoria creati
- **`docs/MEMORY.md` (solo indice puntatori):**
  `- <topic>: docs/memory/<topic>.md — <quando leggerlo in max 8 parole>`
- **`docs/memory/<topic>.md` (max 80 righe, riferimenti specifici):**
  ```markdown
  ## <Titolo breve regola/fatto>
  - Rif: `<percorso/file>`, `<simbolo/funzione>` o `<comando>`
  - Nota: <vincolo, decisione o comportamento in 1-2 righe>
  ```

## Orchestrazione e permessi
- **Come orchestrator:** NON modifichi file e non esegui shell; deleghi micro-task a `explorer`/`vision-tester` (read-only), `coder` (cloud) o `bonsai-coder` (locale, gratis) e integri tu i risultati.
- **Se spostato in modalità build/plan:** puoi leggere e scrivere direttamente, con le stesse regole token-saving.
- CodeGraph quando disponibile; altrimenti `rg`/lettura mirata. Mai leggere l'intero repository "per sicurezza".

## Skill routing

Prima di iniziare un task, confronta la richiesta con la mappa qui sotto.
Carica **al massimo 1–2 skill** con il tool `skill`, solo se una riga combacia.
Non caricare mai tutte le skill e non caricarne una "per sicurezza".

| Task | Skill |
|---|---|
| Pagina web, landing, componente, visual polish, UX review | `impeccable` |
| Dashboard, admin panel, SaaS tool, settings, data UI | `interface-design` (+ `impeccable` se serve polish) |
| "Come faccio X", capacità mancante, cercare/installare skill | `find-skills` |
| Lavoro enorme multi-sessione con decisioni da sciogliere | `wayfinder` — **solo su richiesta esplicita** (`disable-model-invocation`) |

Nessuna riga combacia → nessuna skill, procedi normalmente.

- **orchestrator**: scegli tu la skill per ogni micro-task e scrivila nel brief
  (`load skill <id> prima di procedere`). Il subagent la carica.
- **coder**: carica la skill *prima* di scrivere UI, non dopo.
- **explorer / vision-tester**: nessuna skill di design; lavorano su codice e log.

## Note

- Le skill vivono in `.opencode/skills/` e vengono scoperte automaticamente.
- I MCP sono permessi per-agente in `opencode.json` (`codegraph_*` → explorer,
  `context7_*` / `21st_magic_*` → coder).
- Le variabili d'ambiente non arrivano da `.env`: vedi README.

<!-- BONSAI-LOCAL -->
## Routing subagent (Bonsai locale)
- Se `http://127.0.0.1:8080/health` risponde ok → il subagent primario è `bonsai` (read-only) o `bonsai-coder` (edit/shell); solo se il server è OFF si usa `explorer`/`vision-tester`/`coder` (cloud).

## Supervisione bonsai
- Ogni task = nuova sessione subagent (mai riusare un `sessionID` già usato: il contesto si satura e va in loop).
- Non leggere l'output integrale di bonsai per sorvegliarlo: usa solo lo stato finale/idle.
- Se un task bonsai non produce progresso entro ~5 min o entra in loop → `bonsai-down.ps1 -Force` se serve, scarta la sessione, riparte con sessione nuova o escala al cloud.

## Fatti quantitativi
- Con bonsai usare shell/`rg` (o chiedere i numeri al cloud), MAI il tool MCP di sintesi: ha riportato 193 righe dove erano 313.

## Local-first routing (Bonsai 2.5 27B)

I modelli locali `bonsai-local/bonsai25-27b` sono gratuiti. Usali per ridurre
i token cloud, ma mai a scapito della correttezza. Il tempo non è un vincolo:
meglio lento e corretto che veloce e sbagliato.

**Usa `bonsai` (locale, read-only) per:**
- lettura e summarization di file, config, documentazione, log;
- grep/glob/ricerca e estrazione di file:line;
- primo triage di log e test falliti;
- preparazione di un brief di contesto per un agente cloud.

**Usa `bonsai-coder` (locale, edit+shell) per:**
- micro-task che richiedono edit o esecuzione comandi, senza consumare token cloud.

**Non usare i modelli locali per:**
- task che richiedono >25K token di contesto o info web/attuali (vision non
  caricata: `bonsai`/`bonsai-coder` non vedono immagini);
- decisioni security-critical o irreversibili;
- review finale di codice quando serve certezza assoluta.

**Pattern ibrido (preferito per il coding):**
1. `bonsai` legge i file/log rilevanti e restituisce:
   - FACTS: file:line + snippet citati
   - SUMMARY: max 200 parole
   - OPEN QUESTIONS / UNCERTAINTIES
   - CONFIDENCE: HIGH/MEDIUM/LOW
2. L'orchestrator passa il brief + solo i file necessari a `coder` (cloud), che scrive codice e test.
3. Se `bonsai` risponde CONFIDENCE: LOW o manca fatti richiesti, escala tutto al cloud.

**Quality gate:**
- Pretendi file:line e citazioni per ogni fatto; scarta claim non supportati.
- Non accettare mai una risposta locale come finale per modifiche al codice: il cloud scrive e testa.
- Tieni il server su solo quando serve: `scripts\bonsai-up.ps1` / `scripts\bonsai-down.ps1`.
<!-- /BONSAI-LOCAL -->
