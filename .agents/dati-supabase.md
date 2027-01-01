# Dati e Supabase

## Tabelle
- Base: `months`, `income`, `expenses`, `categories`, `annual_deadlines`, `savings_goals`, `settings`, `sync_state`
- Investimenti: `investments`, `investment_movements`
- Condivise: `people`, `groups`, `group_members`, `group_invites`, `shared_expenses`, `shared_expense_participants`, `shared_debts`. `shared_expense_splits` è legacy.
- Scontrini: `receipt_jobs` e bucket privato `receipts`

## Tipi
- `expenses.id` e quasi tutti i `user_id` sono TEXT, `people.id` è BIGINT, `auth.uid()` è UUID. Nelle policy confronta con `::text` su entrambi i lati.
- Colonne camelCase (`"personId"`, `"groupId"`) sempre tra virgolette in SQL.
- `ADD COLUMN IF NOT EXISTS` non converte una colonna che esiste già.

## Migration
- Due cartelle: `supabase/migrations/` e `migrations/` (001-007, spese condivise). Si eseguono a mano nell'SQL Editor: un file nel repo non prova che sia applicato.
- Ogni nuova tabella: RLS attiva più policy esplicite. RLS senza policy blocca tutto e i dati restano nell'outbox.
- Mai policy che si interrogano a vicenda: usa una funzione `SECURITY DEFINER` come `is_group_member`.
- Chiudi con `NOTIFY pgrst, 'reload schema';`.
- Aggiungi le nuove colonne a `_allowedColumns` nell'adapter, altrimenti non vengono salvate.

## Sync
- Una delete lascia una tombstone (`eb_tomb_*`) e toglie la riga dall'outbox, così non ricompare.
- Il toast offline esce solo su una voce nuova e con il browser davvero offline (`__outboxSilent` durante l'avvio).
