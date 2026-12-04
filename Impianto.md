# Impianto: lo schema e le finestre

L'impianto in esame si descrive nello **schema** della barra a sinistra (una striscia in basso sugli schermi stretti). Tutti i moduli leggono da qui.

## Lo schema

Gli oggetti sono in **sequenza**, dalla sorgente in giù, nell'ordine in cui la corrente li attraversa. Ognuno ha il suo simbolo, il nome e i dati principali.

- **Un cavo va subito dopo l'oggetto o il punto su cui lo si mette** (con un clic sul punto, o trascinandolo): gli interruttori, i fusibili e i quadri dello stesso punto che nello schema vengono dopo passano alla fine del cavo. Per metterlo dopo un dispositivo si usa il punto che segue quel dispositivo; per farlo partire da un quadro, il punto dentro il riquadro o il quadro stesso. A monte dei trasformatori i cavi possono essere quanti si vuole: diventano **linee a monte**, alla tensione della rete.
- **+ Aggiungi** apre l'elenco degli oggetti: trasformatore, cavo o linea, interruttore, fusibile, motore, quadro elettrico (solo in bassa tensione: vedi [Verifica quadro](Verifica-quadro)). L'oggetto nuovo va in fondo allo schema e si apre la sua finestra. Quadro elettrico, gruppo elettrogeno e generatore sono già in elenco come voci «in arrivo».
- **Un clic su un oggetto** apre la sua finestra, a destra.
- Tra un oggetto e il successivo c'è il **punto di guasto** (P1, P2…) con la sua I″k massima: anche il punto di consegna, subito dopo la sorgente. Dopo un interruttore o un fusibile la corrente è la stessa del punto: accanto compare il **picco che il dispositivo lascia passare**.
- **Un clic su un punto** apre «Aggiungi nel punto…»: il cavo, l'interruttore, il fusibile o il motore scelto si aggancia lì. Un cavo aggiunto prima del trasformatore diventa una linea a monte, con il tipo adatto alla tensione della rete.
- Una riga con la tensione (per esempio «15 kV», «400 V») segna il **cambio di tensione**.
- Davanti al nome di un dispositivo c'è un pallino del **colore della sua curva**; a destra ✓ o ✗ secondo l'esito delle sue verifiche.
- Più **trasformatori in parallelo** sono disegnati affiancati tra due sbarre, ognuno con i suoi cavi e i suoi dispositivi. Oltre i quattro rami si scorrono con ‹ ›. In parallelo i trasformatori sono uguali; i cavi di ogni ramo possono essere diversi. Ogni oggetto di un ramo è anche un punto: un interruttore o un fusibile trascinato lì si collega a quel ramo.

Il punto a monte di un trasformatore e quello prima di un dispositivo coincidono con il punto che li precede: non hanno una voce in più.

## La finestra di un oggetto

Mostra solo i dati dell'oggetto scelto. In alto: il nome, le frecce **↑ ↓** per spostarlo di un posto, **tutta la scheda** per vedere anche gli altri oggetti dello stesso tipo e la levetta «includi», **chiudi** (anche con il tasto Esc). Nel riquadro di ogni oggetto la **✕** rossa in alto a destra lo toglie dall'impianto: è nello stesso posto per trasformatori, linee, motori, quadri, interruttori, fusibili e protezioni.

Per fusibili e interruttori, sotto i dati ci sono le curve tempo-corrente. Su uno schermo largo la finestra sta accanto al modulo aperto, così i dati si cambiano guardando grafici e risultati.

## Spostare gli oggetti

Gli oggetti con i puntini a sinistra si **trascinano** su un altro oggetto o su un punto dello schema: vanno subito dopo. In alternativa si usano le frecce della finestra. La sorgente resta in cima.

- **Interruttori, fusibili e motori** cambiano il punto a cui sono collegati.
- **Linee** cambiano ordine. Portate sopra il trasformatore diventano linee a monte; riportate sotto tornano linee a valle.
- **Trasformatore** (quando non è in parallelo con altri): spostarlo sotto una linea porta quella linea a monte; spostarlo sopra un cavo lo porta a valle; spostarlo oltre un altro trasformatore scambia l'ordine dei due nella serie.
- Dispositivi e motori restano attaccati all'oggetto che li precede, anche se i punti cambiano numero. Vale anche quando un cavo viene aggiunto, tolto o cambia Posizione.

