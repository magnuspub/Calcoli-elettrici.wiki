# Modulo Cortocircuito

I componenti della rete (sorgente, trasformatori, linee, motori) si descrivono nel modulo [Impianto](Impianto); qui restano il sistema, il fattore di tensione e i risultati.

Calcola le correnti di guasto secondo **IEC EN 60909-0** in ogni punto della catena di alimentazione, nelle condizioni massime e minime.

## Lo schema

Il modulo costruisce la rete come una catena:

```
rete a monte → [cavo dalla sorgente] → [linee a monte] → trasformatore/i → [cavi di ramo] → cavi/linee → [altri trasformatori in serie, ognuno con le sue linee] → punto di guasto
                                                                              ↑
                                                                   motori asincroni
```

Ogni parte si può escludere con l'interruttore «includi»: si calcola così anche una fornitura BT diretta (senza trasformatore), un impianto alimentato dai soli trasformatori (senza rete a monte) o un punto subito a valle delle sbarre.

## Sistema e fattore di tensione

| Campo | Che cos'è |
|---|---|
| Fattori di tensione c per livello | Tabellina con una riga per livello di tensione, dalla rete in giù: livello, U n, c max, c min. Valori della Tabella 1: fino a 1000 V 1,05 / 0,95 (tolleranza ±6 %) oppure 1,10 / 0,90 (±10 %) · oltre 1 kV 1,10 / 1,00. L'ultima riga è il livello a valle dell'ultimo trasformatore; nelle righe a monte un campo vuoto prende il valore di tabella, scritto in grigio |
| T k | Durata del guasto, usata per I th e per le verifiche termiche |
| Frequenza | 50 o 60 Hz |
| Picco in rete magliata | Metodo B o C per κ quando ci sono rami in parallelo |
| U n nel punto di guasto | Campo di forzatura; vuoto = automatica |

**Tensione nominale della rete.** Il calcolo usa la tensione nominale del sistema, non la tensione di targa del secondario (che serve per le impedenze). Con il trasformatore incluso il programma sceglie la tensione più usata vicina al secondario — 230, 400, 3000, 6000, 15 000 o 20 000 V — quando lo scostamento non supera il 6 %: una targa 20 000/410 V dà una rete a 400 V. Fuori da quella tolleranza, o con tensioni particolari (690 V), la tensione si impone nel campo apposito.

**Fattori di tensione per livello** (dalla 0.2.39). Nella IEC 60909-0 il fattore c appartiene alla tensione nominale del punto in cui si applica, e il programma lo usa in tre posti: nel punto di guasto, con il c del suo livello (sorgente equivalente c·U n/√3, art. 5.2.2); nell'impedenza della rete, con il c del livello della sorgente (art. 6.7); nella correzione K T, con il c max del livello collegato al lato bassa tensione di quel trasformatore (art. 6.3.3). I valori vengono dalla Tabella 1 e si possono cambiare livello per livello. La nota della tabella dice che c max·U n non dovrebbe superare la tensione massima U m delle apparecchiature: il programma non cambia i valori da solo (l'esempio della IEC TR 60909-4 usa 1,10 a 33 kV, dove si supera U m = 36 kV di poco), ma lo segnala sotto i campi con il valore che la rispetta, per esempio 1,098 a 132 kV. Oltre U m = 420 kV la norma non definisce i fattori.

**Picco in rete magliata.** Con più rami in parallelo di impedenze diverse il guasto è «alimentato da più parti» (IEC 60909-0:2026, 8.2) e vale il metodo scelto:

- **metodo B**: i p = 1,15·κ·√2·I″k, limitato a 1,8 (BT) e 2,0 (MT). Il fattore 1,15 si applica solo se almeno un ramo in parallelo ha R/X ≥ 0,3 (IEC 60909-0, 8.1.2 b);
- **metodo C**: frequenza equivalente 20 Hz, più aderente e in genere leggermente più alto.

