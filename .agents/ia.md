# IA

## Percorso
`invokeAI()` → Edge Function `chat-openrouter` → OpenRouter. La chiave è il secret `OPENROUTER_API_KEY` su Supabase.

## Modelli
- Solo gratuiti: `openrouter/free` o ID con suffisso `:free`, controllati da `isValidFreeModel`.
- Se un modello fallisce si prova il successivo in `FALLBACK_MODELS`. 401 e 403 sono un problema di chiave e fermano subito.
- I modelli gratuiti spariscono spesso: se tutto fallisce, controlla prima le liste.
- `VISION_MODELS` esiste in entrambe le function: tienile uguali.

## Scontrini
- Foto → ridotta → bucket `receipts` → riga in `receipt_jobs` → `process-receipt` → barra di conferma.
- Il client controlla ogni 10 secondi e rilancia i job fermi da più di 2 minuti.
- Foto e job si cancellano alla conferma: la foto non si conserva mai.
- `expense_id` torna come stringa.

## Cambio provider
- URL, chiave, validazione e liste modelli sono scritti in entrambe le function: vanno cambiati in tutte e due.
- Prima di usare OpenCode Go per l'app, verifica che i suoi termini permettano l'uso da un backend.
