# Installazione e uso

## Scaricare il programma

1. Apri il repository: <https://github.com/magnuspub/Calcoli-elettrici>
2. Fai clic su `Calcoli_elettrici.html`
3. Usa il pulsante **Download raw file** (l'icona con la freccia in giù, in alto a destra del file)

Si ottiene un unico file. Non c'è nulla da installare: nessun programma di appoggio, nessuna libreria da scaricare, nessun account.

## Aprire

Doppio clic sul file: si apre nel browser predefinito. Funzionano Chrome, Edge, Firefox e Safari in versione recente.

Il programma funziona **senza collegamento a internet**. L'unica funzione che usa la rete è la ricerca degli aggiornamenti, che si avvia solo quando la chiedi.

Dove tenerlo: in una cartella di progetto, su una chiavetta, in una cartella sincronizzata. Essendo un file solo, si può anche allegare a una e-mail o archiviare insieme ai documenti di commessa, così resta la versione con cui è stato fatto quel calcolo.

## Usare la pagina

- **In alto** c'è la barra degli strumenti: Apri, Salva, PDF, Excel, Descrizioni, Aggiornamenti. Sotto, le **schede dei moduli**: se ne vede uno alla volta. A destra, **Norme e formule** apre la pagina con le norme di riferimento e le formule usate dal programma, e **Tutti i moduli** mostra i moduli in fila in una pagina sola, con norme e formule in fondo.
- **A sinistra** c'è lo [schema dell'impianto](Impianto): con **+ Aggiungi** si inseriscono gli oggetti, un clic su un oggetto apre la sua finestra a destra. Rischio da fulmine, Relazioni e Norme e formule non usano lo schema, che lì non compare.
- **Le stesse regole in tutti i moduli**: il titolo comincia con il nome della scheda; i campi si chiamano «nome simbolo (unità)» e hanno tutti la stessa altezza; le scelte sì/no sono levette; le sezioni che si aprono e chiudono hanno ▸ (chiusa) e ▾ (aperta), le spiegazioni sono link blu; i titoli dei risultati e delle sezioni sono in maiuscolo, ma simboli e unità restano scritti come sono (mΩ resta mΩ); l'esito di ogni verifica è un'etichetta: **✓ ok**, **verifica**, **✗ no**; la ✕ rossa in alto a destra di un riquadro toglie l'oggetto.
- La **riga di stato** sotto le schede conferma l'apertura di un file e sparisce dopo qualche secondo; un avviso resta finché non ci si fa clic sopra.
- **Passando con il mouse su un nome** (un campo, un titolo, un pulsante, una scheda, una voce di menù) compare la sua descrizione, con il riferimento di norma quando serve. **Descrizioni** mostra o nasconde le spiegazioni estese dei moduli e delle schede. Su telefono e tablet la descrizione compare toccando il nome.
- I risultati si aggiornano a ogni modifica: non c'è un pulsante «calcola».
- I grafici occupano la larghezza disponibile. Un **doppio clic** su un grafico lo apre in un'altra finestra, che resta aggiornata a ogni modifica: si può tenere su un secondo schermo. La finestra si chiude insieme alla pagina.
- La pagina si adatta allo schermo del telefono e del tablet: lo schema diventa una striscia in basso, con la tensione e i punti di guasto scritti in verticale per far posto agli oggetti; la finestra di un oggetto sale dal basso. Fino a 760 px di larghezza i moduli non hanno il riquadro esterno: resta il titolo con una riga sotto, e il contenuto usa quasi tutta la larghezza dello schermo. Le schede dei moduli scorrono di lato: una sfumatura a destra indica che ce ne sono altre.
- Il tema chiaro o scuro segue l'impostazione del sistema operativo.

## Salvare il lavoro

Nella barra degli strumenti:

- **Salva** scrive un file `.json` con i dati di tutti i moduli;
- **Apri** li rilegge.

Il file è di testo, leggibile, e si può tenere insieme ai documenti del progetto. I file salvati con le versioni precedenti si riaprono con le versioni nuove; quando una versione cambia il modo di inserire un dato, all'apertura compare un avviso che dice che cosa è cambiato. Vedi [File e formati](File-e-formati).

## Stampare ed esportare

I pulsanti **PDF** ed **Excel** della barra degli strumenti esportano il modulo aperto:

- **PDF** apre una finestra di stampa con la relazione del modulo: dati, risultati, grafici e formule. Si stampa su carta o si salva come PDF dal browser.
- **Excel** scarica un foglio di calcolo con i dati, i passaggi e i **risultati come formule**: aprendolo in Excel o LibreOffice si vede ogni passaggio e si possono cambiare i dati di partenza ricalcolando tutto.

Con «Tutti i moduli» ogni modulo ha i suoi due pulsanti accanto al titolo.

## Installare come app

Dalla versione 0.1.26 ogni pagina porta con sé icona, nome e dati per essere aggiunta alla schermata Home del telefono o al desktop, e aprirsi in una finestra propria senza barre del browser.

Questo funziona quando la pagina è aperta **da un indirizzo web**: aggiungere alla schermata Home una pagina aperta dal disco, su telefono, in genere non è possibile.

## Aggiornamenti

Il pulsante **Aggiornamenti** della barra degli strumenti porta al riquadro in fondo alla pagina:

- **cerca aggiornamenti** confronta la versione in uso con `versione.json` del repository e dice se ce n'è una più recente, con le novità;
- **scarica Gestione curve** scarica l'editor dei dati di catalogo.

Quando c'è una versione nuova compaiono due pulsanti:

- **Scarica** mette il file nuovo nella cartella dei download: lo sposti tu al posto di quello in uso;
- **Sostituisci questo file…** chiede di indicare il file aperto nella pagina e prepara la versione nuova; poi compare **Conferma la sostituzione**: il browser chiede il permesso di salvare le modifiche, la versione attuale viene scaricata in copia nella cartella dei download (`Calcoli_elettrici_bak_0.2.45.html`), il file viene riscritto e la pagina si ricarica. Lo fanno solo Chrome ed Edge: altrove il pulsante non compare.

Fino alla 0.2.45 «Sostituisci questo file…» chiedeva la cartella, e il browser rifiuta le cartelle Download, Desktop e Documenti con l'avviso «contiene file di sistema». Chi ha una di quelle versioni in una di quelle cartelle aggiorna una volta con **Scarica** (oppure sposta il file in una sottocartella); dalla 0.2.46 la sostituzione funziona anche lì.

L'aggiornamento riscrive tutto il file, curve e tabelle comprese: se le hai modificate con «Gestione curve» tieni da parte la tua copia.

Nessun aggiornamento avviene da solo: il file che hai resta quello finché non lo sostituisci tu.
