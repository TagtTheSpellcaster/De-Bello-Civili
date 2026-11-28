# De Bello Civili

Gioco di strategia a informazione nascosta ambientato nell'antica Roma: due legioni si affrontano su una plancia 10×10, ciascuna con 40 pedine di cui l'avversario non conosce il grado. Vince chi cattura per primo l'Aquila nemica.

![Versione](https://img.shields.io/badge/versione-1.2-8a6d3b)
![Licenza](https://img.shields.io/badge/licenza-AGPL--3.0-blue)
![HTML](https://img.shields.io/badge/HTML-file%20singolo-e34f26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Piattaforma](https://img.shields.io/badge/piattaforma-browser%20desktop-lightgrey)
![Lingua](https://img.shields.io/badge/lingua-italiano-informational)

[Puoi giocarci qui](https://tagtthespellcaster.github.io/De-Bello-Civili/)

## Caratteristiche

- Partita giocatore contro IA, in un solo file HTML, senza installazione né librerie JavaScript.
- Schieramento iniziale libero: scambio con due clic o trascinamento, modelli automatici, specchio, salvataggio e caricamento.
- Tre livelli di IA (facile, normale, difficile).
- L'IA **non conosce** i gradi delle tue pedine coperte: li ipotizza solo da ciò che è visibile e dal tuo comportamento (vedi [L'intelligenza artificiale](#lintelligenza-artificiale)).
- Tooltip con nome e valore sulle pedine visibili (le tue e quelle avversarie già rivelate), attivabili e disattivabili dal pannello «Partita».
- Pulsante «Suggerisci» che indica una mossa, calcolata anch'essa solo su informazioni pubbliche.
- Interfaccia che sta interamente nella finestra del browser su desktop.

## Avvio rapido

1. Scarica `index.html`.
2. Aprilo in un browser moderno (testato con Chromium).
3. Schiera le pedine, scegli il livello dell'IA e premi **Inizia partita**.

Il titolo usa il font Google *Cinzel*, caricato da Google Fonts: senza connessione il titolo ricade su Georgia, senza altri effetti. Lo schieramento salvato e il livello dell'IA sono memorizzati nel `localStorage` del browser.

---

## Regole del gioco

### 1. Scopo

Ogni giocatore comanda una legione di 40 pedine. **Si vince catturando l'Aquila (F) avversaria.** L'Aquila non si muove e non attacca: va raggiunta e attaccata da una qualsiasi pedina mobile.

### 2. Le fazioni

| Fazione | Colore | Riferimento storico |
|---|---|---|
| Legio Caerulea | blu | i pompeiani |
| Legio Rubra | rossa | i cesariani |

Il giocatore umano è sempre disposto nella parte bassa della plancia, qualunque sia la sua fazione; l'IA occupa la parte alta. Il pulsante «Scambia fazioni» (disponibile solo durante lo schieramento) cambia il colore controllato, mantenendo la disposizione delle tue pedine. **La Legio Caerulea muove per prima**: se controlli la rossa, la prima mossa è dell'IA.

### 3. La plancia

La plancia è una griglia di 10×10 caselle. Al centro si trovano due laghi di 2×2 caselle (colonne 3–4 e 7–8, righe 5–6, contando da 1 da sinistra e dall'alto). Le caselle d'acqua sono **invalicabili**: non si possono occupare, attraversare o attaccare attraverso di esse. Le quattro file in alto appartengono all'IA, le quattro in basso al giocatore; le due file centrali sono libere e ospitano i laghi.

### 4. Le pedine

Ciascuna legione dispone di 40 pedine. Il grado più alto prevale in combattimento (con le eccezioni descritte più avanti).

| Grado | Unità | Quantità | Mobilità |
|---|---|---|---|
| 10 | Legato legionario | 1 | 1 casella |
| 9 | Tribuno laticlavio | 1 | 1 casella |
| 8 | Prefetto del campo | 2 | 1 casella |
| 7 | Tribuno angusticlavio | 3 | 1 casella |
| 6 | Primipilo | 4 | 1 casella |
| 5 | Centurione | 4 | 1 casella |
| 4 | Signifero | 4 | 1 casella |
| 3 | Geniere (*Faber*) | 5 | 1 casella |
| 2 | Legionario | 8 | **più caselle in linea retta** |
| 1 | Esploratore (*Speculator*) | 1 | 1 casella |
| B | Triboli | 6 | immobili |
| F | Aquila | 1 | immobile |

Le pedine sono coperte: ogni giocatore vede il grado soltanto delle proprie. Le pedine avversarie mostrano il dorso della fazione finché non vengono rivelate in combattimento.

### 5. Schieramento

Prima dell'inizio ciascun giocatore dispone tutte le sue 40 pedine nelle quattro file della propria zona, **occupandole per intero**: lo schieramento è quindi una permutazione delle pedine sulle 40 caselle e qualsiasi disposizione è valida (anche l'Aquila in prima fila, anche se non è consigliabile).

Strumenti per il giocatore umano:

- **Scambio**: clic su una pedina della tua zona, poi su un'altra, per scambiarle. Un secondo clic sulla stessa pedina annulla la selezione.
- **Trascinamento**: trascina una pedina su un'altra (mouse o touch).
- **Genera schieramento**: crea una disposizione con uno dei modelli *Bilanciato*, *Difensivo* (Aquila protetta da Triboli sui lati e davanti), *Aggressivo* (pochi Triboli a guardia dell'Aquila, ufficiali in avanti) o *Casuale*.
- **Specchia**: inverte la disposizione da sinistra a destra.
- **Salva / Carica**: memorizza nel browser lo schieramento e lo ripristina in seguito.

L'IA schiera la propria legione in modo autonomo, con uno dei tre modelli strutturati scelto a caso. Lo schieramento dell'avversario resta coperto.

Lo schieramento si può modificare solo prima di premere «Inizia partita».

### 6. Svolgimento del turno

I giocatori muovono alternativamente. A ogni turno si muove **una sola pedina**, con **una sola azione**: spostarsi su una casella libera oppure attaccare una pedina avversaria. Non è consentito passare il turno quando si ha una mossa disponibile.

Per giocare: seleziona una tua pedina mobile; le destinazioni possibili si evidenziano in verde (movimento) o in rosso (attacco). Clicca la destinazione per eseguire la mossa.

### 7. Movimento

- Le pedine mobili si spostano di **una casella in orizzontale o in verticale**. Le diagonali non sono consentite.
- Il **Legionario (2)** può invece percorrere **quante caselle libere vuole** in linea retta, in orizzontale o in verticale. Può attaccare la prima pedina avversaria che incontra lungo la linea, purché tra lui e il bersaglio non vi siano caselle occupate o d'acqua.
- Non si può entrare in una casella occupata da una pedina della propria fazione.
- Non si può attraversare né occupare un lago, né saltare altre pedine.
- **Triboli** e **Aquila** non si muovono mai.

### 8. Combattimento

Si attacca spostando una propria pedina mobile su una casella occupata da una pedina avversaria. Un attacco non è mai obbligatorio.

Quando avviene uno scontro, **entrambe le pedine coinvolte vengono rivelate** e restano scoperte per tutta la partita. L'esito è il seguente:

| Situazione | Esito |
|---|---|
| Grado dell'attaccante **maggiore** | La pedina difendente è eliminata; l'attaccante occupa la sua casella. |
| Grado dell'attaccante **minore** | L'attaccante è eliminato; il difensore resta dov'è. |
| Gradi **uguali** | Entrambe le pedine sono eliminate. |
| Lo **Speculator (1)** attacca il **Legato (10)** | Il Legato è eliminato; lo Speculator occupa la sua casella. |
| Qualunque pedina attacca i **Triboli**, tranne il Geniere | L'attaccante è eliminato; i Triboli restano, ora scoperti. |
| Il **Geniere (3)** attacca i **Triboli** | I Triboli sono rimossi; il Geniere occupa la loro casella. |
| Qualunque pedina attacca l'**Aquila** | L'Aquila è catturata: **vittoria immediata**. |

Puntualizzazioni:

- Lo Speculator vince contro il Legato **solo se attacca per primo**. Se è il Legato ad attaccare lo Speculator, vale la regola ordinaria e il Legato prevale.
- In tutti gli altri scontri lo Speculator ha il grado più basso (1): perde sia quando attacca una pedina mobile diversa dal Legato, sia quando viene attaccato. Ciascuna legione ne ha uno solo, quindi non esistono scontri alla pari tra Speculator.
- Un attacco contro i Triboli con una pedina diversa dal Geniere è sempre una perdita, qualunque sia il suo grado: anche il Legato (10) viene eliminato.
- Il Geniere è l'unica pedina in grado di rimuovere i Triboli senza perdere. Tuttavia, se attacca una pedina ordinaria di grado superiore al suo, perde come qualsiasi altra.

### 9. Informazione nascosta e inganno

Il cuore del gioco è la gestione dell'informazione.

- Si conosce con certezza un grado avversario solo dopo che la pedina ha preso parte a uno scontro.
- Tutto il resto si deduce: una pedina che non si è mai mossa potrebbe essere un Tribolo o l'Aquila; una pedina che ha percorso più caselle in una mossa è per forza un Legionario (2); una pedina che si avvicina con decisione a una pedina nota potrebbe essere di grado superiore, oppure un bluff.
- Una pedina rivelata non può più bluffare: conviene usare i gradi alti per eliminare i gradi bassi noti, e tenere nascosti i gradi alti il più a lungo possibile.
- Contare le pedine rivelate e perse da ciascuna parte permette di sapere quali gradi sono ancora in campo.

### 10. Fine della partita

La partita termina **non appena un'Aquila viene catturata**: vince chi l'ha catturata. Quando l'Aquila di un giocatore è stata eliminata, la partita è conclusa e nessuna ulteriore mossa è possibile.

### 11. Regole non previste

Per esattezza, questa versione **non** implementa:

- la sconfitta per mancanza di mosse legali: se all'IA non resta alcuna mossa, il turno passa semplicemente al giocatore;
- restrizioni sulla ripetizione delle mosse (nessuna regola sulle caselle avanti e indietro);
- la patta o il pareggio.

### 12. Consigli per cominciare

- Proteggi l'Aquila: i Triboli attorno ad essa la rendono più difficile da raggiungere, ma una concentrazione evidente di Triboli rivela dove si trova.
- Conserva i Geniere per i momenti in cui un Tribolo è davvero sospetto: l'IA, a livello difficile, deduce molto dalle pedine che restano ferme.
- Usa i Legionari come esploratori per scoprire i gradi nemici; ricorda però che una mossa a lunga distanza ne tradisce l'identità.
- Tieni lo Speculator vicino al Legato nemico solo se ne hai individuato la posizione; altrimenti è la pedina più vulnerabile in campo.

---

## Strategia di gioco

Questa sezione adatta a *De Bello Civili* i principi esposti da Fred B. Campbell Jr. in *The Strategy of Stratego: Deployment, Maneuver, and Siege*. L'analisi originale individua tre aspetti decisivi: schieramento, manovra e assedio. I principi sono applicabili anche a questo gioco, ma vanno interpretati alla luce delle sue unità e delle sue regole specifiche.

### 1. Schieramento: organizzare tre fronti

I due laghi dividono il campo in tre settori: **fronte sinistro**, **fronte centrale** e **fronte destro**. La disposizione iniziale dovrebbe tener conto di questa separazione: finché non si apre un passaggio nella propria linea avanzata, trasferire forze da un settore all'altro è lento e difficile.

- **Distribuisci le forze su tutti e tre i fronti.** Evita di concentrare quasi tutte le unità forti su un solo lato: un attacco avversario sull'altro fronte potrebbe trovare una difesa incapace di reagire.
- **Mantieni una composizione equilibrata in ciascun settore.** Ogni fronte dovrebbe disporre di unità in grado di sostenere uno scontro, di unità meno preziose da impiegare nelle esplorazioni e di almeno qualche possibilità di contrastare le unità specializzate avversarie.
- **Colloca il Legato e il Tribuno laticlavio in posizione centrale.** Sono le unità di grado più alto: dal settore centrale possono essere trasferite più facilmente verso il fronte che ne ha bisogno, una volta aperta la linea di manovra.
- **Non rendere prevedibile la posizione delle unità immobili.** Una concentrazione di Triboli può suggerire all'avversario la posizione dell'Aquila. La protezione deve essere efficace, ma non necessariamente simmetrica o immediatamente riconoscibile.

La disposizione a colonne non è uno schema rigido: è un criterio per evitare che un fronte rimanga privo di risorse prima che la manovra trasversale sia possibile.

### 2. La linea di manovra: aprire il campo

Il principio operativo più importante dell'articolo originale è la *maneuver line*, la linea di manovra. In questa versione corrisponde alla **fila della propria zona di schieramento immediatamente adiacente ai laghi**: la quarta fila contando dal bordo più vicino al giocatore.

All'inizio questa fila è occupata dalle proprie pedine. Finché resta bloccata, i tre settori sono sostanzialmente isolati. La priorità iniziale consiste quindi nel liberarla:

1. Sposta in avanti le pedine che occupano la fila, creando spazi liberi.
2. Fai avanzare le unità delle tre colonne senza impegnare subito tutte le forze in combattimenti rischiosi.
3. Quando si aprono varchi, sposta lateralmente le pedine retrostanti e redistribuiscile nei settori che ne hanno bisogno.
4. Una volta liberata la fila, usala per trasferire rinforzi da un fronte all'altro.

**Finché la linea di manovra non è aperta, privilegia una condotta prudente.** Un attacco prematuro può impegnare le unità migliori in un settore dal quale non riusciranno a raggiungere in tempo un altro fronte. Dopo aver aperto la linea, invece, puoi reagire più rapidamente alle minacce e concentrare le forze dove la difesa avversaria è più debole.

### 3. La fortezza: difendere l'Aquila

I Triboli svolgono la funzione delle bombe di *Stratego*: sono immobili e distruggono qualsiasi unità che li attacchi, tranne il Geniere. L'Aquila dovrebbe quindi essere collocata nella fila più arretrata, protetta da una cintura di Triboli.

- **Usa una parte dei Triboli come barriera immediata.** Tre Triboli possono formare il nucleo della difesa attorno all'Aquila.
- **Non lasciare gli altri Triboli inutilizzati o collocarli tutti in modo da indicare chiaramente la fortezza.** Posizioni secondarie possono proteggere gli accessi e rendere meno sicura l'identificazione dell'obiettivo.
- **Difendi i Triboli dai Genieri.** Il Geniere è l'unica unità che può rimuoverli senza essere eliminata. Le unità di grado superiore al Geniere possono quindi essere impiegate come guardia o riserva per intercettare gli incursori.
- **Non affidare la difesa a una sola pedina.** Se i Genieri avversari riescono a eliminare i Triboli senza essere fermati, la posizione dell'Aquila diventa progressivamente più vulnerabile.

La fortezza non deve necessariamente essere nascosta: deve essere difficile da espugnare. Una difesa efficace costringe l'avversario a impiegare i Genieri e a proteggerli, esponendo così altre unità e rivelando informazioni.

### 4. L'assedio: proteggere i Genieri e scegliere il momento

La conquista dell'Aquila avversaria richiede di individuare e rimuovere i Triboli che la proteggono. Il Geniere è quindi una risorsa essenziale: perderlo senza aver aperto un varco può rendere molto più difficile l'assalto finale.

- **Non mandare mai un Geniere da solo verso una posizione sospetta.** Accompagnalo con un'unità capace di affrontare le pedine che potrebbero difendere i Triboli.
- **Non sacrificare i Genieri per attacchi esplorativi poco informativi.** Prima di impegnarli, cerca di capire quali settori sono difesi e quali unità avversarie sono già state rivelate.
- **Avanza per obiettivi successivi.** Prima individua un possibile accesso alla fortezza, poi rimuovi i Triboli che lo bloccano e infine proteggi il passaggio verso l'Aquila.
- **Tieni conto delle unità rimaste.** Quando la partita si avvicina alla fase finale, il conteggio delle pedine rivelate e catturate permette di restringere le possibilità: sapere quanti Genieri, Triboli e unità di alto grado sono ancora in gioco cambia le decisioni possibili.

L'assedio è spesso una fase avanzata della partita, quando sono state eliminate molte pedine e il campo è più aperto. Conservare i Genieri fino a quel momento può fare la differenza tra un attacco ancora possibile e una fortezza ormai imprendibile.

### 5. Impiego delle unità speciali

Le indicazioni dell'articolo su *Stratego* vanno adattate con particolare attenzione, perché le unità di *De Bello Civili* non hanno tutte le stesse funzioni.

- **Legionario (2): ricognizione e mobilità.** È l'unica unità che può percorrere più caselle in linea retta. Può sondare un corridoio, raggiungere rapidamente un settore e sfruttare le aperture nel campo avversario. Il movimento lungo, però, ne rivela immediatamente l'identità: dopo averlo usato, l'avversario sa che quella pedina è un Legionario.
- **Speculator (1): minaccia contro il Legato.** Non è uno scout a lunga distanza: si muove di una sola casella. Il suo valore consiste nella regola speciale che gli permette di eliminare il Legato se è lui ad attaccare per primo. Evita di esporlo senza aver individuato o almeno sospettato la posizione del Legato avversario.
- **Genieri (3): apertura della fortezza.** Sono indispensabili per rimuovere i Triboli. La loro perdita prematura riduce le possibilità di conquistare un'Aquila ben protetta.
- **Unità di grado elevato: riserva e deterrenza.** Legato, Tribuno laticlavio e ufficiali inferiori vanno impiegati per vincere gli scontri importanti, ma senza rivelarli inutilmente. Una volta identificati, non possono più sfruttare l'incertezza sul proprio grado.

### 6. Informazione, bluff e memoria

La forza di una pedina coperta non dipende soltanto dal suo grado, ma anche da ciò che l'avversario crede che quel grado possa essere.

- **Non rivelare gratuitamente le unità più forti.** Un'unità di alto grado ancora coperta può scoraggiare un attacco; una volta rivelata, l'avversario può pianificare come evitarla o neutralizzarla.
- **Usa le unità meno preziose per raccogliere informazioni**, ma valuta il costo di ogni scambio: un attacco perso può comunque essere utile se identifica una pedina decisiva.
- **Registra mentalmente le informazioni acquisite.** Le pedine rivelate, quelle eliminate e quelle che hanno effettuato movimenti incompatibili con Triboli e Aquila permettono di ricostruire progressivamente l'inventario avversario.
- **Interpreta i comportamenti senza considerarli prove.** Una pedina che arretra davanti a un ufficiale potrebbe essere più debole, ma potrebbe anche voler indurre a un inseguimento. Una pedina che resta ferma potrebbe essere un Tribolo o l'Aquila, ma potrebbe anche essere un'unità mobile mantenuta deliberatamente in posizione.

In *De Bello Civili* l'informazione è incompleta per entrambi i giocatori. La memoria delle rivelazioni e la capacità di distinguere i fatti dalle supposizioni sono quindi parte integrante della strategia.

---

## L'intelligenza artificiale

L'avversario usa una ricerca ad albero a profondità limitata su «mondi ipotetici»: a ogni mossa genera diverse assegnazioni plausibili dei gradi delle tue pedine coperte (compatibili con l'inventario delle pedine non ancora rivelate) e sceglie la mossa che rende meglio in media.

**Regola fondamentale: l'IA non legge mai il grado di una tua pedina coperta.** Le pedine coperte entrano nella ricerca prive di grado. Il grado viene ipotizzato soltanto da informazioni pubbliche:

- le pedine già rivelate in combattimento;
- le pedine che si sono mosse (non possono essere Triboli o Aquila);
- le pedine che hanno percorso più caselle in una mossa (sono Legionari);
- (livello difficile) le pedine che fuggono da pedine nostre già rivelate (probabilmente più deboli) o vi si affiancano senza attaccare (probabilmente non più deboli);
- (livello difficile) la posizione delle pedine mai mosse, per stimare dove possono trovarsi Aquila e Triboli.

| Livello | Previsione | Deduzione dal comportamento | Scelta della mossa |
|---|---|---|---|
| Facile | 1 mossa | nessuna | probabilistica tra le mosse migliori |
| Normale | 3 mosse | pedine mosse e Legionario | sempre la migliore |
| Difficile | 5 mosse | tutte le precedenti, più fuga/avvicinamento e posizione | sempre la migliore |

Il livello si può cambiare in qualsiasi momento dal selettore «Livello IA».

## Note tecniche

- Un solo file HTML con CSS e JavaScript incorporati; nessun *build step*.
- Le immagini delle pedine e la texture dell'acqua sono incorporate nel file come dati `data:`.
- Layout adattivo: su desktop la plancia occupa tutta l'altezza disponibile senza scorrimento della pagina; sotto i 900 px di larghezza si passa a un layout a colonna singola.
- Dati nel `localStorage`: `deBelloCivili.schieramento.v1` e `deBelloCivili.livello.v1`.

## Licenza

Questo programma è software libero: puoi ridistribuirlo e/o modificarlo secondo i termini della **GNU Affero General Public License** pubblicata dalla Free Software Foundation, nella versione 3 della licenza. Il programma è distribuito nella speranza che sia utile, ma **senza alcuna garanzia**, nemmeno implicita, di commerciabilità o idoneità a uno scopo particolare. La stessa licenza si applica a tutti i contenuti del file, comprese le immagini incorporate (pedine e texture dell'acqua). Il testo completo è nel file [`LICENSE`](LICENSE) e su <https://www.gnu.org/licenses/agpl-3.0.html>.

In particolare, chi modifica il programma e lo rende disponibile agli utenti tramite una rete (ad esempio pubblicandolo su un sito web) deve offrire a quegli utenti il codice sorgente corrispondente, come previsto dalla sezione 13 della AGPL.
