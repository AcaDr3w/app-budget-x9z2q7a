# UI

Token, colori, tipografia, componenti: `DESIGN.md`.

## Layout
- Confine unico: mobile ≤767px, desktop ≥768px (`isDesktop()`). Modifiche desktop solo nei media ≥768.
- Mobile: la pagina non scorre, scorrono solo le aree interne. Desktop: la pagina scorre.
- Sheet, + e nav in basso solo su mobile; su desktop c'è il form «Nuova voce» a destra.

## Popup e sheet
- Popup: `body.popup-open`. Bottom sheet: `body.sheet-open`, che blocca il touch e quindi non va usato per i popup.
- Nello sheet scorre solo `.sheet-body`; header e footer fissi.
- Z-index: sheet 10000, popup 10500, toast sopra tutti.
- `setupModalAccessibility()` gestisce Esc e focus; `setupTablistA11y()` le frecce nei tab.
- `closeX(event)` può essere chiamata senza event: proteggi `event.preventDefault()`.

## Trappole CSS
- `button` ha `width: 100%` e `min-height: 44px` globali: i bottoni piccoli vanno esentati, tenendo l'area di tocco col `::before`.
- Per far scorrere un figlio flex: altezza definita sul padre, `min-height: 0` e `overflow-y: auto` sul figlio.
- Niente altezze fisse nelle card delle categorie: tagliano le icone.
- Etichette su mobile: due righe con line-clamp, non `nowrap`.
