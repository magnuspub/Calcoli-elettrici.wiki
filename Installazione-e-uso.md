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

- I moduli sono a scomparsa: il titolo apre e chiude il modulo. **Espandi tutti i moduli** in alto apre tutto.
- Ogni interruttore «includi» accende o spegne una parte del calcolo (la rete a monte, i trasformatori, i cavi, i motori).
- Accanto a molti campi c'è una **i**: passandoci sopra appare la spiegazione del dato, con il riferimento di norma.
- I risultati si aggiornano a ogni modifica: non c'è un pulsante «calcola».
- I grafici occupano la larghezza della pagina. Un **doppio clic** su un grafico lo apre in un'altra finestra, che resta aggiornata a ogni modifica: si può tenere su un secondo schermo. La finestra si chiude insieme alla pagina.
- La pagina si adatta allo schermo del telefono e del tablet.
- Il tema chiaro o scuro segue l'impostazione del sistema operativo.

## Salvare il lavoro

In alto:

- **Salva tutto** scrive un file `.json` con i dati di tutti i moduli;
- **Apri tutto…** li rilegge.

Il file è di testo, leggibile, e si può tenere insieme ai documenti del progetto. I file salvati con le versioni precedenti si riaprono con le versioni nuove; quando una versione cambia il modo di inserire un dato, all'apertura compare un avviso che dice che cosa è cambiato. Vedi [File e formati](File-e-formati).

## Stampare ed esportare

Ogni modulo ha due pulsanti:

- **↧ PDF** apre una finestra di stampa con la relazione del modulo: dati, risultati, grafici e formule. Si stampa su carta o si salva come PDF dal browser.
- **↧ Excel** scarica un foglio di calcolo con i dati, i passaggi e i **risultati come formule**: aprendolo in Excel o LibreOffice si vede ogni passaggio e si possono cambiare i dati di partenza ricalcolando tutto.

## Installare come app

Dalla versione 0.1.26 ogni pagina porta con sé icona, nome e dati per essere aggiunta alla schermata Home del telefono o al desktop, e aprirsi in una finestra propria senza barre del browser.

Questo funziona quando la pagina è aperta **da un indirizzo web**: aggiungere alla schermata Home una pagina aperta dal disco, su telefono, in genere non è possibile.

## Aggiornamenti

In fondo alla pagina:

- **cerca aggiornamenti** confronta la versione in uso con `versione.json` del repository e dice se ce n'è una più recente, con le novità;
- **scarica Gestione curve** scarica l'editor dei dati di catalogo.

Quando c'è una versione nuova compaiono due pulsanti:

- **Scarica** mette il file nuovo nella cartella dei download: lo sposti tu al posto di quello in uso;
- **Sostituisci questo file…** chiede la cartella in cui si trova il file aperto, vi lascia una copia della versione attuale (`Calcoli_elettrici_bak_0.1.27.html`), riscrive il file e ricarica la pagina. Lo fanno solo Chrome ed Edge: altrove il pulsante non compare.

L'aggiornamento riscrive tutto il file, curve e tabelle comprese: se le hai modificate con «Gestione curve» tieni da parte la tua copia.

Nessun aggiornamento avviene da solo: il file che hai resta quello finché non lo sostituisci tu.
