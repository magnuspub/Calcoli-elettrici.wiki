# Calcoli elettrici

Programma per il calcolo delle correnti di cortocircuito e per le verifiche che ne discendono, in impianti di bassa e media tensione. È **una sola pagina HTML**: si scarica, si apre con un doppio clic e funziona senza installazione e senza rete. I dati restano sul computer: nessun calcolo e nessun dato esce dalla pagina.

Riferimenti normativi principali: **IEC EN 60909-0** (correnti di cortocircuito), **IEC EN 61439-1** (quadri BT), **IEC 60269** e **IEC 60947-2** (fusibili e interruttori), **CEI 0-16** e **CEI EN 50522** (protezioni e guasto a terra MT), **CEI EN IEC 62305-2** (rischio da fulmine).

> Strumento di supporto al predimensionamento. Non sostituisce il calcolo di progetto né le verifiche di targa del costruttore del quadro.

## Per cominciare

- [Installazione e uso](Installazione-e-uso) — scaricare, aprire, salvare, stampare, aggiornare
- [File e formati](File-e-formati) — «Salva tutto», esportazioni PDF ed Excel, `versione.json`

## I moduli

| N. | Modulo | A che cosa serve |
|---|---|---|
| 1 | [Impianto](Impianto) | I componenti dell'impianto in sequenza: sorgente, trasformatori, linee, motori, fusibili, interruttori |
| 2 | [Calcolo corrente di cortocircuito](Cortocircuito) | Correnti di guasto trifase, bifase e fase-terra in ogni punto, massime e minime (IEC 60909) |
| 3 | [Progettazione protezioni MT](Protezioni-MT) | Relè 50/51, 51N, 67N, selettività e tarature del distributore. Solo con fornitura MT |
| 4 | [Verifica guasto a terra MT](Guasto-a-terra-MT) | Tensione totale di terra e sicurezza delle persone. Solo con fornitura MT |
| 5 | [Coordinamento protezioni BT](Coordinamento-protezioni-BT) | Fusibili e interruttori dell'impianto sugli stessi grafici, con le verifiche di ogni dispositivo |
| 6 | [Verifica cortocircuito quadri IEC 61439](Verifica-quadro) | Tenuta al cortocircuito del quadro, derivato da un dispositivo o da un punto dell'impianto |
| 7 | [Verifica rischio da fulmine](Rischio-da-fulmine) | Valutazione del rischio secondo CEI EN IEC 62305-2 |
| 8 | [Relazioni tra grandezze di corrente](Relazioni-rapide) | Conversioni tra Icc, Icw, Ipk, I²t, picco e R/X |

I numeri sono quelli che si vedono nella pagina con fornitura in media tensione; con fornitura BT i moduli 3 e 4 sono nascosti e gli altri scalano.

## Approfondimenti

- [Formule e norme](Formule-e-norme) — tutte le formule usate, con il riferimento di norma
- [Gestione curve e banca dati](Gestione-curve-e-banca-dati) — i cataloghi di fusibili e interruttori e il loro editor
- [Prove e verifiche](Prove-e-verifiche) — prove di regressione e confronto con gli esempi di IEC TR 60909-4
- [Manutenzione e sviluppo](Manutenzione-e-sviluppo) — struttura del repository, come si modifica il programma
- [Storico delle versioni](Storico-delle-versioni)

## Il progetto

Repository: <https://github.com/magnuspub/Calcoli-elettrici>

Tre pagine, ognuna autonoma e scaricabile da sola:

- `Calcoli_elettrici.html` — il programma;
- `Gestione_curve.html` — editor dei dati di catalogo, per chi aggiunge o corregge curve;
- `Manutenzione.html` — ambiente per modificare a mano il programma e lanciare le prove.

Autore: Federico Magnani.