Con rami in parallelo **uguali** (trasformatori identici con gli stessi cavi, entro l'1 per mille) il guasto resta «alimentato da una sola parte» (art. 8.1): dalla 0.2.48 il picco usa κ dalla formula con R/X nel punto, senza il fattore 1,15 e senza metodo, e un avviso lo dice. Fanno eccezione i punti dentro un ramo, per esempio i morsetti secondari di un trasformatore in parallelo: lì i due percorsi della corrente sono diversi e il metodo vale sempre.

**Corrente termica nei punti di ramo.** Nei punti di ramo dei trasformatori in parallelo (fine cavo del primario, morsetti secondari) I th usa il fattore m calcolato con il κ del punto stesso, dalla formula e senza 1,15 (art. 14). Fino alla 0.2.47 usava quello delle sbarre.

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

Un **cavo dalla sorgente** facoltativo rappresenta la linea tra il punto di consegna e l'impianto. Tra la sorgente e i trasformatori si possono mettere altre **linee a monte**, quante se ne vuole (dorsali di media tensione, tratti in entra-esci, linee aeree): ognuna ha il suo punto di guasto alla fine ed è riportata al punto di guasto come il cavo dalla sorgente.

## Trasformatore/i MT/BT

Uno o più trasformatori a due avvolgimenti, in parallelo tra loro e, dalla 0.2.38, **in serie uno dopo l'altro** (alta/media/bassa tensione, media/media, BT/BT): vedi [Impianto](Impianto#trasformatori-in-serie). Con i trasformatori in serie ogni punto è calcolato alla tensione nominale del suo livello: la rete e tutto ciò che sta a monte sono riportati al punto con i rapporti di targa dei trasformatori interposti; la correzione K_T di ogni trasformatore usa il c max del livello a valle; i fattori di tensione sono quelli del livello di ogni punto (vedi sotto). I motori contribuiscono da qualunque livello, attraverso gli elementi che li separano dal punto. Per ciascuno: potenza S rT, u kr, P cu, tensioni di targa, gruppo di collegamento, tipo (olio o secco), corrente a vuoto, fattore e costante di tempo dell'inserzione.

- Il **gruppo** (Dyn, Dd, Dzn, Yyn…) determina il comportamento nella sequenza zero, cioè il guasto fase-terra.
- La **correzione K T** della 60909-0 è attiva all'apertura, come la norma prescrive per le correnti massime; si può spegnere con il suo interruttore. Sulle minime non si applica.
- Ogni trasformatore può avere un **cavo del primario**, a monte, e un **cavo al secondario**, a valle. Con i cavi di ramo ogni ramo è «cavo a monte + trasformatore + cavo di ramo» e i rami convergono al punto di guasto: è la topologia a maglia dell'esempio F1 di IEC TR 60909-4.

## Cavi / linee

Uno o più tratti in serie dalla sorgente al punto di guasto. Per ogni tratto: nome, posizione, tipo di cavo (multipolare BT, unipolare BT, unipolare MT, linea aerea, personalizzato), materiale, sezione, lunghezza, numero di conduttori in parallelo, reattanza per metro, temperatura a fine guasto, sezione N/PE e rapporto X0/X.

- Il **tipo** precompila la reattanza tipica, modificabile: multipolare BT 0,08 · unipolare BT 0,10 · unipolare MT 0,12 · linea aerea 0,30 mΩ/m.
- Le correnti **massime** usano la resistenza a 20 °C, come prescrive la norma; le **minime** la resistenza alla temperatura a fine guasto θ e di ogni tratto (250 °C per EPR e XLPE, 160 °C per il PVC).
- **Neutro** e **PE** sono le sezioni dei due conduttori del tratto: il neutro serve al guasto fase-neutro, il PE al guasto fase-PE (a terra). Lasciati vuoti valgono le sezioni della CEI 64-8, scritte in grigio nel campo: **neutro** uguale alla fase fino a 16 mm² in rame e 25 mm² in alluminio, oltre la metà ma non meno di 16 o 25 mm² (524.2 e 524.3); **PE** dalla Tabella 54F (543.1.2): uguale alla fase fino a 16 mm², 16 mm² fino a 35, la metà oltre. La metà è portata alla sezione unificata più vicina. Scrivendo **0** il conduttore non c'è: neutro non distribuito, oppure PE non noto, e da quel tratto in giù il guasto corrispondente non è calcolato.
- **X0/X** è il rapporto tra reattanza omopolare e diretta: 4 per i cavi con il ritorno nel neutro o nel PE, da cambiare per le linee aeree o quando si conosce la Z0 del costruttore.

## Motori asincroni

Uno o più motori o gruppi di motori che alimentano il guasto: potenza, tensione, cos φ·η, rapporto di spunto I avv/I r, R/X, coppie polari e tempo minimo di apertura. Nella stessa scheda ci sono anche la **durata dell'avviamento t<sub>avv</sub>** e il **picco iniziale k<sub>p</sub>**, che non entrano nel cortocircuito ma disegnano la curva di avviamento del motore nel [Coordinamento](Coordinamento-protezioni).

Incidono soprattutto su **I″k** e **i p**; il contributo decade su **I b** (fattori μ e q) ed è nullo su **I k** a regime. Ogni motore ha la sua **Posizione**: il punto dell'impianto a cui è collegato (se non si sceglie, la fine dell'ultima linea). Negli altri punti il suo contributo arriva attraverso gli elementi che lo separano dal punto. Nello schema del PDF ogni motore è disegnato nel suo punto; nel foglio Excel, quando i motori non sono tutti alla fine dell'ultima linea, i loro contributi sono valori calcolati dal programma e non formule.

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
| I″k1, i p1 | Guasti monofase: fase-neutro e fase-PE (a terra), ognuno con il suo valore |
| I″k min, I″k2 min, I″k1 min | Correnti minime, con c min e cavi a fine guasto |

