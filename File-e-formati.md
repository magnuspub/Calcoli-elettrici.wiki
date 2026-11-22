# File e formati

## Salva tutto / Apri tutto

I pulsanti in cima alla pagina salvano e rileggono i dati di tutti i moduli in un file `.json`, chiamato `Calcoli_elettrici_<data>_<ora>.json`.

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