A monte dei trasformatori **i cavi sono quanti si vuole** (dalla 0.2.37): oltre al cavo dalla sorgente e al cavo del primario, che restano i posti fissi di sempre, ogni cavo messo tra la sorgente e i trasformatori è una **linea a monte**, alla tensione della rete, in serie con le altre nell'ordine dello schema. Vale anche con più trasformatori in parallelo: le linee a monte sono comuni al gruppo, i cavi di ogni ramo si scelgono con il campo **Posizione**. Il cavo dalla sorgente resta tale finché è il primo e quello del primario finché è l'ultimo prima del trasformatore: spostati altrove diventano linee a monte, con gli stessi dati e lo stesso risultato. Una linea a monte conta solo se nel calcolo ci sono la sorgente e almeno un trasformatore: senza trasformatori vale come una linea qualsiasi (tutto è alla stessa tensione); con la sorgente esclusa non entra nel calcolo, e la sua riga lo dice. Un cavo che cambia posizione porta con sé tutti i suoi dati, nome e portata compresi. Se passa dalla bassa alla media tensione, o viceversa, il tipo si adegua (unipolare MT o BT) con la sua reattanza.

### Trasformatori in serie

Dalla 0.2.38 i trasformatori possono stare **in serie a qualunque livello**: alta/media/bassa tensione, media/media, fino a un trasformatore BT/BT, in qualunque combinazione. Due trasformatori sono **in parallelo** quando lavorano insieme tra le stesse sbarre, **in serie** quando uno alimenta l'altro; il parallelo è ammesso in ogni punto della serie.

- **Per mettere un trasformatore in serie**: un clic su un punto dello schema → «Aggiungi nel punto» → Trasformatore. Va in quel punto, alimentato da ciò che lo precede; il primario prende la tensione del livello in cui si trova e il secondario un valore usuale, da correggere se serve.
- **+ Aggiungi → Trasformatore**, dal pulsante in alto, lo mette invece in parallelo al primo trasformatore, come sempre.
- Il campo **Collegamento** nella finestra del trasformatore compare quando i trasformatori sono almeno due e dice com'è collegato: «in parallelo con «T2»», oppure «in serie tra «AT/MT» e «Isolamento»», «in serie a valle di «MT/BT»». Scegliendo un'altra voce il trasformatore si sposta: in parallelo con altri, oppure in serie a valle dell'ultimo. I suoi cavi lo seguono.
- **Le linee stanno a ogni livello**: a monte di tutto, dopo ogni trasformatore della serie, a valle di tutto. Il campo Posizione di una linea offre «Linea a monte», «Linea dopo «nome del trasformatore»» e «Linea a valle»; nello schema basta trascinarla o aggiungerla sul punto.
- Lo schema mostra la tensione di ogni livello; ogni punto ha la sua tensione nominale e i suoi fattori di tensione.
- Dispositivi e motori si collegano a qualunque punto, anche sui livelli intermedi.

Con i trasformatori in serie i fogli Excel del cortocircuito riportano i valori calcolati, senza le formule, e lo schema del PDF disegna ogni parallelo con un solo simbolo.

## Gli oggetti

