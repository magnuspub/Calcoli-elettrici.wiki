# Modulo Calcolo corrente di cortocircuito

I componenti della rete (sorgente, trasformatori, linee, motori) si descrivono nel modulo [Impianto](Impianto); qui restano il sistema, il fattore di tensione e i risultati.

Calcola le correnti di guasto secondo **IEC EN 60909-0** in ogni punto della catena di alimentazione, nelle condizioni massime e minime.

## Lo schema

Il modulo costruisce la rete come una catena:

```
rete a monte → [cavo dalla sorgente] → trasformatore/i → [cavi di ramo] → cavi/linee → punto di guasto
                                                                              ↑
                                                                   motori asincroni
```

Ogni parte si può escludere con l'interruttore «includi»: si calcola così anche una fornitura BT diretta (senza trasformatore), un impianto alimentato dai soli trasformatori (senza rete a monte) o un punto subito a valle delle sbarre.

## Sistema e fattore di tensione

| Campo | Che cos'è |
|---|---|
| c max, c min | Fattore di tensione della Tabella 1: BT 1,05 / 0,95 · MT 1,10 / 1,00 |
| T k | Durata del guasto, usata per I th e per le verifiche termiche |
| Frequenza | 50 o 60 Hz |
| Picco in rete magliata | Metodo B o C per κ quando ci sono rami in parallelo |
| U n nel punto di guasto | Campo di forzatura; vuoto = automatica |

**Tensione nominale della rete.** Il calcolo usa la tensione nominale del sistema, non la tensione di targa del secondario (che serve per le impedenze). Con il trasformatore incluso il programma sceglie la tensione più usata vicina al secondario — 230, 400, 3000, 6000, 15 000 o 20 000 V — quando lo scostamento non supera il 6 %: una targa 20 000/410 V dà una rete a 400 V. Fuori da quella tolleranza, o con tensioni particolari (690 V), la tensione si impone nel campo apposito.

**Picco in rete magliata.** Con più rami in parallelo:

- **metodo B**: i p = 1,15·κ·√2·I″k, limitato a 1,8 (BT) e 2,0 (MT). Il fattore 1,15 si applica solo se almeno un ramo in parallelo ha R/X ≥ 0,3 (IEC 60909-0, 8.1.2 b);
- **metodo C**: frequenza equivalente 20 Hz, più aderente e in genere leggermente più alto.

## Andamento della corrente di cortocircuito

Sotto la scheda del sistema c'è il diagramma dell'onda di cortocircuito nel punto scelto, sul modello della Figura 1 della IEC 60909-0, costruito con i risultati:

- la **corrente** i(t), somma della componente alternata e della componente continua;
- gli **inviluppi** superiore e inferiore;
- la **componente continua** i_DC, che parte da A = √2·I″k e si smorza;
- le quote **2√2·I″k**, **ip** e **A** a sinistra e **2√2·Ik** a destra;
- il **valore efficace della componente alternata**, da I″k a Ik, e la **corrente termica equivalente Ith** sulla durata Tk;
- sotto il grafico i valori: I″k, A, ip con il suo istante, κ, R/X, costante di tempo della componente continua, Ib, i_DC a t min, Ik, Ith, periodo;
- con i motori, l'istante **t min** in cui la componente alternata vale Ib.

Lontano dai generatori la componente alternata è costante; con i motori scende da I″k a Ik. Lo smorzamento della componente continua è scelto in modo che il primo picco sia la corrente di picco ip calcolata. È uno schema: nelle reti reali l'andamento può essere diverso. Passando con il puntatore si leggono tempo e corrente; con il doppio clic il grafico si apre in un'altra finestra.

## Sorgente — rete a monte

Si inserisce la potenza **S″kQ** o la corrente **I″kQ** di cortocircuito al punto di consegna, con la tensione nominale della rete e il rapporto R/X. Si possono indicare anche i valori **minimi**, per le correnti minime.

Per le forniture BT ci sono i valori convenzionali della **CEI 0-21**, selezionabili dall'elenco: monofase 6 kA (cos φ 0,7), trifase fino a 33 kW 10 kA (0,5), trifase oltre 33 kW 15 kA (0,3). Scegliendo la connessione monofase il calcolo passa al guasto fase-neutro.

Un **cavo dalla sorgente** facoltativo rappresenta la linea tra il punto di consegna e l'impianto.

## Trasformatore/i MT/BT

Uno o più trasformatori a due avvolgimenti, combinati in parallelo. Per ciascuno: potenza S rT, u kr, P cu, tensioni di targa, gruppo di collegamento, tipo (olio o secco), corrente a vuoto, fattore e costante di tempo dell'inserzione.

- Il **gruppo** (Dyn, Dd, Dzn, Yyn…) determina il comportamento nella sequenza zero, cioè il guasto fase-terra.
- La **correzione K T** della 60909-0 si attiva con un interruttore.
- Ogni trasformatore può avere un **cavo del primario**, a monte, e un **cavo al secondario**, a valle. Con i cavi di ramo ogni ramo è «cavo a monte + trasformatore + cavo di ramo» e i rami convergono al punto di guasto: è la topologia a maglia dell'esempio F1 di IEC TR 60909-4.

## Cavi / linee

