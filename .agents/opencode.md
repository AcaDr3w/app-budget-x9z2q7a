# Sviluppo con DeepSeek via OpenCode

Modello: `opencode-go/deepseek-v4.1-flash`. OpenCode Go espone solo questo nome, senza data della versione.

## Comando
Dalla root del progetto:

```
opencode run --agent build --auto -m opencode-go/deepseek-v4.1-flash --title "<task>" "<brief>"
```

- `--auto` approva da solo modifiche e comandi: parti da un albero git pulito.
- `-f <file>` allega un file, `-s <sessionID>` continua una sessione, `--format json` mostra passi e costi.

## Chi fa cosa
1. Opus scrive il brief.
2. Un thread Haiku lancia il comando, controlla il diff e lo rilancia al massimo una volta con l'errore.
3. Se fallisce ancora, o tocca sicurezza, migration o calcoli di denaro, torna a Opus.

## Brief
- Obiettivo in una frase, file e simboli coinvolti, file `.agents/` da leggere.
- Cosa non toccare, verifica da eseguire.
- Un solo comportamento per brief. Niente commit o push.
