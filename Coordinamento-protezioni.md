# Modulo Coordinamento protezioni

Mette sugli stessi grafici i fusibili e gli interruttori scelti nel modulo [Impianto](Impianto) e ne fa le verifiche. Sostituisce i due moduli «Curve dei fusibili» e «Curve degli interruttori» delle versioni fino alla 0.1.x.

Riferimenti: **IEC 60269** e **IEC 60282-1** (fusibili), **IEC 60947-2** e **EN 60898** (interruttori), **IEC 60364-4-41** e **4-43** (interruzione automatica e protezione dei cavi).

## I cataloghi

- **Fusibili BT**: cilindrici serie C, serie D e D0, a coltello NH, nelle curve gG, aM, gTr, aR, gR. **Fusibili MT**: Italweber serie FMT, back-up, da 7,2 a 36 kV.
- **Interruttori BT**: modulari, scatolati e aperti di catalogo, con sganciatori termomagnetici ed elettronici (banda LSI calcolata dalle regolazioni).

Gli elenchi si aggiornano con [Gestione curve](Gestione-curve-e-banca-dati).

## I grafici

Tre grafici, con tutti i dispositivi insieme:

- **tempo-corrente**, con le bande degli interruttori e le curve dei fusibili;
- **limitazione**, cioè il picco lasciato passare;
- **energia specifica passante I²t**.

Tutto è riportato alla **stessa tensione**, quella del primo interruttore (o del primo fusibile, se non ci sono interruttori): un fusibile MT sul punto di consegna compare con le correnti riportate alla bassa tensione. Due levette accendono o spengono le due famiglie. Il doppio clic apre un grafico in una finestra a parte.

## Le verifiche, per ogni dispositivo

- **Potere di interruzione** rispetto alla I″k della sua posizione.
- **Tempo di intervento** alla corrente massima e alla minima, e confronto con il tempo massimo di interruzione.
- **Picco lasciato passare** e soglia dei 17 kA dell'esenzione IEC 61439.
- **Sezione minima protetta**: √(I²t)/K (CEI 64-8, 434.3.2) sull'energia più alta per tutte le correnti tra il guasto minimo e il massimo del punto, con il K del cavo a valle (materiale e isolante della sua riga); senza un cavo a valle è data per il rame in PVC e in EPR/XLPE. Dove la linea ha la sua verifica, per il sovraccarico la nota rimanda a «Linea protetta». La formula vale per interruzioni entro 5 s: le correnti a cui il dispositivo interviene più tardi sono un sovraccarico e restano fuori, con una nota. È la sola verifica al cortocircuito: per il sovraccarico la portata del cavo I<sub>z</sub> deve essere almeno la corrente nominale o regolata del dispositivo, ed è di solito questa a decidere la sezione.
- **Cavo protetto**: K²S² ≥ I²t. Il cavo è il tratto che parte dalla posizione del dispositivo; K viene da materiale e isolante (115 Cu/PVC, 143 Cu/EPR-XLPE, 76 Al/PVC, 94 Al/EPR-XLPE).
- **Cavo al secondario del trasformatore** (tra il secondario e le sbarre), per i dispositivi a monte del trasformatore: guasto sulle sbarre trifase massimo e minimo e il guasto monofase minimo, il più basso tra fase-neutro e fase-PE (con Yyn e Dzn anche bifase minimo); corrente riportata al primario per leggere il tempo sulla curva, energia riportata al secondario (× rapporto al quadrato) e confrontata con K²S². Se il dispositivo non interviene, il cavo è segnalato come non protetto.
- **Avviamento dei motori**: il dispositivo non deve intervenire durante lo spunto, riportato alla sua tensione. Anche il **picco iniziale** (k<sub>p</sub> volte lo spunto per i primi 20 ms) deve restare sotto la soglia magnetica o istantanea minima, e il dispositivo non deve intervenire entro 20 ms.
- **Inserzione dei trasformatori**, per i dispositivi ai loro capi: margine rispetto all'inviluppo totale dei trasformatori accesi, I(t) = Σ k·In/√2·e^(−t/τ), come in Protezioni MT.
- **Protezione del trasformatore** da parte dell'interruttore: sovraccarico e tenuta termica per 2 s.