### Punti della catena

Una tabella riporta le correnti in **ogni punto** dello schema, non solo alla fine: punto di consegna, fine cavo dalla sorgente, fine di ogni linea a monte, fine cavo del primario e secondario del trasformatore, fine cavo al secondario BT e fine di ogni tratto di cavo. Per ogni punto: massime (I″k, i p, I th) e minime (I″k, I″k2, I″k1). È da qui che si prendono i valori per dimensionare un quadro di piano o una partenza.

### Guasti monofase: fase-neutro e fase-PE

Dalla 0.2.43 i guasti monofase sono due, ognuno con il suo conduttore di ritorno:

- **fase-neutro**, con il ritorno nel neutro: è la corrente di cortocircuito minima delle linee con il neutro (CEI 64-8, 533.3);
- **fase-PE** (a terra, sistemi TN), con il ritorno nel conduttore di protezione: serve per l'interruzione automatica dell'alimentazione e per la tenuta del PE.

Per tutti e due I″k1 = √3·c·U n/|2·Z̄1 + Z̄0|, calcolata nei punti in cui **tutti i cavi fino al centro stella hanno quel conduttore** (sezione scritta, oppure quella della norma con il campo vuoto). Dove un tratto ha la sezione 0 il programma dice quale tratto è, invece di dare un numero non attendibile. Ai morsetti del trasformatore e sulle sbarre senza cavo di ramo sono sempre calcolati. Nella tabella dei punti la colonna I″k1 min mostra un valore solo quando i due coincidono, altrimenti tutti e due (N e PE); nelle verifiche vale il più basso.

Un ramo il cui cavo non ha quel conduttore non entra nella sequenza zero; se nessun ramo ce l'ha, a valle quel guasto non è calcolato.

**Fornitura trifase in bassa tensione** (senza trasformatore): nella scheda Sorgente compare la **corrente fase-neutro della rete** nel punto di consegna, con il suo R/X. La CEI 0-21 (5.1.3 e Tabella 4) indica per convenzione 6 kA con cos φ 0,7; scegliendo una connessione CEI 0-21 trifase i due campi si compilano da soli. Il guasto fase-neutro nei punti dell'impianto è l'anello della rete più, per ogni cavo, la fase e il neutro. Il guasto fase-PE non è calcolato: nel sistema TT si chiude attraverso il terreno. Con il campo vuoto resta tutto come prima.

Nei file salvati prima della 0.2.43 c'era un solo campo «N/PE»: all'apertura vale per il neutro e per il PE, e dove era vuoto diventa 0, così i risultati sono gli stessi.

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
