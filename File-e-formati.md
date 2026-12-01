# File e formati

## Salva / Apri

I pulsanti **Salva** e **Apri** della barra degli strumenti (fino alla 0.2.25 «Salva tutto» e «Apri tutto…») salvano e rileggono i dati di tutti i moduli in un file `.json`, chiamato `Calcoli_elettrici_<data>_<ora>.json`.

Il file è di testo e si legge anche a occhio:

```json
{
 "app": "Calcoli elettrici",
 "versione": "0.1.25",
 "formato": 1,
 "moduli": {
  "modCC": {
   "campi": { "cfac": "1.05", "ccTk": "1", "ipMethod": "B", "…": "…" },
   "trasformatori": [ … ],
   "cavi": [ { "desc": "Montante", "mat": "Cu", "S": "240", "L": "18",
               "n": "2", "x": "0.08", "te": "250", "Sn": "240", "kx0": "4" } ],
   "motori": [ … ]
  },
  "modFUS": { … }, "modCB": { … }, "modPMT": { … },
  "modVK": { … }, "modMT": { … }, "modREL": { … }, "modLP": { … }
 }
}
```

All'apertura il programma dice quanti parametri ha ripristinato e segnala:

- i dispositivi non trovati nella banca dati (un fusibile o un interruttore tolto dal catalogo);
- le voci non riconosciute, che vengono ignorate;
- le **note di compatibilità**, quando una versione nuova ha cambiato il modo di inserire un dato. Per esempio, i file salvati fino alla 0.1.24 avevano una scheda «Guasto fase-terra» che nella 0.1.25 non c'è più: all'apertura il programma avvisa che ora il guasto fase-terra si indica con la sezione N/PE dei cavi.

Dalla 0.2.27 ogni cavo ha gli stessi dati. Quelli del cavo dalla sorgente e dei cavi di ogni trasformatore che prima non c'erano (nome, portata e caduta di tensione) si aggiungono al file tra i campi della sorgente (`sc_…`) e nella riga del trasformatore (`hv…`, `c…`). Aprendo un file precedente prendono i valori di un cavo nuovo; le linee restano com'erano.

Dalla 0.2.37 ogni riga delle linee ha il campo `lv`: vale `0` per una linea a monte dei trasformatori, è vuoto per una linea a valle. Nei file precedenti manca, e le linee restano a valle come sempre.

Dalla 0.2.38 ogni trasformatore ha il campo `st`, il suo stadio: vuoto per il primo, `2`, `3`… per quelli in serie; i trasformatori con lo stesso valore sono in parallelo. Il campo `lv` di una linea vale `0` a monte di tutti gli stadi, `1`, `2`… dopo lo stadio con quel numero, vuoto a valle di tutti. Il modulo Protezioni MT salva in `pm_lv` lo stadio scelto come livello di lavoro. I file precedenti si aprono come sempre: un solo stadio.

Dalla 0.2.44 ogni quadro ha il campo `sTipo`: il nome del sezionatore generale scelto dalla banca dati (vuoto o assente: dati scritti a mano, come nei file precedenti). I dati di targa restano salvati nei campi di sempre (`sIn`, `sIcw`, `stcw`, `sIcm`).

Dalla 0.2.45 ogni quadro ha i campi `bTipo` e `d1Tipo`, `d2Tipo`, `d3Tipo`: la sigla del ripartitore scelto dalla banca dati per le sbarre principali e per ogni gruppo di sbarre derivate (vuoto o assente: dati scritti a mano, come nei file precedenti). I dati di targa restano nei campi di sempre (`bIcw`, `btcw`, `bIpk`, `d1Icw`…).

Dalla 0.2.43 ogni cavo ha due campi al posto di `Sn` da solo: `Sn` è la sezione del **neutro** e `Spe` quella del **PE** (`cSn` e `cSpe` per il cavo al secondario di un trasformatore). Vuoto: sezione della CEI 64-8; `0`: conduttore assente o non noto. Nei file precedenti manca `Spe`: all'apertura il valore di `Sn` vale per tutti e due e il vuoto diventa `0`. La Sorgente ha in più `Ik1Q` e `rx1Q`, la corrente fase-neutro della rete e il suo R/X per le forniture trifase in bassa tensione (assenti o vuoti: non calcolato).

Dalla 0.2.42 il modulo Coordinamento salva `trasformatoriEsclusi` e `motoriEsclusi`: le posizioni, nell'elenco dell'impianto, dei trasformatori e dei motori con la levetta spenta (come `trasformatoriEsclusi` di Protezioni MT). I file precedenti hanno `trasformatore` e `motore`, la posizione dell'unico scelto dal menu: all'apertura resta acceso solo quello. Il tempo massimo di interruzione resta in `co_tmax`, in secondi, anche se sullo schermo si scrive in millisecondi.

Dalla 0.2.39 i fattori di tensione dei livelli a monte stanno in `cfacQ` e `cfacQmin` (livello della rete, tra i campi del cortocircuito) e in `cmx` e `cmn` del primo trasformatore di ogni stadio (livello alimentato da quello stadio, se non è l'ultimo). Vuoti o assenti: valore della Tabella 1, come nei file precedenti.

Il formato è pensato per restare leggibile dalle versioni successive: le prove di regressione riaprono a ogni versione anche casi salvati con la 0.1.15.

Un file che contiene **solo** il modulo rischio da fulmine viene aperto in quel modulo, senza toccare gli altri.

## Esportazione PDF

Il pulsante **↧ PDF** di ogni modulo apre una finestra di stampa con la relazione: dati di ingresso, risultati, verifiche con il loro esito, grafici e formule usate. Dalla finestra di stampa del browser si sceglie la stampante oppure «Salva come PDF».

Il PDF riporta solo i campi effettivamente in uso: le parti escluse e i sotto-moduli non pertinenti non compaiono.

## Esportazione Excel

Il pulsante **↧ Excel** scarica un file `.xlsx` che non contiene solo i numeri: contiene i **passaggi come formule**. Aprendolo in Excel o LibreOffice si vede come si arriva a ogni risultato, e cambiando un dato di partenza tutto si ricalcola.

Per il cortocircuito il foglio «Cortocircuito» riporta le tabelle delle impedenze (rete, trasformatori, cavi, motori) e il calcolo delle correnti; il foglio «Punti» ripete il calcolo per ogni punto della catena.

Che le formule siano corrette è controllato a ogni versione: i fogli vengono ricalcolati da LibreOffice e confrontati con i risultati del programma, vedi [Prove e verifiche](Prove-e-verifiche).

## versione.json

Nel repository c'è un piccolo file con la versione pubblicata delle tre pagine:

```json
{
 "Calcoli_elettrici.html": {
  "versione": "0.1.25",
  "data": "19/11/2026",
  "novita": "…"
 },
 "Gestione_curve.html": { … },
 "Manutenzione.html": { … }
}
```

È quello che il pulsante **cerca aggiornamenti** confronta con la versione in uso: se ce n'è una più recente, mostra la data e le novità. Il file viene letto da `raw.githubusercontent.com`; senza rete la ricerca non parte e il programma continua a funzionare.
