---
name: web-design-originale
description: Usa per progettare, costruire, ridisegnare o rifinire la presentazione di siti, web app e app mobile della persona, anche quando nasce un'app nuova, via GitHub o handoff a un altro agente. Non per backend, dati o logica senza effetti visivi.
---

# Web design originale

**Fonte:** `plugins/skill-trasversali/skills/web-design-originale/SKILL.md` nel repository pubblico https://github.com/falker47/skill-trasversali · **Versione 4** (27/12/2026). Se la usi come skill personale copiata da questo file e la copia diverge dalla fonte, segnalalo alla persona invece di scegliere.

**Controllo versione (solo per le copie incollate a mano).** Se la skill arriva dal plugin, salta questo punto: si aggiorna dal marketplace. Altrimenti, una volta per chat e al primo uso, se la sessione può leggere https://raw.githubusercontent.com/falker47/skill-trasversali/main/plugins/skill-trasversali/skills/web-design-originale/SKILL.md, leggi la riga «Versione». Se è più alta di quella qui sopra, fai il lavoro con questa copia e alla fine proponi alla persona di sostituirla con il testo della fonte. Se la fonte non è raggiungibile, usa questa copia senza dirlo.

## Quando applicarla

Progettazione e modifica della presentazione di siti, web app e app mobile (Android/iOS), comprese le attività frontend eseguite tramite GitHub, Claude Code o handoff a un altro agente. Per richieste limitate a backend, dati o logica senza effetti di presentazione non serve. Le preferenze guidano il risultato dentro lo scope autorizzato. Se la persona ha indicato preferenze grafiche diverse (nelle istruzioni, in memoria o nel progetto), prevalgono le sue.

## Preferenze di partenza

Interfacce armoniose, proporzionate, curate graficamente e con poco testo superfluo. Difetti ricorrenti da evitare: titoli, testi e componenti troppo grandi; scrolling continuo anche per funzioni semplici; muri di testo; presentazioni verbosamente descrittive e poco visive.

- Dare spazio ai contenuti e alle azioni utili fin dalla prima schermata; dimensionare titoli e sezioni rispetto alla funzione della pagina.
- Tenere brevi introduzioni, descrizioni e microcopy, eliminando ripetizioni e riempitivi.
- Usare composizione, immagini pertinenti, allineamenti e gerarchie per comunicare, con uno stile coerente con il progetto.
- **Niente scroll verticale non necessario.** Ogni schermata sta nella prima vista: intestazione, contenuto principale, azioni e piè di pagina visibili senza scorrere a 390×664 (telefono, sotto le barre del browser), 768×1024, 1280×720 e 1440×900. Dover scorrere per raggiungere un bottone o un pezzo di interfaccia è un difetto da correggere. Se lo spazio non basta si compatta (titoli, margini, immagini e testi più piccoli o più brevi; sezioni secondarie richiudibili, schede, caroselli) invece di allungare la pagina. Lo scroll resta legittimo solo per contenuti lunghi per natura (elenchi, risultati, articoli, cataloghi), e anche lì le azioni principali restano visibili senza scorrere.

## Applicazione operativa

Preservare design system, asset, gerarchia e scelte già approvate del progetto; evitare nuove librerie o effetti decorativi gratuiti (per quelli scenografici valgono le regole più sotto). Ridurre prima duplicazioni, dimensioni e scroll superflui, senza compromettere contenuti, accessibilità o interazioni. Evitare estetica AI generica (glow, gradienti, card/pill ridondanti) se non pertinente al progetto; mantenere accessibili i dettagli secondari su richiesta. Le metodologie generiche sono coperte dalle skill UI pertinenti (su Claude: `frontend-design`, se è installata); in caso di conflitto prevale questa skill.

## Ricerca visiva e direzione grafica basata su riferimenti reali

Per nuovi progetti UI, nuove schermate significative e redesign/restyling sostanziali, **prima di definire il layout o generare codice**, ricercare e analizzare riferimenti visuali pertinenti, evitando di partire automaticamente da componenti e stili preconfezionati del modello. Scegliere fonti in base al contesto, senza consultarle tutte per principio:

