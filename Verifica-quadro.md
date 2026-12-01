# Modulo Verifica cortocircuito quadri elettrici IEC 61439

Cortocircuito dei quadri di bassa tensione secondo la **CEI EN IEC 61439-1**. Il modulo fa due cose:

- per i quadri messi nello schema, dice le **caratteristiche minime** che devono avere il generale e le sbarre, e controlla quelle scelte;
- per un quadro qualsiasi, verifica la tenuta con i **dati di targa** scritti a mano.

## Quadri dell'impianto: caratteristiche minime

Il quadro si aggiunge dallo [schema](Impianto) con **+ Aggiungi → Quadro elettrico**, in un punto di bassa tensione: quel punto è il suo arrivo. Nella finestra del quadro si indica che cosa contiene:

- **I<sub>nA</sub>**, la corrente nominale del quadro: serve a proporre l'interruttore generale;
- il **generale**: un interruttore o un fusibile, un sezionatore, oppure nessuno (arrivo direttamente sulle sbarre). Interruttore e fusibile si scelgono lì, dalla banca dati (serie, esecuzione, taglia); anche il **sezionatore** si sceglie allo stesso modo, tra i sezionatori ABB OT (manuali) e OTM (motorizzati) da 16 a 4000 A, a 3 e a 4 poli: corrente nominale, I<sub>cw</sub> con la sua durata e I<sub>cm</sub> prendono i valori di targa e restano modificabili (una modifica riporta la scelta su «dati scritti a mano», che resta sempre disponibile); **regolazioni e curve** apre la finestra del dispositivo. Il generale appartiene al quadro: nello schema è disegnato dentro il suo riquadro, lo segue quando il quadro si sposta e viene tolto con lui; compare anche tra gli interruttori o i fusibili dell'impianto, con le sue curve nel [Coordinamento](Coordinamento-protezioni);
- le **sbarre principali**;
- fino a tre **sbarre derivate**, ognuna dietro il suo interruttore o fusibile, oppure alimentata direttamente dalle sbarre principali.

Per le sbarre principali e per ogni gruppo di sbarre derivate si può scegliere un **ripartitore** dalla banca dati, con gli elenchi «Ripartitore», «Poli» e «Tipo»: 40 tipi a targa fissa, Teknomega (Ω BLOCK a morsettiera e compatti, ripartitori in kit PSP) e ABB (ripartitori modulari, Unifix H), da 40 a 630 A. La scelta compila I<sub>cw</sub>, la sua durata e I<sub>pk</sub> con i valori di targa; restano modificabili, e una modifica (anche il pulsante «adotta» della taglia proposta) riporta la scelta su «dati scritti a mano». Due regole sui dati del catalogo: dove non è indicata la durata, I<sub>cw</sub> vale per 1 s; dove il costruttore non dichiara il picco (ripartitori in kit), I<sub>pk</sub> = n·I<sub>cw</sub> con il fattore n della tabella 7, e la riga sotto gli elenchi lo dice. Alla prima scelta la taglia proposta è la più piccola che copre la corrente di riferimento: la corrente nominale del quadro per le sbarre principali, quella del dispositivo a monte per le derivate.

Nello stesso punto del quadro un interruttore o un fusibile può stare **prima del quadro** (per esempio la protezione della linea in arrivo) oppure dopo, come partenza. Prima: si aggiunge con un clic sul punto sopra il riquadro del quadro, oppure trascinandolo lì; protegge anche lui le sbarre, in serie con il generale. Dopo: si aggiunge dal punto dentro il riquadro, oppure trascinandolo sul quadro.

Nello schema il quadro è un riquadro con il suo nome e, dentro, com'è fatto: il generale (interruttore, fusibile o sezionatore), le sbarre principali e, affiancate, le sbarre derivate, ognuna sotto il suo dispositivo. Per le sbarre derivate: nella finestra del quadro si preme «+ sbarre derivate», si sceglie l'alimentazione (dietro il suo interruttore, dietro il suo fusibile, dalle principali) e, sotto, il dispositivo dalla banca dati, come per il generale. Anche questi dispositivi appartengono al quadro.

I campi «scelti» (I<sub>cw</sub>, t<sub>cw</sub>, I<sub>pk</sub>, I<sub>cm</sub>) si possono lasciare vuoti: il modulo mostra comunque i minimi.

| Parte | Minimo richiesto | Da dove viene |
|---|---|---|
| Interruttore o fusibile generale | Potere di interruzione ≥ I″<sub>k</sub> nel punto; corrente nominale ≥ I<sub>nA</sub> | Art. 9.3.2 |
| Sezionatore generale | I<sub>cw</sub> e potere di chiusura I<sub>cm</sub> sulle sollecitazioni che arrivano da monte; corrente nominale ≥ I<sub>nA</sub>; con un tipo della banca dati, tensione di impiego ≥ tensione del punto | Art. 8.5.3: non interrompe il guasto, lo protegge il dispositivo a monte |
| Sbarre principali | I<sub>pk</sub> ≥ picco lasciato passare; I<sub>cw</sub> sull'energia lasciata passare | Art. 8.6.1: contano i dispositivi sul lato alimentazione, cioè il generale e quelli a monte nello schema |
| Ripartitore scelto dalla banca dati | Tensione del tipo ≥ tensione del punto; corrente nominale ≥ I<sub>nA</sub> per le sbarre principali; per le sbarre derivate, corrente nominale ≥ quella del dispositivo a monte: il loro interruttore o fusibile, oppure il generale se partono direttamente dalle principali (senza generale, I<sub>nA</sub>) | Valori di targa del catalogo; il ripartitore deve portare la corrente del dispositivo che lo alimenta |
| Sbarre derivate dietro il loro dispositivo | Come sopra, con le sollecitazioni di quel dispositivo | Art. 8.6.1 |
| Sbarre derivate dalle principali, tratto fino a 3 m | Sollecitazioni del dispositivo di partenza più grande | Art. 8.6.4: vale solo se il tratto è posato secondo la tabella 4 |
| Sbarre derivate dalle principali | Le stesse delle sbarre principali | Art. 8.6.1 |

