# Spese e categorie

## Spese
- Prevista aperta: `isOpenPlanned(e)`, cioè `planned > 0`, `actual` a 0 e non `settled`. I totali delle previste usano solo queste.
- `payExpense` copia `planned` in `actual` e mette `settled = true`.
- Da prevista a sostenuta si modifica la stessa riga, senza cloni.
- Lo sheet mobile salva una volta sola (`sheetSaveInFlight`).
- Importo: input di testo con tastierino decimale, mai ruote. `1.200` vale 1200, `1.200,50` vale 1200,5.
- Ricorrenti: solo mensili, con `saveRecurringClones` e `recurringGroupId`.

## Categorie
- Fonte di verità: `userMacroCategories`, con le sole chiavi `casa`, `cibo`, `veicoli`, `svago_altro`. I nomi vecchi passano da `foldLegacyMacroKeys()`.
- `userCategories` è la lista piatta derivata. `CATEGORIES_MAP` dà icone e valori iniziali, non l'elenco dell'utente.
- Per il gruppo usa `getCategoryMacroGroup()`.
- Eliminare una categoria sposta le sue spese in «Varie», che non si elimina.

## Previsione per categoria
`getCategoryForecasts()` può suggerire il valore del mese scorso sulle card, ma quel valore non entra mai nei totali.

## Inserimento rapido
- Il + della nav mobile apre il radiale: macro, poi micro. Un secondo tap avvia la voce.
- La voce passa dall'IA con l'elenco reale delle categorie e deve restituirne una identica.
