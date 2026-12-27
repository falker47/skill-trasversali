# Skill trasversali

Skill per Claude che servono in contesti diversi: al lavoro, nell'uso personale e a chiunque voglia riusarle. Non contengono dati personali, di colleghi o di aziende.

| Comando | Cosa fa |
| --- | --- |
| [/build](plugins/skill-trasversali/skills/build/SKILL.md) | Costruire un'app o un sito con un agente: idea, domande, spec, fette verticali come GitHub Issues, una fetta per sessione con test e passaggio di consegne. |
| [/guida-passo-passo](plugins/skill-trasversali/skills/guida-passo-passo/SKILL.md) | Troubleshooting e procedure al computer guidati un passo alla volta: per ogni passo uno screenshot (reale, dalla guida ufficiale o schema) con il punto da cliccare evidenziato, e un controllo dell'esito prima di andare avanti. |
| [/ricerca-amazon](plugins/skill-trasversali/skills/ricerca-amazon/SKILL.md) | Cercare e confrontare prodotti su Amazon.it, con la ricerca web e gli screenshot della scheda (Claude non può aprire Amazon): prezzo reale sullo storico (Keepa, CamelCamelCamel) invece dello sconto dichiarato, confronto con altri negozi, affidabilità di recensioni e venditore, raccomandazione finale. |
| [/web-design-originale](plugins/skill-trasversali/skills/web-design-originale/SKILL.md) | Progettare, ridisegnare o rifinire la grafica di siti e app: poco testo, nessuno scroll superfluo, riferimenti visivi reali rielaborati in una direzione originale, dieci effetti scenografici da chiamare per nome, verifica ai breakpoint. |

## Skill di altri autori

Dallo stesso marketplace si possono installare anche due plugin di altri autori. Qui c'è solo il collegamento al loro repository, non una copia.

| Plugin | Autore e licenza | Cosa fa |
| --- | --- | --- |
| `mattpocock-skills` | [Matt Pocock](https://github.com/mattpocock/skills), MIT | Domande per chiarire un'idea, spec, ticket, TDD e revisione del codice. `/build` ne richiama `/to-spec` e `/to-tickets`. |
| `impeccable` | [Paul Bakaus](https://github.com/pbakaus/impeccable), Apache 2.0 | Progettare, controllare e rifinire la grafica di siti e app. Comprende la skill ma non gli hook del plugin originale, che partono da soli a ogni modifica di file. |

Sono bloccati su un commit preciso (`sha` in `.claude-plugin/marketplace.json`), quindi non si aggiornano da soli. Prima di cambiare `sha` si legge cosa ha modificato l'autore, poi si corregge la versione scritta nella descrizione.

## Come si installa

- **Claude Code**: `/plugin marketplace add falker47/skill-trasversali`, poi `/plugin install skill-trasversali@skill-trasversali`. Per gli altri due si cambia solo il nome prima della chiocciola, per esempio `/plugin install impeccable@skill-trasversali`.
- **claude.ai**: aggiungi il marketplace da questo repository, oppure crea una skill personale e incolla il testo del file `SKILL.md`.

Ogni skill ha in testa la riga **Fonte** con la versione: una copia con versione più bassa è superata.

## Cosa entra qui

Una skill entra se è utile anche fuori dal contesto in cui è nata e se il testo non contiene nomi, indirizzi, numeri o informazioni riservate. Le skill pensate per i colleghi di un'azienda, o che contengono dati di qualcuno, restano nei repository privati.

Licenza [MIT](LICENSE).
