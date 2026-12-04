# Modulo Protezioni MT

Visibile solo con fornitura in media tensione (sorgente dell'[Impianto](Impianto) oltre 1000 V).

Curve di intervento dei relè di massima corrente sul lato media tensione, per la taratura e la verifica della selettività con il distributore.

Riferimenti: **CEI 0-16** e **IEC 60255-151**.

## Che cosa contiene

- Protezioni di **fase (50/51)** e di **terra (51N, 67N)**, con più protezioni in cascata per verificare la selettività tra loro.
- **Curve** a tempo indipendente (DT) e a tempo dipendente: IEC normalmente inversa, molto inversa, estremamente inversa, a tempo lungo e corto; ANSI; curve RI e RD; le tre curve IEEE del REF610.
- **Curva limite del distributore**, compresa la soglia I> a tempo dipendente quando richiesta.
- **Interruttori BT** riportati alla tensione MT, per la selettività tra protezione generale MT e interruttore generale BT.
- **Corrente di inserzione** complessiva dei trasformatori e **tenuta al cortocircuito** del trasformatore, da confrontare con le curve.

## Relè

In ogni protezione si sceglie il **relè**: Generico, ABB REF610, ABB REF615, Thytronic NA016. Scelto il relè, la scheda mostra **solo quello che quel relè ha**.

| | Generico | REF610 | REF615 | NA016 |
|---|---|---|---|---|
| I> | tutte le curve | indipendente, 4 IEC, RI, RD, 3 IEEE | tutte le curve della serie 615 | solo IEC A, B, C |
| I>> | tutte le curve | indipendente | indipendente, IEC A, B, C, ANSI estremamente e normalmente inversa | indipendente |
| I>>> | tutte le curve | indipendente | indipendente | indipendente |
| I0>, I0>> | tutte le curve | I0> come I>, I0>> indipendente | tutte le curve della serie 615 | indipendente |
| 67N | sì | no | sì | no |
| Fase direzionale (67) | sì | no | sì | no |
| Blocco di seconda armonica | sì | no | sì | no |
| Tempo minimo delle curve | regolabile | non c'è | regolabile (20 ms) | fisso 0,1 s |

- I campi di soglia, tempo e moltiplicatore prendono i **limiti di regolazione** del relè (per esempio REF610: I> 0,30…5,00 × In, 0,30…2,50 × In con curva dipendente; k 0,05…1; n 1…15). Un valore fuori campo resta com'è, il campo si colora e sotto le soglie compare l'elenco di quello che esce dalle possibilità del relè. «Generico» non ha limiti.
- Anche il **passo** segue il relè, nelle frecce dei campi e nelle maniglie dei grafici. NA016: 0,001 × In sotto 1 × In, 0,01 fino a 10, 0,1 oltre; tempi a 0,01 s fino a 10 s, 0,1 s fino a 100 s, 1 s oltre. REF615: 0,01 × In in fase, 0,005 × In a terra (0,01 oltre 5 × In), 10 ms sui tempi. Con le regolazioni in ampere il passo è riportato al primario del TA o del TO. Per il relè generico e per il REF610, il cui manuale non riporta il passo, restano i passi del programma. Un valore si può comunque scrivere a mano.
- **Cambiando relè a mano**, le soglie che il nuovo relè non ha vengono spente, le curve non previste passano alla prima curva del relè e la direzione viene tolta: la scheda dice che cosa è cambiato.
- **Aprendo un file** scritto prima, o con regolazioni che il relè non ha, niente viene toccato: la curva non prevista resta nell'elenco con la dicitura «non prevista dal relè», la soglia che il relè non ha resta visibile finché è attiva, e tutto è segnalato sotto le soglie.

**REF610.** Le curve sono quelle del manuale tecnico: quattro IEC, RI e RD con moltiplicatore k, tre IEEE con costanti proprie e moltiplicatore n da 1 a 15. Al tempo calcolato dalle curve dipendenti sono sommati **30 ms**, come indica il manuale (filtro, rilevamento e contatto di uscita). Le curve IEC restano costanti oltre 20 volte la soglia e la RD oltre 40; la misura arriva a 50 × In per la fase e a 20 × In per la terra. Non sono considerati il raddoppio automatico di I>> e I0>> all'inserzione e il blocco della I> dipendente da parte di I>> o I>>>. Le tarature si scrivono a mano: non c'è un'importazione da file.

**NA016.** Segue il manuale: I> solo a tempo dipendente con le curve IEC A, B, C (partenza a 1,1 volte la soglia, tempo minimo fisso 0,1 s, curva costante oltre 20 volte la soglia), le altre soglie a tempo indipendente. Con i TA tradizionali la misura arriva a **40 In**: con I> oltre 2 In la curva si ferma prima di 20 volte la soglia (a 16 volte con 2,5 In) e sopra 40 In il tempo non scende più. La versione con ingressi da LPCT, dove la misura arriva a 12,5 kA primari, non è considerata. La precisione sulle soglie è ±4 % della soglia **più ±1 % di In**: la seconda parte è la «quota fissa» delle tolleranze.

Come protezione generale, la precisione dei tempi del REF610 (±2 % o ±25 ms) supera il limite della CEI 0-16 (3 % ± 20 ms) sulle soglie rapide: la verifica della precisione lo segnala.

## Dati e tarature del distributore

- **Livello delle protezioni** (tra le opzioni dei trasformatori, compare con più trasformatori in serie): sceglie su quale livello di tensione lavora il modulo, cioè quello che alimenta i trasformatori indicati (per esempio «20 kV · primario di «T1» ∥ «T2»»); di solito è il livello a 15 o 20 kV, e senza una scelta è il primo alimentato in media tensione. Da quel livello vengono la tensione, le correnti di «copia dai risultati IEC 60909», i cavi del contributo capacitivo e i trasformatori considerati per inserzione e tenuta.
- **Tensione della rete MT**: lasciata vuota segue la sorgente dell'impianto (o il livello scelto, con i trasformatori in serie). Tutte le curve dei grafici (trasformatori, fusibili, interruttori) sono riportate a questa tensione.
- **Limiti delle soglie** di fase e di terra, **tarature 67N** richieste (U0 in volt primari, I0, settore, tempo) e **tempo di eliminazione del guasto a terra**.
- **Importazione del report «Tarature Impianti»** in PDF del distributore: compila questi dati leggendo solo i valori tecnici. La stessa importazione compila anche la sorgente nel modulo [Impianto](Impianto): tensione, I″k massima e minima.

## Direzionale di terra 67N

Un **diagramma vettoriale** mostra i settori di intervento: U0 in alto a 0°, angolo di ritardo di I0 crescente in senso orario, raggio in scala logaritmica. Le tarature richieste dal distributore sono tratteggiate, le soglie delle protezioni a tinta. Accanto, una **barra delle tensioni** riporta il consenso U0 in volt primari. Le verifiche confrontano ogni soglia con la taratura richiesta e controllano il guasto esterno (contributo capacitivo dell'utente a 270°) e quello interno.

## Che cosa si sovrappone

Il **cavo tra il secondario del trasformatore e le sbarre** è verificato con la protezione MT più rapida: I²·t al guasto sulle sbarre BT (massimo e minimo, riportati al primario), riportato al secondario e confrontato con K²S².

Con le levette si scelgono i trasformatori (inserzione e tenuta, sommate) e i fusibili e gli interruttori dell'impianto da riportare nei grafici.

## Regolazioni trascinabili sul grafico

Su ogni soglia attiva (fase, terra, 67N) ci sono due **maniglie**: ↔ per la corrente, ↕ per il tempo (o il moltiplicatore, per le curve a tempo inverso). Lo scatto è arrotondato a un passo: 5 A per la fase (1 A sotto 100 A), 0,5 A per la terra (0,1 A sotto 10 A), 0,05 × In e 0,01 × In se la soglia è in multipli, 10 ms per i tempi. Una soglia non scavalca quelle vicine e un tempo non esce dal campo in cui la soglia conta; soglia, tempo e moltiplicatore non escono nemmeno dal campo di regolazione del relè scelto. Se due maniglie si sovrappongono, la seconda si scosta e un filo la lega al suo punto. Al tocco serve una pressione prolungata.

Sui grafici si lavora anche con il mouse:

- **Zoom**: Ctrl + rotella ingrandisce attorno al cursore; un clic sulla scritta «zoom attivo» in alto a destra torna al campo intero. La rotella da sola scorre la pagina.
- **Finestra separata**: il doppio clic apre il grafico in un'altra finestra, da portare per esempio a tutto schermo su un secondo monitor. La copia segue la pagina e lì funzionano anche zoom e maniglie.
- **Annulla**: Ctrl+Z riporta indietro l'ultimo spostamento di una maniglia, se il cursore non è in un campo di testo.
- **Nascondere le maniglie**: Ctrl+clic sul grafico (⌘+clic sul Mac) nasconde le maniglie di quel grafico, per leggere meglio le curve; un altro Ctrl+clic le rimostra. In alto a destra resta la scritta «maniglie nascoste».

I grafici restano alla loro misura e centrati anche sugli schermi larghi. Maniglie e zoom ci sono solo a schermo: il PDF non cambia.

## Importazione delle tarature

La sezione **Importazione delle tarature dei relè**, dopo le correnti di riferimento, raccoglie le importazioni.

- **⭳ progetto PCM600 (REF615)** legge un progetto PCM600 esportato (file `.apcmp`) con uno o più relè ABB REF615 e ne mostra l'elenco: per ogni relè il gruppo di regolazione (proposto quello attivo nel progetto), il TA, le soglie attive e quanti valori sono di fabbrica. **Spuntando un relè** si aggiunge la protezione in fondo all'elenco delle protezioni, nell'ordine in cui si spuntano; togliendo la spunta la si toglie. Cambiando il gruppo, la protezione già mostrata si aggiorna. I nomi ripetuti sono numerati.
- **⭳ file del relè NA016** legge il file prodotto dal relè Thytronic NA016 e aggiunge una protezione con TA, TO, soglie e tempi; anche questa compare nell'elenco della sezione e si toglie con la spunta.

I file restano nel browser: non vengono inviati da nessuna parte e non si salvano con «Salva». Le protezioni importate invece si salvano come le altre; dopo «Apri», per sceglierne altre si ricarica il progetto. Il resoconto di ogni importazione è nella scheda della protezione.

PCM600 salva nel progetto solo i parametri cambiati rispetto ai valori di fabbrica. Quelli che mancano si prendono dal manuale tecnico della serie 615, e il resoconto li elenca come **valori di fabbrica**: per esempio TA e TO a 100 A, o una soglia attiva rimasta alla regolazione di fabbrica, che va controllata.

Corrispondenze usate:

| Programma | Funzione REF615 |
|---|---|
| I> | PHLPTOC o DPHLPDOC (la prima attiva) |
| I>> | PHHPTOC o DPHHPDOC |
| I>>> | PHIPTOC |
| I0>, I0>> | EFLPTOC, EFHPTOC e le DEFxPDEF impostate non direzionali, in ordine di soglia |
| 67N.S1, 67N.S2 | DEFLPDEF e DEFHPDEF direzionali: il settore più ampio va alla S1 (neutro compensato), il più stretto alla S2 |

Il resoconto segnala anche le funzioni presenti ma disattivate, le istanze in più non importate (il programma ha una soglia per tipo), le curve programmabili (importate a tempo indipendente) e l'opzione «Allow non-dir». Per la 67N la tensione U0 è convertita come «Voltage start value» × 100 V; il settore resta nella convenzione ABB (angolo caratteristico ± settore) e va riportato a mano in quella della CEI 0-16. Il tempo di apertura dell'interruttore non è nel progetto e resta quello inserito.

Altre regole dell'importazione:

- **67N senza consenso di tensione**: con «Enable voltage limit» disattivato la soglia di tensione non lavora; come U0 si importa la tensione minima di polarizzazione («Min operate voltage»), e il resoconto lo dice. La stessa tensione vale quando supera la soglia.
- **I0 calcolata**: una soglia di terra con «Io signal Sel» su «Calculated Io» è riferita al TA di fase; il programma la riporta al primario del TO, così la corrente primaria resta quella del relè.
- **67 all'indietro**: il settore usa gli angoli «reverse» del relè.
- **Tempo minimo delle curve**: se nel progetto è salvato il «Minimum operate time» di una soglia a tempo dipendente, diventa il tempo minimo della protezione.
- **Impostazioni non interpretate**: le altre regolazioni cambiate rispetto alla fabbrica nelle funzioni importate sono elencate con il loro nome IEC 61850, da controllare in PCM600.
- **Relè non della serie 615** e **blocchi di parametri non letti**: l'elenco e il resoconto li segnalano, perché i valori mancanti sono dati per valori di fabbrica della serie 615.

## Soglie di fase direzionali (67)

Per I>, I>> e I>>> si sceglie la **direzione**: non direzionale (50/51), in avanti verso la linea o all'indietro verso le sbarre, con **angolo caratteristico** e **settore** come nel relè. Nel grafico la soglia porta la sigla **67** con la freccia del verso, e la legenda riporta verso, angolo e settore. Nelle verifiche di selettività una nota ricorda che il margine vale solo per i guasti visti nel verso di intervento. Se la protezione è la generale compare un avviso: la CEI 0-16 chiede per la fase una 50/51 non direzionale. Con il relè NA016, che non ha soglie direzionali, la scelta non compare.

## Sotto-moduli

Alcune sezioni sono a scomparsa, per tenere la pagina leggibile; si aprono con un clic sul titolo:

- **Rete e limiti comunicati dal distributore** — i dati della lettera del distributore, con il pulsante dei valori minimi della CEI 0-16 sempre a vista;
- **Correnti di riferimento sul lato MT** — correnti nominali e di inserzione riportate in MT, con il tasto per copiarle;
- **Opzioni dei grafici e delle verifiche** — che cosa mostrare sul grafico, fasce di tolleranza, limiti.

## Verifiche

- Selettività tra le protezioni in cascata e con la curva limite del distributore, anche con le **fasce di tolleranza**.
- Nessun intervento all'inserzione dei trasformatori.
- Tenuta al cortocircuito del trasformatore entro la curva di protezione.
- Coordinamento con l'interruttore generale BT.

### Tolleranze secondo la CEI 0-16

Per la protezione generale le verifiche seguono la norma:

- **Limiti del distributore**: la conformità si giudica sulle tarature, che devono essere uguali o minori dei valori comunicati (CEI 0-16, C.3.2.5 e Allegato G). Il tempo comunicato è di estinzione: ritardo del relè più apertura dell'interruttore.
- **Precisione del relè**: gli errori inseriti nella scheda della protezione si confrontano con i limiti della norma per la protezione generale (C.2.4.1 e C.2.4.2): 5 % sulle soglie e 3 % ± 20 ms sui tempi, calcolati per ogni soglia a tempo indipendente al ritardo impostato; se il relè ha una quota fissa sulle soglie, anche il 5 % è controllato soglia per soglia, sommando le due parti. Se li superano, la verifica diventa «da verificare»: fa fede la dichiarazione di conformità del relè.
- **Errori del relè, del TA e del TO**: la sezione è chiusa e accanto al titolo ne riassume i valori; si apre con un clic. Le soglie spente stanno su una riga sola e la direzione (67) è accanto al suo nome; la descrizione del relè compare con **Descrizioni**.
- **Fascia di tolleranza delle soglie**: errore del relè in percentuale della soglia, più errore del TA (fase) o del TO (terra), più la **quota fissa** del relè in percentuale della corrente nominale. La quota fissa pesa sulle soglie basse: con 1 % di In una soglia a 0,5 In ha 2 % in più, una soglia di terra a 0,02 In ha 50 % in più. NA016: 1 % (dal manuale); gli altri relè: 0. Il campo si può modificare, per esempio secondo la dichiarazione di conformità del relè.
- **Caso peggiore**: con le fasce di tolleranza attive, la verifica dei limiti del distributore indica anche se il bordo più lento della fascia (soglia e tempo aumentati degli errori di relè e TA o TO) esce dal limite. La norma lo ammette, perché valuta le prove al netto delle tolleranze; il programma indica comunque le tarature che lo terrebbero dentro: soglia ≤ limite / (1 + errore) e ritardo ≤ (tempo di estinzione − apertura − quota fissa) / (1 + errore percentuale).

I TA di fase devono essere di classe 5P e lineari fino ad almeno 9 kA primari (C.2.1.1): il loro errore entra nella fascia, la loro idoneità si verifica a parte.

## Esportazioni

**↧ PDF** con le curve e l'esito delle verifiche; **↧ Excel** con i punti delle curve e le formule.
