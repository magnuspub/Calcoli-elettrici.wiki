# Modulo Impianto

È il primo modulo della pagina: qui si descrive la porzione di impianto in esame. Tutti gli altri moduli leggono da qui.

## I componenti

I componenti sono collegati **in sequenza**, nell'ordine in cui la corrente li attraversa:

| Scheda | Che cosa si indica |
|---|---|
| **Sorgente di alimentazione** | Rete a monte (potenza o corrente di cortocircuito, tensione, R/X) e il suo cavo fino all'impianto. Con fornitura MT i dati della rete si importano dal report «Tarature Impianti» del distributore (PDF): tensione, I″k massima e I″k minima, la più bassa tra «trifase minima» e «convenzionale»; i valori già scritti sono sostituiti e il messaggio dice quali erano |
| **Trasformatori** | Uno o più trasformatori in parallelo, con il cavo dedicato a monte; dati di inserzione (k, τ) |
| **Linee e cavi** | I tratti in serie a valle: materiale, sezione, lunghezza, conduttori in parallelo, sezione N/PE |
| **Motori** | I motori asincroni alla fine della sequenza: contributo al cortocircuito e spunto |
| **Fusibili** | Elenco libero di fusibili: nome e posizione (tipo e taglia si scelgono nel Coordinamento) |
| **Interruttori BT** | Elenco libero di interruttori: nome e posizione (tipo e regolazioni si scelgono nel Coordinamento) |

## I punti della sequenza

Il programma individua i **punti** in cui si può calcolare il guasto: punto di consegna, fine del cavo dalla sorgente, primario e secondario del trasformatore, sbarre, fine di ogni tratto di cavo. Sono numerati P1, P2… e compaiono nei risultati del [cortocircuito](Cortocircuito).

## Fusibili e interruttori

Come le altre schede, anche Fusibili e Interruttori hanno la levetta **«includi»**: spenta, l'elenco resta scritto ma i dispositivi sono esclusi da tutti i calcoli (Coordinamento BT, Protezioni MT, scelta del quadro derivato).

Si aggiungono con **+ aggiungi** e si tolgono con la ✕ (fino a otto per tipo, da A a H). Ogni dispositivo ha:

- un nome facoltativo, che compare nelle legende;
- la **posizione nell'impianto**, cioè uno dei punti della sequenza;
- la **tensione di esercizio** e le **correnti di guasto** (I″k massima, ip, I″k minima).

Tensione e correnti, lasciate vuote, sono quelle del punto in cui il dispositivo è posizionato; un valore scritto a mano prevale.

Il **circuito** di un dispositivo è ciò che sta a valle della sua posizione: il cavo che parte da lì, i motori, il trasformatore se il dispositivo è ai suoi capi. Il cavo tra il secondario e le sbarre è affidato, per il cortocircuito, al dispositivo a monte del trasformatore. Le verifiche sono nel modulo [Coordinamento protezioni BT](Coordinamento-protezioni-BT).

## Le tensioni

La **tensione della sorgente prevale** su quella di targa del primario dei trasformatori. La tensione al secondario è quella della sorgente moltiplicata per il rapporto di targa, e vale per tutto ciò che sta a valle. Se sorgente e targa differiscono di oltre il 5 %, tra i risultati compare un avviso.

## Moduli che dipendono dalla fornitura

Con sorgente oltre 1000 V compaiono [Progettazione protezioni MT](Protezioni-MT) e [Verifica guasto a terra MT](Guasto-a-terra-MT); con fornitura in bassa tensione restano nascosti e la numerazione degli altri moduli scala.
