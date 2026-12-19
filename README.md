# dear-ai-models

I modelli AI locali di [dear client](https://github.com/NewModelsTeam), il client per database.
Questo repository contiene solo i pesi dei modelli, nelle release: niente codice.

## dear-ai-sql-1

Il modello che l'assistente di dear client usa quando sceglie «dear AI SQL (sul computer)».
Gira sul computer dell'utente, con llama.cpp: le richieste e lo schema non escono dal computer.

| | |
| --- | --- |
| Modello di partenza | [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B-it) di Google, licenza Apache 2.0 |
| Adattamento | LoRA (Unsloth) su esempi di dear client, unito ai pesi |
| Formato | GGUF, quantizzazione Q4_K_M |
| Dimensione | 3.426.660.640 byte |
| SHA-256 | `7d9e93bb07f677a36e50580d0ed66e26286dc06b13a5763548d83cb03991b89c` |

**Che cosa fa**, nello stesso formato dei prompt di dear client:

- scrive una query da una richiesta in italiano o in inglese, sulle tabelle date;
- corregge un'istruzione a partire dall'errore del database;
- spiega e descrive un'istruzione;
- dice quando la richiesta non si può fare con lo schema dato, invece di inventare colonne.

Dialetti: PostgreSQL, SQLite, MySQL, MariaDB. SQL Server e Oracle non sono ancora negli esempi.

### Misure

Su 472 esempi di domini che il modello non ha visto durante l'addestramento, con le query eseguite
sui motori veri e il risultato confrontato con quello atteso:

| Misura | Gemma 4 E2B-it | dear-ai-sql-1 |
| --- | --- | --- |
| Stesso risultato della risposta attesa | 32,4% | 93,0% |
| Stesso risultato e stesso ordine | 24,2% | 91,9% |
| La query gira senza errori | 83,1% | 97,2% |
| Richiesta impossibile riconosciuta | 0% | 100% |

Gli esempi di prova sono costruiti come quelli di addestramento, su tabelle diverse: con richieste
scritte liberamente da una persona il risultato sarà più basso.

### Una query del modello non si esegue mai da sola

dear client mostra la query proposta e la esegue solo quando l'utente lo decide.

## I file della release

GitHub accetta file fino a 2 GB, perciò il modello è diviso in due parti da unire in ordine:

| File | Byte | SHA-256 |
| --- | --- | --- |
| `dear-ai-sql-1.gguf.part1` | 1.713.330.320 | `4e40ef86b0dc8a3890e5f354e39a7f4eab74e06b33adbd6112c9bedef000cfd6` |
| `dear-ai-sql-1.gguf.part2` | 1.713.330.320 | `41de0cb3290e2e6716ce7bb33c84971f4c8d740bc1ceb8f4f4eb1194a7a602c0` |

dear client scarica le parti, controlla le impronte e le unisce da solo. A mano:

```bash
cat dear-ai-sql-1.gguf.part1 dear-ai-sql-1.gguf.part2 > dear-ai-sql-1.gguf
shasum -a 256 dear-ai-sql-1.gguf
llama-server -m dear-ai-sql-1.gguf --jinja
```

## Licenza

Apache License 2.0, come il modello di partenza: vedi [LICENSE](LICENSE) e [NOTICE](NOTICE).