## Linea protetta: portata, caduta di tensione e sezione consigliata

I dati si scrivono nella finestra del cavo, che si apre dallo [schema dell'impianto](Impianto): **ogni cavo**, qualunque sia la sua posizione, ha la sezione **Portata e caduta di tensione**. Nella finestra del singolo cavo è già aperta; nella scheda intera si apre con un clic, e resta aperta quando c'è la corrente d'impiego.

Le verifiche di protezione valgono per ogni cavo di bassa tensione: le linee a valle, il cavo al secondario di un trasformatore, il cavo dalla sorgente in una fornitura BT. Per i cavi oltre 1000 V si calcolano la portata, con le tabelle della CEI-UNEL 35027, e la caduta di tensione; le condizioni di sovraccarico della CEI 64-8 non si applicano. La caduta totale somma quella dei cavi a monte alla stessa tensione. Sezione, numero di cavi in parallelo, materiale, isolante, lunghezza e reattanza sono quelli della riga. Nell'estensione:

- **I<sub>b</sub>**, corrente d'impiego, e **cos φ**;
- **conduttori caricati**: 3 in trifase, 2 in monofase;
- **ΔU massima**, da 0,5 a 4 %: 1 % per un cavo nuovo;
- **posa**: le pose della CEI-UNEL 35024/1 (in aria) e della CEI-UNEL 35026 (interrati). Unipolare o multipolare si sceglie una volta sola, nel **Tipo** della riga: con «Unipolare BT» sono proposte le nove pose dei cavi unipolari, con «Multipolare BT» le cinque del cavo multipolare, con «Personalizzato» tutte. Cambiando Tipo la posa passa a quella equivalente (tubo con tubo, aria libera con aria libera, interrato con interrato); lo stesso succede aprendo un file in cui Tipo e posa non concordano. Per i cavi di media tensione le pose sono quelle della CEI-UNEL 35027 (vedi «Cavi di media tensione»);
- **temperatura ambiente**: dell'aria (riferimento 30 °C) o del terreno (20 °C);
- **circuiti vicini** e tipo di **raggruppamento** (tabella 4 della 35024/1); per gli interrati distanza tra i circuiti, profondità, resistività termica del terreno e posa direttamente interrata (× 1,15, indicativo);
- un **fattore aggiuntivo**, per esempio per più passerelle sovrapposte (tabelle 5 e 6);
- **I<sub>0</sub> a mano**: la portata del costruttore, per i cavi e le sezioni che le tabelle non danno;
- **θ max di lavoro**: la temperatura che il conduttore non deve superare in servizio. Vuoto: quella dell'isolante (90 °C EPR/XLPE, 70 °C PVC).

Sotto i campi la riga mostra subito la portata I<sub>z</sub> con i fattori usati, la caduta di tensione del tratto e totale, e il dispositivo che protegge la linea con la sezione consigliata. Il dispositivo è il fusibile o l'interruttore posizionato all'inizio della linea; le sue verifiche sono nell'elenco del Coordinamento:

| Verifica | Condizione |
|---|---|
| Portata | I<sub>b</sub> ≤ I<sub>n</sub> ≤ I<sub>z</sub>, con I<sub>z</sub> = I<sub>0</sub> · k1 · k2 (· k3 · k4) · n; alluminio × 0,78 |
| Sovraccarico | I<sub>2</sub> ≤ 1,45 · I<sub>z</sub>: I<sub>2</sub> = 1,3 · I<sub>r</sub> (CEI EN 60947-2), 1,45 · I<sub>n</sub> per i modulari (CEI EN 60898), 1,6…2,1 · I<sub>n</sub> per i fusibili gG; i fusibili aM e MT e gli interruttori senza termica non proteggono dal sovraccarico |
| Neutro e PE ridotti | quando il neutro o il PE hanno sezione minore della fase: l'energia lasciata passare al guasto fase-neutro (o fase-PE) più gravoso, tra il massimo all'inizio della linea e il minimo alla fine, non deve superare K²S² del conduttore (CEI 64-8, 434.3.2 per il neutro, 543.1.1 per il PE) |
| Guasto a fondo linea | alla corrente di guasto più bassa alla fine della linea (fase-neutro, fase-PE o, senza i due, bifase) intervento entro il tempo massimo e I²t ≤ K²S²: per dispositivi fino a 63 A il tempo della tabella 41.1 della CEI 64-8 per i sistemi TN secondo U<sub>0</sub> (0,4 s a 230 V), oltre 63 A 5 s |
| Caduta di tensione | √3 · I<sub>b</sub> · L · (R cos φ + X sen φ) / U (2 · I<sub>b</sub> · … / U<sub>0</sub> con due conduttori caricati), con R e X della **CEI-UNEL 35023**: R in corrente alternata a 90 °C (EPR/XLPE) o 70 °C (PVC), X secondo la formazione (unipolari, bipolare, tripolare); sommata ai tratti a monte che hanno I<sub>b</sub> nella loro riga; senza la caduta nel trasformatore |
| Sezione consigliata | la più piccola delle tabelle che soddisfa insieme portata, sovraccarico, I²t al cortocircuito, guasto a fondo linea (corrente stimata cambiando la resistenza del cavo) e caduta di tensione; se con i cavi in parallelo della linea nessuna sezione basta, propone più cavi per fase (fino a 6) |

**Temperatura del cavo.** Portata, caduta di tensione e verifica I²t considerano il conduttore alla temperatura massima dell'isolante (90 °C EPR/XLPE, 70 °C PVC): è il caso peggiore, a cavo pienamente carico. Con **θ max di lavoro** si può imporre una temperatura più bassa, per esempio 70 °C su un cavo EPR collegato ad apparecchi previsti per 70 °C. Allora:

- la portata si riduce del fattore √((θ − θ<sub>a</sub>) / (θ<sub>max</sub> − θ<sub>a</sub>)), che compare tra i fattori (EPR a 70 °C con ambiente a 30 °C: × 0,82);
- la caduta di tensione usa la resistenza della 35023 riportata a quella temperatura;
- la sezione consigliata tiene conto di entrambe.

Una temperatura non superiore a quella ambiente non dà portata; una oltre quella dell'isolante è ignorata, con una nota. La riga mostra anche la temperatura di lavoro stimata con la corrente d'impiego, θ = θ<sub>a</sub> + (θ<sub>max</sub> − θ<sub>a</sub>) · (I<sub>b</sub> / I<sub>z</sub>)², come informazione. La verifica I²t resta con i K della norma. Le correnti di cortocircuito restano a 20 °C (massime) e a θ<sub>e</sub> (minime), secondo la IEC 60909.

**Fuori dalle tabelle** il calcolo prosegue e lo dice:

- sezione che la posa non dà (per esempio 400 mm² multipolare): la portata non è calcolata finché non si scrive I<sub>0</sub> a mano; le altre verifiche e la sezione consigliata restano;
- temperatura sotto 10 °C: fattore di 10 °C; oltre il limite dell'isolante (PVC 60 °C, EPR 80 °C): nessuna portata, con il motivo;
- profondità, resistività del terreno, numero di circuiti oltre il campo: valore estremo della tabella, con una nota; se il valore estremo non è cautelativo la verifica è segnata «verifica».

La 35023 dà il rame in EPR fino a 630 mm², il rame in PVC fino a 240 mm² e l'alluminio in EPR (cavi unipolari). Dove non arriva, la verifica lo dice: per l'alluminio in PVC e il rame in PVC oltre 240 mm² la R dell'altra tabella è riportata alla temperatura giusta; per le sezioni che nessuna tabella dà la R è calcolata dalla resistività; se manca la reattanza della formazione si usa la X scritta nella riga. Le correnti di cortocircuito non cambiano: restano calcolate secondo la IEC 60909.

### Cavi di media tensione

Con il Tipo **«Unipolare MT»** o **«Tripolare MT»** la portata viene dalla **CEI-UNEL 35027** (cavi isolati in gomma G7, 90 °C, da 10 a 300 mm²):

- **posa**: i metodi della norma, con il suo riferimento tra parentesi (A5, C2, D5, E4…): in aria libera, su parete, in tubo, direttamente interrati, in tubi interrati. I circuiti vicini sono già nella posa (due o tre terne, due o tre cavi tripolari): non c'è un fattore di raggruppamento a parte;
- **tensione di isolamento**: da 3,6/6 a 18/30 kV. Lasciata «secondo la tensione» è la più bassa che copre la tensione del cavo (8,7/15 kV a 15 kV; la 6/10 kV è assimilata alla 8,7/15 kV); si indica quando il cavo ha un isolamento superiore, per esempio 12/20 kV su una rete a 15 kV;
- **temperatura** dell'aria (riferimento 30 °C, fino a 65 °C) o del terreno (20 °C, fino a 35 °C);
- interrati: **profondità** (riferimento 0,8 m, fino a 1,5 m) e **resistività termica** (riferimento 1,5 K·m/W, da 1 a 2,5); per due o tre cavi tripolari direttamente interrati la **distanza** di 70 o 250 mm;
- alluminio × 0,78; con più cavi in parallelo per fase va scelta una posa con lo stesso numero di terne, altrimenti compare un avviso.

La caduta di tensione usa la resistenza calcolata dalla resistività e la X scritta nei dati del cavo, perché la CEI-UNEL 35023 vale fino a 1 kV. La sezione consigliata non è calcolata. Cavi con altro isolamento, o sezioni fuori tabella: portata I<sub>0</sub> a mano.

Con il Tipo **«Linea aerea»** le tabelle delle portate non valgono: i campi della posa non compaiono e la portata è solo quella scritta a mano (I<sub>0</sub>, con il fattore aggiuntivo); la sezione consigliata non è calcolata e la caduta di tensione usa la resistenza calcolata e la X scritta nei dati della linea.

Il riquadro **Linea protetta** tra i risultati del dispositivo riassume I<sub>z</sub>, caduta di tensione totale e sezione consigliata. Vale per ogni cavo di bassa tensione che parte dal punto del dispositivo; per un cavo di media tensione riporta portata e caduta di tensione.

## Corrente condizionata

A valle di un fusibile o di un interruttore limitatore il picco e l'energia non sono più quelli presunti: sono quelli che il dispositivo lascia passare. Nella tabella «Correnti nei punti» del modulo [Cortocircuito](Cortocircuito) la colonna **Ipk** dà, per ogni punto, il picco condizionato dai dispositivi a monte.

- Il punto in cui è messo il dispositivo resta alla corrente presunta, che è quella che il dispositivo deve interrompere; sono condizionati i cavi e i punti a valle.
- Più dispositivi in serie: vale il più basso.
- Un dispositivo che a quella corrente non limita non cambia nulla: la cella dice «non limitata».
- La I″k resta sempre quella presunta, perché serve al potere di interruzione dei dispositivi a valle.
- La parte di corrente dovuta ai motori non è limitata.
- Un dispositivo a monte del trasformatore non condiziona i punti a valle del trasformatore.

La [verifica del quadro](Verifica-quadro) derivata da un punto usa questo picco.

## Trasformatori in parallelo

Con più trasformatori in parallelo ogni ramo ha i suoi punti, come la catena con un trasformatore solo: **Fine cavo del primario Trasf.N**, **Secondario Trasf.N**, **Fine cavo al secondario Trasf.N**. Poi viene il punto **Parallelo dei trasformatori**. Un dispositivo si può mettere su ciascuno.

Un guasto in un punto del ramo è alimentato da due lati, e un dispositivo messo lì è attraversato dall'uno o dall'altro:

| Lato | Corrente |
|---|---|
| Dal proprio trasformatore | quella che il dispositivo porta per un guasto a valle di sé |
| Dal parallelo | il rientro dagli altri rami, più i motori, per un guasto alle sue spalle |

- **Tempi di intervento, picco ed energia lasciati passare**: con la corrente dal proprio trasformatore.
- **Potere di interruzione**: con la più alta delle due.
- **Cavo al secondario del ramo**: con il dispositivo sul secondario è il cavo protetto; con il dispositivo a fine cavo è verificato contro il rientro dal parallelo; con un dispositivo sul primario dello stesso trasformatore è verificato con la sola corrente del ramo.
- **Sul parallelo e a valle**: ogni ramo porta la sua quota, limitata dal proprio dispositivo, e i picchi dei rami si sommano. La somma è a favore di sicurezza.

La ripartizione tra i rami è il partitore tra le impedenze complesse di ogni ramo. Per il guasto fase-terra si usa la stessa quota della sequenza diretta.

## Come il dispositivo a monte vede il guasto in bassa tensione

La corrente nella fase MT più carica, rispetto a quella del cavo riportata con il rapporto di targa, dipende dal tipo di guasto e dal gruppo del trasformatore:

| Guasto sulle sbarre BT | Dyn | Yyn, Dzn |
|---|---|---|
| Trifase | 1 | 1 |
| Bifase | 2/√3 (quanto il trifase) | 1 |
| Fase-terra | 1/√3 | 2/3 |

Per questo il guasto fase-terra è spesso il più gravoso: il cavo porta tutta la corrente, il dispositivo a monte ne vede una parte e interviene più tardi. Lo stesso criterio sceglie il «guasto minimo BT riportato al primario» copiato in [Protezioni MT](Protezioni-MT).

## Opzioni dei grafici e delle verifiche

Sotto i grafici, prima dei risultati e delle verifiche, c'è il riquadro **Opzioni dei grafici e delle verifiche**, fatto come quello di [Protezioni MT](Protezioni-MT): un clic sul titolo lo chiude e ne lascia il riepilogo. Ha tre gruppi.

- **Curve e tempo massimo.** Le levette «mostra i fusibili nei grafici» e «mostra gli interruttori nei grafici» tolgono solo le curve dai grafici: risultati e verifiche restano (per escludere i dispositivi dai calcoli si usa «includi» nelle schede Fusibili e Interruttori del modulo [Impianto](Impianto)). Il **tempo massimo di interruzione** si scrive in **millisecondi**; le frecce lo cambiano di 10 ms alla volta.
- **Trasformatori.** «Inserzione totale dei trasformatori scelti» sovrappone alle curve la somma degli inviluppi di inserzione dei trasformatori accesi nell'elenco **Trasformatori considerati**, una levetta per trasformatore. Un dispositivo a monte è confrontato con i trasformatori che alimenta, uno sui morsetti secondari o sulle sbarre con quelli a cui è collegato; con i trasformatori in serie contano quelli del livello del dispositivo. Per vedere l'inserzione di un solo trasformatore basta spegnere gli altri. «Protezione dei trasformatori scelti da parte dell'interruttore A» verifica sovraccarico e tenuta al cortocircuito: un interruttore sul ramo di un trasformatore acceso verifica quello, altrimenti tutti i trasformatori accesi che lavorano alla sua tensione, ognuno con il suo nome.
- **Motori.** «Spunto dei motori scelti» e l'elenco **Motori considerati**: ogni motore acceso ha la sua curva di spunto e la sua verifica. Spunto, durata dell'avviamento t<sub>avv</sub> e picco iniziale k<sub>p</sub> sono nella scheda di ogni motore, quindi motori diversi possono avere avviamenti diversi.
- **Curva di avviamento diretto.** È disegnata a gradini: picco iniziale k<sub>p</sub>·I<sub>avv</sub> per 20 ms, poi lo spunto I<sub>avv</sub> fino a t<sub>avv</sub>, poi la corrente nominale.
  - Il **picco iniziale** viene dalla componente asimmetrica all'inserzione. La IEC 60034-12 (nota alla tabella delle correnti a rotore bloccato) indica un picco istantaneo da 1,8 a 2,8 volte lo spunto efficace: diviso per √2, cioè come valore efficace equivalente, sono da 1,3 a 2 volte. Il Quaderno tecnico ABB n. 7 indica circa 12 volte la corrente nominale nei primissimi istanti, contro 6-8 volte dello spunto. Il campo **Picco iniziale k<sub>p</sub>** della scheda del motore vale 2 (il valore alto); 1 toglie il picco. I 20 ms (un periodo a 50 Hz) sono una scelta di disegno: le fonti parlano di mezzo periodo per il picco e di pochi periodi per l'asimmetria.
  - Il **gradino a t<sub>avv</sub>** è la rappresentazione convenzionale: durante l'accelerazione la corrente resta vicina a quella a rotore bloccato e cala in fretta quando il motore si avvicina alla velocità nominale.

I gruppi dei trasformatori e dei motori compaiono solo se l'impianto ne ha. Nei file salvati prima della 0.2.42, dove si sceglieva un solo trasformatore e un solo motore da un menu, restano accesi quelli.

## Scelta e regolazione accanto alle curve

Fusibili e interruttori si aggiungono con **+ Aggiungi** nello [schema dell'impianto](Impianto) e si scelgono con un clic sul loro nome: la finestra del dispositivo compare a destra, accanto alle curve. Per ogni dispositivo: nome e **Posizione**, cioè il punto dell'impianto da cui prende tensione e correnti. Scegliendo **Manuale (non collegato all'impianto)** compaiono i campi per scrivere a mano tensione, I″k, ip e corrente minima: il dispositivo non entra nello schema né nella corrente condizionata. Poi, subito sotto, tipo e taglia per i fusibili oppure serie, esecuzione, taglia e regolazioni (Ir, tr, curva, Isd, tsd, I²t, Ii) per gli interruttori. Le curve si aggiornano a ogni scelta.

Spunto dei motori, inserzione dei trasformatori e tempo massimo di interruzione si scelgono **una volta sola**, nelle [opzioni dei grafici e delle verifiche](#opzioni-dei-grafici-e-delle-verifiche), e valgono per tutti i dispositivi.

## Regolazioni trascinabili sul grafico

Sulle curve degli interruttori con sganciatore regolabile compaiono delle **maniglie**: un pallino con doppia freccia, ↔ per le soglie di corrente (Ir, Isd, Ii) e ↕ per i tempi (tr, tsd). Si trascinano lungo il loro asse; la maniglia si ferma solo sui valori offerti dallo sganciatore e aggiorna in diretta il campo, le curve e le verifiche. Compaiono solo le regolazioni che hanno più di un valore. Al tocco serve una pressione prolungata, così lo scorrimento della pagina resta libero. Se due maniglie cadrebbero una sull'altra, la seconda si scosta e un filo tratteggiato la lega al suo punto.

Sui grafici si lavora anche con il mouse:

- **Zoom**: Ctrl + rotella ingrandisce attorno al cursore; un clic sulla scritta «zoom attivo» in alto a destra torna al campo intero. La rotella da sola scorre la pagina.
- **Finestra separata**: il doppio clic apre il grafico in un'altra finestra, da portare per esempio a tutto schermo su un secondo monitor. La copia segue la pagina e lì funzionano anche zoom e maniglie.
- **Annulla**: Ctrl+Z riporta indietro l'ultimo spostamento di una maniglia, se il cursore non è in un campo di testo.
- **Nascondere le maniglie**: Ctrl+clic sul grafico (⌘+clic sul Mac) nasconde le maniglie di quel grafico, per leggere meglio le curve; un altro Ctrl+clic le rimostra. In alto a destra resta la scritta «maniglie nascoste».

I grafici restano alla loro misura e centrati anche sugli schermi larghi. Maniglie e zoom ci sono solo a schermo: il PDF non cambia.

## Tratteggi delle curve

| Curva | Tratto |
|---|---|
| Dispositivi | linea continua (a tratti per distinguerne un secondo) |
| Trasformatore: inserzione, tenuta e sovraccarico, In | linea-punto |
| Avviamento del motore | punti |
| Corrente di guasto massima / minima | tratti / punti |
| Limiti: K²S² del cavo, limiti del distributore | tratti lunghi |

Gli stessi tratteggi valgono nei grafici di Protezioni MT.

## Limiti

- La sequenza ha un solo ramo: due dispositivi nello stesso punto proteggono lo stesso tratto.
- Un dispositivo senza cavo a valle non ha la verifica del cavo.
- Nei punti interni di un ramo in parallelo (primario e secondario) il guasto fase-terra non è calcolato.
- Le curve sono quelle medie o di banda dei cataloghi: va considerata la tolleranza.
