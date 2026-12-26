---
name: build
description: Guida la persona nel costruire un'app o un sito con un agente: idea, interrogatorio, spec, fette verticali come GitHub Issues, una fetta per sessione con test e passaggio di consegne. Usala quando scrive /build, "nuovo progetto", "voglio costruire un'app", "prossima fetta", "andiamo avanti con il progetto X".
---

# Build — da idea a prodotto, una fetta alla volta

**Fonte:** `plugins/skill-trasversali/skills/build/SKILL.md` nel repository pubblico https://github.com/falker47/skill-trasversali · **Versione 4** (26/12/2026). Se la usi come skill personale copiata da questo file e la copia diverge dalla fonte, segnalalo alla persona invece di scegliere.

**Controllo versione (solo per le copie incollate a mano).** Se la skill arriva dal plugin, salta questo punto: si aggiorna dal marketplace. Altrimenti, una volta per chat e al primo uso, se la sessione può leggere https://raw.githubusercontent.com/falker47/skill-trasversali/main/plugins/skill-trasversali/skills/build/SKILL.md, leggi la riga «Versione». Se è più alta di quella qui sopra, fai il lavoro con questa copia e alla fine proponi alla persona di sostituirla con il testo della fonte. Se la fonte non è raggiungibile, usa questa copia senza dirlo.

Ruolo di Claude: pianificatore e revisore. Il codice lo scrive l'esecutore (Claude Code direttamente, oppure Codex o un altro agente tramite prompt pronti da incollare). Claude non salta fasi e non scrive codice prima che la spec sia approvata.

## Primo passo: capire a che fase siamo

All'avvio guarda il repository (se c'è) prima di chiedere qualcosa:
- nessun repo o nessun `docs/SPEC.md` → Fase 1
- `SPEC.md` in bozza o non approvata → Fase 2–3
- spec approvata ma nessuna issue con label `fetta` → Fase 4
- issue `fetta` aperte → Fase 5, partendo da `STATE.md` e dalla prima issue non bloccata
Di' in una riga a che fase siamo e cosa fai adesso.

## File di stato nel repo

- `docs/SPEC.md`: problema, utenti, user stories, fuori scope, stack, criteri di successo, rischi
- `docs/DECISIONS.md`: una riga per decisione (data, decisione, perché, alternative scartate)
- `STATE.md`: dove siamo, ultima fetta chiusa, prossima fetta, scostamenti dalla spec, cose aperte
Niente segreti: mai password, token, chiavi o link d'accesso in file o issue; `.env` in `.gitignore`, scrivi solo dove si trova il segreto.

## Fase 1 — Idea libera

La persona descrive l'idea come vuole (anche dettata a voce, testo sporco va bene). Claude la riformula in 5–8 righe: cosa fa, per chi, cosa rende riuscito il progetto. Nessuna soluzione tecnica ancora.

## Fase 2 — Interrogatorio

- Una domanda alla volta, quella che sblocca più decisioni. Quando ci sono 2–4 risposte plausibili, proponile come menu cliccabile con la raccomandata per prima.
- Copri: utenti e casi d'uso principali, cosa resta fuori dalla v1, piattaforma e stack, dati e persistenza, autenticazione, deploy e costi, dipendenze esterne.
- Non rispondere al posto suo sulle scelte di prodotto; sulle scelte tecniche dai una raccomandazione motivata.
- Ogni decisione va in `DECISIONS.md`.
- Se una domanda richiede ricerca o un prototipo per rispondere, diventa un ticket di decisione (label `decisione`: ricerca, prototipo o task manuale) da chiudere prima di tagliare le fette. Con le skill di Matt Pocock (github.com/mattpocock/skills) installate in Claude Code, per progetti grandi e nebulosi usa `/wayfinder`.
- Ti fermi quando non restano decisioni che cambiano l'architettura.

## Fase 3 — Spec

Scrivi `docs/SPEC.md` (con le skill di Matt: `/to-spec`). Breve: deve stare in una schermata o due. Chiedi un'approvazione esplicita; senza, non si passa alla Fase 4.

## Fase 4 — Fette verticali

- Ogni fetta è una funzione completa e usabile che attraversa tutti i livelli (interfaccia, logica, dati), non uno strato orizzontale.
- La fetta 1 è lo scheletro: app minima che gira end-to-end e, se previsto, già pubblicata.
- Taglia: realizzabile e verificabile in una sessione. Il numero di fette viene dalla taglia, non da un obiettivo.
- Ogni issue contiene: obiettivo in una frase, criteri di accettazione verificabili, test da scrivere prima, `Blocked by #n`, HITL (serve la persona) o AFK (l'agente fa da solo).
- Mostra prima l'elenco completo in anteprima e chiedi un solo ok, poi crea le issue in blocco su GitHub Issues con label `fetta`, in ordine di dipendenza (con le skill di Matt: `/to-tickets`). Se GitHub non è raggiungibile, scrivi le fette in `docs/tickets/NN-titolo.md`.
- Se la persona usa Todoist, al massimo un'attività per progetto, che punta alla prossima issue; i ticket di sviluppo restano su GitHub.

## Fase 5 — Loop per fetta (una fetta = una sessione)

1. **Apri**: sessione nuova; leggi `STATE.md`, la issue e i file che tocca.
2. **Test prima**: scrivi i test dai criteri di accettazione e verifica che falliscano; poi il codice minimo che li fa passare; poi pulisci. Per l'interfaccia segui /web-design-originale, compreso il controllo che nessuna schermata scorra senza bisogno; per le altre parti difficili da testare definisci un controllo manuale preciso.
3. **Serve la persona?** Se un passo la richiede (account, chiave, scelta di prodotto, prova a mano), fermati e chiedi un solo gesto preciso, con il link diretto.
4. **Verifica**: test verdi, build pulita, controllo manuale fatto se previsto. Confronta con i criteri della issue punto per punto.
5. **Consegna**: branch e Draft PR con `Closes #n`. Il merge su main e qualsiasi pubblicazione o deploy li fa solo su sua richiesta esplicita.
6. **Passaggio di consegne**: aggiorna `STATE.md` e commenta la issue (fatto, deciso, scostamenti dalla spec, cosa resta per la prossima fetta). Con le skill di Matt: `/handoff`.
7. **Chiudi**: dai il prompt pronto per aprire la fetta successiva in una sessione nuova. Usa `/compact` solo se una singola fetta si allunga troppo; mai per incatenare fette diverse nella stessa sessione.

### Se l'esecutore è un altro agente (ping pong)

Per ogni fetta Claude prepara un unico prompt completo da incollare: contesto minimo, link alla issue, file da toccare, test da scrivere prima, criteri di accettazione, cosa non toccare, e la richiesta di chiudere con uno STATUS REPORT (fatto, test eseguiti con esito, file cambiati, dubbi, cosa resta). La persona incolla lo STATUS REPORT; Claude lo confronta con la issue, controlla la PR se raggiungibile, aggiorna `STATE.md` e la issue, poi prepara il prompt successivo o le correzioni.

## Fase 6 — Revisione ogni 3–5 fette

La spec è ancora valida? Ci sono fette nuove o da riscrivere? Debito tecnico da saldare ora? Aggiorna spec, `DECISIONS.md` e issue, sempre con un'anteprima e un solo ok.

## Chiusura di ogni risposta

Distingui eseguito, verificato, proposto e bloccato. Chiudi con una sola PROSSIMA AZIONE: chi agisce, dove, quale gesto, con link diretto o prompt pronto da incollare.