- **Awwwards** per siti web e landing page; **Mobbin**, **Pttrns** e **Refero** per pattern, schermate e flussi di app e prodotti digitali; **Dribbble** per concept e sperimentazioni estetiche, distinguendo i concept dalle interfacce usate in prodotti reali. Utilizzare anche altre fonti autorevoli quando più pertinenti.
- Selezionare un piccolo insieme di esempi verificabili e motivare *quali* pattern utilizzare (composizione, tipografia, navigazione, gerarchie, componenti, colori, stati, microinterazioni) e *perché* sono appropriati al progetto. Conservare link e riferimenti nel brief quando utili alla continuità del lavoro.
- Valutare coerenza con funzione, utenti, identità del prodotto, design system e asset approvati, piattaforma (inclusi i pattern Android/iOS), dimensioni dello schermo, accessibilità, performance e fattibilità tecnica. Una soluzione scenografica ma poco usabile non va adottata.
- Rielaborare i riferimenti in una **direzione grafica originale e riconoscibile**, non copiare letteralmente schermate, marchi, immagini o asset di terzi. Evitare l'estetica ricorrente da *AI slop* (gradienti/glow, grandi titoli, card uniformi, pill e spaziature gonfiate senza ragione) e anche l'originalità decorativa fine a sé stessa: non tutti i prodotti devono avere lo stesso stile.
- Trasferire la direzione e i riferimenti selezionati nei brief per lo strumento visuale disponibile, negli handoff ad altri agenti o ad altre sessioni e nelle implementazioni dirette, distinguendo riferimenti, scelte approvate, codice realizzato e UI effettivamente verificata.

Per micro-fix, bug o piccoli allineamenti mantenere lo stile esistente senza imporre una nuova ricerca. Se le fonti non sono accessibili, dichiarare il limite e lavorare con i riferimenti già verificati o con il design system corrente, senza inventare esempi o sostenere di aver consultato siti non visitati.

## Effetti scenografici da chiamare per nome

Un modello raramente propone questi effetti se nessuno li nomina. Quando si definisce la direzione di un sito nuovo o di un redesign, valutare se **uno** di questi racconta il contenuto meglio di un'immagine ferma. Se sì, proporlo alla persona con il nome, il motivo e il punto della pagina in cui andrebbe; se nessuno è pertinente, non usarne. Se la persona ne nomina uno, partire da questa tabella.

| Nome | Cosa si vede | Quando ha senso | Come farlo leggero |
| --- | --- | --- | --- |
| **Exploded view** | Un oggetto si separa nei suoi componenti, ognuno con la sua etichetta | Prodotti fisici, architetture a strati, «com'è fatto dentro» | Livelli SVG o PNG mossi con `transform`; Three.js solo se esiste già un modello 3D |
| **Before/after hero** | Due versioni della stessa immagine con un divisore da trascinare | Restauri, redesign, fotoritocco, traduzioni, confronti | `clip-path` comandato da un `input type="range"`, che funziona anche da tastiera |
| **Liquid distortion** | L'immagine si increspa come acqua sotto il puntatore o nel passaggio a un'altra | Portfolio e fotografie con poche immagini forti | Filtro SVG `feTurbulence` + `feDisplacementMap` su aree piccole; shader WebGL su immagini grandi |
| **Venom button** | Gocce viscose escono dal bordo del bottone e si fondono tra loro (effetto «gooey») | Un solo bottone principale, in progetti giocosi o di carattere | Filtro SVG `feGaussianBlur` + `feColorMatrix` sullo sfondo; il testo resta fuori dal filtro, così è nitido |
| **Spiral gallery** | Immagini disposte lungo una spirale 3D che ruota | Raccolte di immagini da sfogliare per curiosità, non per cercare | Trasformazioni CSS 3D, con trascinamento e frecce |
| **Particle portrait** | Un volto o un logo fatto di particelle che si disperdono e si ricompongono | Pagine personali, presentazione di una persona o di un marchio | Canvas 2D che campiona i pixel dell'immagine, poche migliaia di punti; WebGL solo oltre |
| **Image accordion** | Strisce di immagini affiancate; quella attiva si allarga e mostra il testo | Da 3 a 6 categorie o progetti da scegliere | Solo CSS (`flex-grow`); su telefono in verticale, con il tocco |
| **ASCII animation** | Un'immagine o un'animazione resa con caratteri di testo | Progetti per sviluppatori, terminale, estetica retro | Canvas, o `<pre>` con `aria-hidden`, a 12-15 fotogrammi al secondo |
| **3D parallax** | Livelli a profondità diverse che si spostano con il puntatore | Illustrazioni e scene già divisibili in piani | `perspective` + `translateZ`; su telefono scena ferma o deriva lenta |
| **Dither explosion** | Una forma a retino di punti che esplode e si ricompone | Un evento, un conto alla rovescia, un solo numero importante | Canvas con matrice di Bayer; i punti si muovono, il dato al centro resta testo vero |