| Oggetto | Che cosa si indica |
|---|---|
| **Sorgente** | Rete a monte: corrente o potenza di cortocircuito, tensione, R/X. Con fornitura MT i dati della rete si importano dal report «Tarature Impianti» del distributore (PDF): tensione, I″k massima e I″k minima, la più bassa tra «trifase minima» e «convenzionale»; i valori già scritti sono sostituiti e il messaggio dice quali erano |
| **Trasformatore** | Potenza, tensione di cortocircuito, perdite, tensioni, gruppo, isolamento; dati di inserzione; **Collegamento** (in parallelo con altri o in serie) |
| **Cavo o linea** | Tutti i cavi stanno in «Linee e cavi», ognuno con la sua **Posizione**: lato rete, linea a monte dei trasformatori (quante se ne vuole), primario o secondario di un trasformatore, linea dopo un trasformatore (tra due trasformatori in serie), linea a valle. **Ogni cavo ha gli stessi dati**: nome, tipo, materiale, sezione, lunghezza, cavi in parallelo, reattanza, temperatura a fine guasto e **Portata e caduta di tensione** (corrente d'impiego, posa, temperatura, raggruppamento, ΔU ammessa): vedi [Coordinamento](Coordinamento-protezioni#linea-protetta-portata-caduta-di-tensione-e-sezione-consigliata). Neutro, PE e X0/X compaiono a valle del trasformatore (o dalla sorgente, con la fornitura in bassa tensione), dove si calcolano i guasti monofase; il guasto fase-terra. Il **Tipo di cavo** propone la reattanza e decide le pose offerte |
| **Interruttore** | Nome, posizione, serie, taglia e regolazioni |
| **Fusibile** | Nome, posizione, famiglia e taglia |
| **Motore** | Motore asincrono: contributo al cortocircuito e spunto |

## Un cavo nuovo

Dalla finestra della sorgente e da quella di un trasformatore i pulsanti **+ cavo dalla sorgente**, **+ cavo del primario** e **+ cavo al secondario** aggiungono il cavo e aprono la sua finestra. Lo stesso fa un clic su un punto dello schema.

Il programma propone:

- il **tipo secondo la tensione** della posizione: unipolare MT oltre 1000 V, unipolare BT fino a 1000 V;
- **ΔU massima 1 %**;
- posa **in tubo o canale in aria o su parete**;
- **temperatura massima di lavoro 55 °C**.

Sono valori di partenza, tutti modificabili. Le linee dei file salvati con le versioni precedenti restano com'erano.

## I punti della sequenza

Il programma individua i **punti** in cui calcola il guasto: punto di consegna, fine cavo dalla sorgente, fine di ogni linea a monte, fine cavo del primario, secondario del trasformatore, fine cavo al secondario, fine di ogni linea. Sono numerati P1, P2… e compaiono nei risultati del [cortocircuito](Cortocircuito).

## Fusibili e interruttori

Si aggiungono con **+ Aggiungi** e si tolgono con la ✕ della finestra (fino a otto per tipo, da A a H). Ogni dispositivo ha:

- un nome facoltativo, che compare nelle legende;
- la **posizione nell'impianto**, cioè uno dei punti della sequenza;
- la **tensione di esercizio** e le **correnti di guasto** (I″k massima, ip, I″k minima).

Tensione e correnti, lasciate vuote, sono quelle del punto in cui il dispositivo è posizionato; un valore scritto a mano prevale.

Il **circuito** di un dispositivo è ciò che sta a valle della sua posizione: il cavo che parte da lì, i motori, il trasformatore se il dispositivo è ai suoi capi. Il cavo tra il secondario e le sbarre è affidato, per il cortocircuito, al dispositivo a monte del trasformatore. Le verifiche sono nel modulo [Coordinamento](Coordinamento-protezioni).

## La levetta «includi»

Ogni tipo di oggetto ha la levetta **«includi»**, che si vede con «tutta la scheda»: spenta, gli oggetti restano scritti ma non contano nel calcolo e non compaiono nello schema. Si riattivano dalla stessa levetta oppure con **+ Aggiungi**. Vale anche per la sorgente: quando è esclusa, in «+ Aggiungi» compare la voce **Sorgente**, che la rimette nello schema con i dati di prima.

## Le tensioni

La **tensione della sorgente prevale** su quella di targa del primario dei trasformatori. La tensione al secondario è quella della sorgente moltiplicata per il rapporto di targa, e vale per tutto ciò che sta a valle. Se sorgente e targa differiscono di oltre il 5 %, tra i risultati compare un avviso.

## Schede che dipendono dalla fornitura

Con sorgente oltre 1000 V compaiono le schede [Protezioni MT](Protezioni-MT) e [Guasto a terra MT](Guasto-a-terra-MT); con fornitura in bassa tensione restano nascoste.

## Tutti i moduli

La scheda **Tutti i moduli**, a destra, mostra la pagina lunga con i moduli in fila. Lì il primo modulo è «Impianto», con le schede Sorgente, Trasformatori, Linee e cavi, Fusibili, Interruttori BT e Motori per intero: sono gli stessi dati dello schema.
