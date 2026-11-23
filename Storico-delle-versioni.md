# Storico delle versioni

Dalla più recente. Tra parentesi le versioni delle altre due pagine, quando cambiano insieme.

| Versione | Che cosa cambia |
|---|---|
| 0.2.15 | Colonna Ipk e punti dei rami in parallelo anche nelle tabelle del PDF e nel foglio Excel «Punti» |
| 0.2.14 | **Barra dei componenti** con riquadro laterale; fusibili e interruttori nello schema del PDF; **Corrente condizionata** a valle dei dispositivi limitatori; **trasformatori in parallelo** con i punti di ogni ramo e un dispositivo per punto; nomi dei punti allineati alle levette dei cavi; torna la «Sezione minima protetta»; il modulo si chiama «Coordinamento protezioni»; fusibili e interruttori prima dei motori ed esclusi all'apertura |
| 0.2.12 | «includi» anche sulle schede Fusibili e Interruttori del modulo Impianto; nel Coordinamento protezioni le levette mostrano o nascondono solo le curve |
| 0.2.11 | **Diagramma dell'andamento della corrente di cortocircuito**; il report del distributore si importa anche dalla scheda Sorgente: una sola importazione compila la rete e i limiti di Protezioni MT |
| 0.2.10 | Torna l'icona semplice, linea spezzata bianca su fondo pieno |
| 0.2.9 | **Guasto BT visto dal lato MT**: la verifica del cavo al secondario e il guasto minimo BT di Protezioni MT considerano il fase-terra (e il bifase con Yyn e Dzn) con il fattore del gruppo del trasformatore |
| 0.2.8 | **Coordinamento protezioni riordinato**: tipo e regolazioni dei dispositivi scelti accanto alle curve (in Impianto restano nome e posizione); un solo gruppo di comandi per spunto, inserzione e tempo massimo; tratteggi uguali in tutti i grafici |
| 0.2.7 | **Cavo al secondario del trasformatore** verificato con il dispositivo a monte (fusibile, interruttore o protezione MT) |
| 0.2.6 | Riordino interno del codice dopo la nuova struttura; nessun cambiamento nei calcoli |
| 0.2.5 | **Circuito di ogni dispositivo dalla sequenza**: cavo protetto, avviamento dei motori e inserzione del trasformatore verificati per ogni fusibile e interruttore |
| 0.2.4 | **Collegamenti tra moduli**: il quadro prende i dati dal dispositivo o dal punto da cui è derivato; il guasto a terra MT dalle protezioni MT |
| 0.2.3 | **Elenco libero** di fusibili e interruttori, ciascuno con posizione, tensione e correnti proprie |
| 0.2.2 | La **tensione della sorgente prevale** sulla targa del primario dei trasformatori |
| 0.2.1 | Fusibili e interruttori nel modulo Impianto; nuovo modulo **Coordinamento protezioni** |
| 0.2.0 | **Nuova struttura a moduli numerati**: modulo Impianto, moduli MT visibili solo con fornitura MT |
| 0.1.34 | Protezioni MT: **tarature 67N del distributore**, importazione del report in PDF, barra delle tensioni, levette per trasformatori e dispositivi, tutte le curve alla tensione della rete MT |
| 0.1.33 *(0.2.8 · 0.1.3)* | Nuova icona su fondo bianco per le tre pagine |
| 0.1.32 | Protezioni MT: **diagramma vettoriale della direzionale di terra 67N** |
| 0.1.31 | Spunto del motore riportato alla tensione del punto scelto |
| 0.1.30 | Codice riordinato in sezioni, con la mappa |
| 0.1.27–0.1.29 | Aggiornamento del file dalla pagina, chiusura della finestra dei grafici, fumetti dentro la finestra |
| 0.1.26 *(0.2.7 · 0.1.2)* | Icone e dati per installare le tre pagine come app sulla schermata Home o sul desktop; cartella `icone/` nel repository. In revisione |
| 0.1.25 | **Guasto fase-terra** dalla sezione N/PE e dal rapporto X0/X di ogni cavo, senza più la scheda dedicata; R0 = RT per il trasformatore Dyn; motori nella corrente massima; picco con il κ del guasto trifase. Il fattore 1,15 del picco (metodo B) si applica solo se un ramo in parallelo ha R/X ≥ 0,3 |
| 0.1.24 | **Tensione nominale della rete** nel punto di guasto, dedotta dal secondario con la regola del 6 % e imponibile a mano |
| 0.1.23 *(0.2.6 · 0.1.1)* | Icona della pagina nella scheda del browser |
| 0.1.22 | Protezioni MT: sfondo dei sotto-moduli e tasto dei valori minimi CEI 0-16 sempre visibile |
| 0.1.21 | Grafici a tutta larghezza e apribili in una finestra a parte con doppio clic; sotto-moduli a scomparsa in Protezioni MT |
| 0.1.20 | Protezioni MT: limite I> del distributore e importazione delle tarature dal file del relè (NA016) |
| 0.1.19 | Punti di calcolo ai morsetti del trasformatore con cavi dedicati |
| 0.1.18 *(0.2.5)* | Nodo del punto alle sbarre nello schema del PDF; collegamento al repository in Gestione curve |
| 0.1.17 | **Cortocircuito in ogni punto della catena**, contributo dei motori a ritroso, correnti minime nelle Protezioni MT |
| 0.1.16 | Pulsante «scarica Gestione curve» e collegamento al repository |
| 0.1.15 | Correzioni dal ricontrollo, colori dei grafici e **prove di regressione** |
| 0.1.14 | **Correnti massime e minime** secondo la IEC 60909-0:2026 |
| 0.1.13 | Protezioni MT: fasce di tolleranza e tenuta del trasformatore |
| 0.1.12 | Protezioni MT: interruttori BT riportati alla tensione MT |
| 0.1.11 | Corretto l'avviso di nuova versione sempre visibile |
| 0.1.10 *(0.2.4)* | **Ricerca degli aggiornamenti** dal repository |
| 0.1.9 | Inserzione dei trasformatori nei file salvati in precedenza; pagina su schermi stretti |
| 0.1.8 | **Modulo Protezioni MT**; dati di inserzione nelle righe dei trasformatori; coordinate sui grafici |
| 0.1.7 | Fusibili MT FMT, moduli a scomparsa, tabelle gestibili; nuovo editor **Gestione curve** |
| 0.1.6 | **Salva tutto** e **Apri tutto…** |
| 0.1.5 | PDF di interruttori e fusibili con i grafici di limitazione e I²t |
| 0.1.4 | **Modulo Rischio da fulmine** (CEI EN IEC 62305-2) |
| 0.1.3 | Prima versione pubblicata nel repository |

`Manutenzione.html` è comparso con la 0.1.0 durante lo sviluppo della 0.1.19.

Le novità dell'ultima versione pubblicata sono anche in `versione.json`, ed è quello che il pulsante «cerca aggiornamenti» mostra dentro il programma.
