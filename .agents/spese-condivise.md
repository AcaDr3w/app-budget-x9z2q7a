# Spese condivise

## Calcolo
- `net = paid - share`. Le righe `settled` sono sempre escluse.
- Nel ledger dell'amico: net < 0 significa che l'amico ti deve (verde), net > 0 che devi tu (rosso).
- `computeSharedSplits()` va chiamata sempre prima di salvare; se torna `error`, toast e stop.
- `getSimplifiedDebts()` semplifica i debiti del gruppo lavorando su copie.

## Preset (`applyPreset`)
- p1: paghi tu, parti uguali. p2: paghi tu, tutto a carico degli altri.
- p3: paga l'altro, parti uguali. p4: paga l'altro, tutto a carico tuo.
- Il pagatore viene dal preset o dai chip della modalità avanzata: nessun selettore «Pagato da».

## Salvataggio
- Salva la parte condivisa se almeno un record non è mio, non se la quota altrui è > 0: altrimenti p4 si perde.
- `pushSharedDebts`: il creditore è chi ha pagato, non l'utente corrente.
- `shared_debts`: alla cancellazione usa `status = cancelled`. `syncSharedDebts` non deve ricreare spese cancellate o create da me.

## Saldo
- Un saldo parziale riduce il record aperto e ne crea uno `settled` per lo storico.
- Salda sta nel footer del dettaglio, non nella lista.

## UI
- Il pannello Dividi non ha scroll proprio: scorre solo `.sheet-body`.
- `.preset-card` resta `display: block`.