Quando nessun interruttore o fusibile dello schema protegge una parte (per esempio un quadro sul secondario con la sola protezione di media tensione), il minimo termico è I″<sub>k</sub> per il tempo di guasto **T<sub>k</sub> senza protezione**, scritto nel quadro (1 s se non si cambia), con la componente continua.

Accanto ai minimi il modulo propone:

- **gli interruttori della banca dati** (scatolati e aperti) che rispettano potere di interruzione e corrente nominale, dal più piccolo, fino a tre per costruttore: «usa» lo sceglie come generale del quadro;
- **la taglia normalizzata delle sbarre** subito sopra il minimo: la più piccola I<sub>cw</sub> per 1 s che copre anche il picco con n·I<sub>cw</sub> (tabella 7). «adotta» la scrive tra i valori scelti.

In fondo a ogni quadro c'è la **targa minima**: I<sub>cc</sub> con il generale indicato, se il generale è un dispositivo di protezione; altrimenti I<sub>cw</sub> per 1 s e I<sub>pk</sub>, oppure I<sub>cc</sub> con la protezione a monte. Sono segnalate le esenzioni dalla verifica di tenuta (art. 10.11.2).

Per ora il quadro sta nella catena dell'impianto: le partenze sono i dispositivi dello stesso punto e la linea che prosegue. Il foglio Excel del modulo non riporta ancora i minimi dei quadri; il PDF sì.

Il modulo mostra in alto i **valori iniziali** di ogni quadro (cortocircuito nel punto, picco presunto, picco sulle sbarre, tenuta termica richiesta) e sotto tutte le **verifiche** insieme. Quando sono scritti sia I<sub>cw</sub> sia I<sub>pk</sub> c'è anche la coerenza di targa, I<sub>pk</sub> ≥ n·I<sub>cw</sub>.

## Verifica con i dati di targa

Senza quadri nello schema il modulo mostra questa verifica. Con i quadri nello schema compare solo accendendo **verifica anche un quadro che non è nello schema**. I valori iniziali sono in alto (correnti presunte, cut-off, tempo di guasto), poi le tenute di targa, poi le verifiche; l'esenzione è una delle verifiche.

Con **Quadro derivato da** si sceglie da dove arrivano le correnti presunte: un interruttore o un fusibile dell'[Impianto](Impianto), un punto della sequenza, oppure a mano. Con un dispositivo, I″k, ip e Ith sono quelli della sua posizione e il cut-off è il picco che lascia passare. I campi lasciati vuoti seguono la scelta; un valore scritto a mano prevale. Le tenute di targa del quadro si inseriscono sempre a mano. Derivato da un **punto**, il quadro prende anche il picco condizionato dai dispositivi a monte di quel punto (vedi [Coordinamento](Coordinamento-protezioni)); con i trasformatori in parallelo basta scegliere il punto «Parallelo dei trasformatori».

## Le verifiche

| Verifica | Criterio |
|---|---|
| Picco (sforzo elettrodinamico) | i p ≤ I pk |
| Termica | I th ≤ I cw·√(t cw/T k) |
| Tenuta propria | I″k ≤ I cw |
| Tenuta condizionata con SCPD | I″k ≤ I cc |

La tenuta di breve durata si scala a durate diverse mantenendo costante l'energia: I = I cw·√(1/t), con I cw riferita a 1 s.

Il modulo controlla anche la **coerenza dei dati di targa**: I pk ≥ n·I cw, con n dalla Tabella 7.

## Quando la verifica non serve

Secondo §10.11.2 la verifica di tenuta al cortocircuito non è richiesta quando:

- la tenuta dichiarata del quadro (I cw oppure I cc) non supera **10 kA efficaci**; oppure
- a monte c'è un dispositivo limitatore (SCPD) la cui corrente di picco lasciata passare alla corrente presunta è **≤ 17 kA**.

Restano i casi particolari dei circuiti ausiliari e dei circuiti protetti da convertitori di frequenza previsti dalla norma. Il modulo segnala quando ricade in una di queste condizioni.

## Il fattore n

Dove non si conosce il rapporto R/X reale, il picco si ricava dal fattore n della prova: I pk = n·I, con n = 1,5 / 1,7 / 2,0 / 2,1 / 2,2 per cos φ = 0,7 / 0,5 / 0,3 / 0,25 / 0,2. Una tabella a scomparsa riporta i valori della norma.

Per le conversioni tra I cc, I cw, I pk e I²t fuori da questa verifica c'è il modulo [Relazioni rapide](Relazioni-rapide).

## Esportazioni

**↧ PDF** con i dati, l'esito di ogni verifica e la spiegazione dei criteri; **↧ Excel** con le formule.
