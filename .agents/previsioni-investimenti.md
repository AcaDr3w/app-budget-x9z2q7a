# Previsioni, investimenti, analisi

## Previsioni
- `updateFutureDashboard()` coordina tutto: base, traguardi, grafico, scadenze.
- `getProjectionBase()`: medie semplici su tutti i mesi in `months`. `buildProjectionSeries()`: 121 punti mensili, cumulo del risparmio medio più la simulazione.
- Scadenza singola: si sottrae nel suo mese. Rata già attiva: è già nella media, quindi si riaggiunge dopo `endMonth`. Rata futura: si sottrae da inizio a fine. Le pagate non contano.
- Patrimonio, simulazione e investimenti sono tre linee separate: mai sommarle.
- Limite attuale: nessuna stagionalità né peso ai mesi recenti, e la serie non scende sotto zero.

## Scadenze
- `annual_deadlines.month` è il mese dell'evento o di inizio; `endMonth` la fine; `day` vuoto vale tutto il mese.
- `plannerFormHTML(p)` genera lo stesso form con prefisso `d` (desktop) o `s` (sheet).

## Investimenti
- `calcInvestStats()` dà il valore attuale; `buildInvestSeries()` applica la crescita composta mensile.

## Analisi
- `renderAnalisiMobile()` serve mobile e desktop: indicatori, anomalie, risparmi.
- Le card IA si generano al tap, mai da sole al render.
