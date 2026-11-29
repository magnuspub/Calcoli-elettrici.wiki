# Modulo Rischio da fulmine

Valutazione del rischio dovuto al fulmine secondo **CEI EN IEC 62305-2**, con il calcolo del rischio R per ogni zona e della frequenza di danno F.

## Come è organizzato

**Progetto e soglie.** Nome della valutazione e valori tollerabili R T e F T. La protezione è necessaria quando in una zona il rischio supera il valore tollerabile (art. 7.3) o la frequenza di danno supera F T (art. 9.3). Le soglie le fissa il progettista o l'autorità competente.

**Sito e struttura.** Dimensioni in metri, densità di fulminazione N G, coefficiente di posizione. Dal N G il programma ricava N SG = k·N G (All. A.1): il coefficiente k è quello del fornitore dei dati di fulminazione, 2 se non disponibile.

**Linee entranti e impianti interni.** Una voce per ogni linea metallica entrante con l'impianto interno che alimenta. Le sezioni si elencano dalla struttura verso il nodo (cabina, centrale); se la lunghezza non è nota si usa 1000 m (All. A.4).

**Zone di rischio.** Per un edificio semplice basta una zona interna. Si aggiungono zone quando cambiano pavimento, compartimento antincendio, presenza di persone o perdite (art. 8.3): il rischio si confronta con la soglia zona per zona.

**Esito.** Per ogni zona il rischio R = R L1 + R L2 confrontato con R T, e la frequenza F confrontata con F T, con il dettaglio delle componenti e degli eventi pericolosi all'anno.

## Salvataggio

Il modulo ha **Salva** e **Apri…** propri, oltre al «Salva» della barra degli strumenti: una valutazione si può quindi scambiare da sola. Un file del solo rischio da fulmine aperto con «Apri» viene caricato in questo modulo senza toccare gli altri.

Sono compresi alcuni esempi già compilati, tra cui quello dell'Allegato F della norma.

## Limiti dichiarati dal modulo

- Gli Allegati A, B e C della norma sono informativi e riportano valori tipici: ogni valore proposto resta modificabile («Altro valore…») e la scelta spetta al progettista.
- P SPD usa i valori delle Tabelle B.7 e B.8; la valutazione di dettaglio dell'Allegato D (grafici) non è implementata e, se serve, il valore va inserito a mano.
- N M è calcolato per zona con la tenuta più bassa fra gli impianti presenti.

Le formule sono riportate per esteso in [Formule e norme](Formule-e-norme).