Uno o più tratti in serie dalla sorgente al punto di guasto. Per ogni tratto: descrizione, tipo (multipolare BT, unipolare BT, unipolare MT, linea aerea, personalizzato), materiale, sezione, lunghezza, numero di conduttori in parallelo, reattanza per metro, temperatura a fine guasto, sezione N/PE e rapporto X0/X.

- Il **tipo** precompila la reattanza tipica, modificabile: multipolare BT 0,08 · unipolare BT 0,10 · unipolare MT 0,12 · linea aerea 0,30 mΩ/m.
- Le correnti **massime** usano la resistenza a 20 °C, come prescrive la norma; le **minime** la resistenza alla temperatura a fine guasto θ e di ogni tratto (250 °C per EPR e XLPE, 160 °C per il PVC).
- **N/PE** è la sezione del conduttore di ritorno del tratto: serve al solo guasto fase-terra.
- **X0/X** è il rapporto tra reattanza omopolare e diretta: 4 per i cavi con ritorno nel conduttore N/PE, da cambiare per le linee aeree o quando si conosce la Z0 del costruttore.

## Motori asincroni

Uno o più motori o gruppi di motori che alimentano il guasto: potenza, tensione, cos φ·η, rapporto di spunto I avv/I r, R/X, coppie polari e tempo minimo di apertura.

Incidono soprattutto su **I″k** e **i p**; il contributo decade su **I b** (fattori μ e q) ed è nullo su **I k** a regime. I motori si considerano collegati alla fine dell'ultima linea: nei punti più a monte il loro contributo arriva attraverso i cavi interposti.

## I risultati

Riquadri delle correnti nel punto di guasto:

| Grandezza | Significato |
|---|---|
| I″k | Corrente simmetrica iniziale |
| i p | Valore di picco |
| I b | Corrente di interruzione |
| I k | Corrente permanente |
| R/X e κ | Rapporto nel punto e fattore del picco |
| I th | Corrente termica equivalente per la durata T k |
| I″k2, i p2 | Guasto bifase |
| I″k1, i p1 | Guasto fase-terra |
| I″k min, I″k2 min, I″k1 min | Correnti minime, con c min e cavi a fine guasto |

### Punti della catena

Una tabella riporta le correnti in **ogni punto** dello schema, non solo alla fine: punto di consegna, fine cavo dalla sorgente, fine cavo del primario e secondario del trasformatore, fine cavo al secondario BT e fine di ogni tratto di cavo. Per ogni punto: massime (I″k, i p, I th) e minime (I″k, I″k2, I″k1). È da qui che si prendono i valori per dimensionare un quadro di piano o una partenza.

### Guasto fase-terra

I″k1 = √3·c·U n/|2·Z̄1 + Z̄0|, calcolata nei punti in cui **tutti i cavi fino al centro stella hanno la sezione N/PE** (ritorno nel conduttore, sistema TN). Dove manca, il programma dice quale tratto la manca invece di dare un numero non attendibile. Ai morsetti del trasformatore e sulle sbarre senza cavo di ramo è sempre calcolata.

Un ramo il cui cavo non ha la sezione N/PE non entra nella sequenza zero; se nessun ramo ce l'ha, a valle il guasto fase-terra non è calcolato.

Con i motori inclusi, nella corrente massima Z̄1 = Z̄2 = rete ∥ motori (IEC 60909-0, art. 13); nella sequenza zero i motori non entrano, perché il loro centro stella è isolato.

### Fornitura monofase

Con la connessione CEI 0-21 monofase il calcolo passa al guasto fase-neutro: I″k = c·U/Z̄ anello, con l'anello che comprende fase e neutro di pari sezione, senza √3. I risultati trifase sono sostituiti da quelli monofase.

### Corrente condizionata

La colonna **Ipk** è la corrente di picco condizionata (o limitata): il picco lasciato passare dai fusibili e dagli interruttori limitatori a monte del punto, scelti nel [Coordinamento](Coordinamento-protezioni). «—» se a monte non c'è un dispositivo, «non limitata» se c'è ma a quella corrente non limita. La I″k resta quella presunta. La colonna è anche nella tabella dei punti del PDF, con l'elenco dei dispositivi che limitano, e nel foglio Excel «Punti», dove è un valore calcolato dal programma e non una formula.

Nello **schema unifilare del PDF** fusibili e interruttori sono disegnati con il simbolo IEC nel tratto che parte dal loro punto, a distanze uguali dal nodo e dal simbolo del cavo: sopra la sigla (F o Q seguita dalla lettera), sotto il picco che lasciano passare.

### Rami in parallelo

Con più trasformatori in parallelo, in fondo alla tabella ci sono i punti di ogni ramo: **Fine cavo del primario Trasf.N**, **Secondario Trasf.N**, **Fine cavo al secondario Trasf.N**. Per ognuno la corrente nel punto di guasto e, sotto il nome, le due parti che la compongono: dal proprio trasformatore e dal parallelo (altri rami e motori). Il punto comune si chiama **Parallelo dei trasformatori**.

## Collegamento con gli altri moduli

I risultati di ogni punto alimentano gli altri moduli senza copie a mano: i fusibili e gli interruttori dell'[Impianto](Impianto) prendono tensione e correnti dal punto in cui sono posizionati, e la [verifica dei quadri](Verifica-quadro) dal dispositivo o dal punto da cui il quadro è derivato. In tutti i casi un valore scritto a mano prevale.

Dettaglio delle formule: [Formule e norme](Formule-e-norme).