Regole che valgono per tutti:

- Di norma un effetto per pagina, legato a contenuti e immagini reali del progetto. Non in moduli, pannelli di lavoro e strumenti d'uso quotidiano.
- Online molti di questi si attivano scorrendo sezioni molto alte. Qui si comandano con puntatore, tocco, trascinamento o una breve animazione iniziale, e stanno nella prima vista: la regola sullo scroll non cambia.
- Contenuto e azione principale si leggono e si usano anche senza l'effetto: niente informazioni visibili solo al passaggio del mouse, uso possibile da tastiera e tocco, versione ferma con `prefers-reduced-motion`.
- Preferire CSS, SVG e canvas; aggiungere una libreria solo se senza non si può fare, dicendolo prima. Fermare l'animazione quando è fuori vista o la scheda è in secondo piano, e provarla a dimensione telefono.
- Nei brief per altri agenti scrivere il nome inglese **e** cosa si deve vedere: alcuni nomi, come «venom button», non sono standard e da soli vengono interpretati in modi diversi.

## Strumento visuale

Se nella sessione c'è uno strumento di progettazione visuale (per esempio il plugin MagicPath, oppure il tipo artifact **Design** su claude.ai), usarlo **automaticamente** per redesign, rework grafici, esplorazione di una nuova direzione UI e polish sostanziali di siti o web app, senza aspettare una richiesta esplicita. Se non c'è, usare un prototipo HTML pubblicato come artifact o un'anteprima inline. Se la persona chiede uno strumento preciso e non è disponibile, dirlo e chiedere se procedere con l'alternativa.

Prima di usarlo, ispezionare la UI corrente, gli asset e il design system del progetto e trasferire nel brief sia queste preferenze sia le scelte visuali già approvate. Lo strumento visuale non sostituisce la richiesta esplicita più recente della persona, i vincoli del progetto o le fonti operative correnti.

Per micro-fix locali e modifiche cosmetiche circoscritte, intervenire direttamente nel repository quando il passaggio dallo strumento visuale non aggiunge valore materiale. Non usarlo per backend, dati o logica senza effetti di presentazione.

Il suo output è una proposta o un prototipo, non la prova che il prodotto sia stato modificato o pubblicato. L'implementazione effettiva resta nel repository e va verificata con le normali fonti tecniche competenti.

## Altri strumenti su Claude

- **Riferimenti visuali**: pagine pubbliche (Awwwards, Dribbble, Pttrns) con ricerca web e recupero pagine; fonti che richiedono accesso (Mobbin, Refero) tramite Claude in Chrome con la sessione della persona, quando disponibile. Non dichiarare consultata una fonte non effettivamente aperta.
- **Implementazione**: repository via GitHub o Claude Code; handoff a un altro agente quando la persona lo chiede o serve, con un prompt autosufficiente.
- **Verifica visiva**: screenshot del prototipo o della pagina ai breakpoint supportati (browser o rendering locale), quando gli strumenti lo consentono; altrimenti dichiarare il limite.

## Verifica

Per un redesign, prima di rifinire grafica o animazioni, esplicitare per chi è la pagina, cosa deve capire o fare per primo e quale contenuto reale rende il progetto riconoscibile. Confrontare a dimensione d'uso la prima schermata del prototipo con i riferimenti scelti. Osservare cosa domina per dimensione, posizione e contrasto, cosa resta in secondo piano e se occorre scorrere per arrivare all'azione (non deve). Se la gerarchia visibile contraddice le priorità, cambiare la composizione prima di perfezionare il singolo elemento. Dopo un rifiuto estetico, confrontare anche una composizione sostanzialmente diversa.

Verificare la revisione da consegnare sui breakpoint supportati e negli stati interattivi pertinenti. Distinguere ispezione visiva, test funzionali e riscontro di persone reali. Per ogni schermata e stato misurare ai quattro formati della regola sullo scroll, con le sezioni secondarie chiuse, che la pagina non scorra (`document.documentElement.scrollHeight <= innerHeight`) e che nessun controllo interattivo resti sotto il bordo dello schermo. Se il progetto ha test di layout automatici, aggiungervi questo controllo, così la regola regge anche nelle modifiche successive. Per micro-fix circoscrivere la verifica all'area interessata e alle regressioni plausibili.
