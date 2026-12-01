# Gestione curve e banca dati

I dati di catalogo di fusibili e interruttori sono dentro `Calcoli_elettrici.html`, insieme alle tabelle del programma. `Gestione_curve.html` è l'editor che permette di correggerli e di aggiungerne, senza mettere le mani nel codice.

## Che cosa c'è nella banca dati

| Catalogo | Contenuto |
|---|---|
| Fusibili | 5 gruppi, una quarantina di famiglie, oltre 400 taglie: cilindrici C, D, D0 e a coltello NH (gG, aM, gTr, aR, gR), più i fusibili MT Italweber FMT |
| Interruttori | una sessantina di serie, oltre mille famiglie e alcune migliaia di taglie e regolazioni: Eaton (modulari, salvamotori, scatolati, aperti) e ABB SACE Tmax XT |
| Sezionatori | 85 tipi ABB, serie OT (manuali) e OTM (motorizzati) da 16 a 4000 A, a 3 e a 4 poli, con la stessa codifica degli interruttori (serie, esecuzione, tipo): tensione, corrente nominale, I<sub>cw</sub> per 1 s e al tempo breve, I<sub>cm</sub>. Solo dati di targa, senza curve: si scelgono nella finestra del quadro |
| Ripartitori | 40 tipi a targa fissa per le sbarre del quadro, con la stessa codifica (serie, poli, tipo): Teknomega Ω BLOCK a morsettiera e compatti, ripartitori in kit PSP; ABB ripartitori modulari e Unifix H. Tensione, corrente nominale, I<sub>cw</sub> per 1 s, I<sub>pk</sub>, numero di uscite. Solo dati di targa: si scelgono nella finestra del quadro |
| Tabelle | curve dei relè MT, fattore n della 61439, coefficienti K dei cavi, resistività e reattanze tipiche, valori della 62305-2 |

Per ogni dispositivo si conservano la curva tempo-corrente per punti (tempo minimo e massimo dove previsto), la curva di limitazione del picco, la curva I²t, le tolleranze degli sganciatori elettronici e i dati di targa (I n, I cu, tensioni).

## L'editor

Si scarica dal pulsante **scarica Gestione curve** in fondo al programma, oppure dal repository. È anch'esso una pagina sola, offline.

Il modo di lavorare è: **Apri `Calcoli_elettrici.html`…** → modifica → **Salva…**. L'editor legge i database interni del programma e le sue tabelle, li modifica e riscrive il file con i dati aggiornati; il resto del programma non viene toccato. Conviene tenere una copia del file prima di sovrascriverlo.

Quattro sezioni:

- **Fusibili** e **Interruttori** — famiglie e taglie: duplica, nuovo, elimina, rinomina, ordina per corrente nominale. I punti della curva si modificano in tabella oppure sul grafico: clic per scegliere un punto, trascinamento per spostarlo, doppio clic sul grafico per aggiungerne uno. Per gli interruttori la curva è riferita alle regolazioni più alte, con la banda massima in verde e la minima in viola; il programma la riporta poi alle regolazioni scelte.
- **Tabelle** — le tabelle del programma: curve dei relè MT, coefficienti dei cavi, tensione di contatto ammissibile (con il riferimento della Tabella B.3 della EN 50522), esempi del modulo rischio da fulmine.
- **Controlli** — verifiche di coerenza sui dati prima di salvare.

## Quando una curva cambia

Le prove di regressione tengono un'**impronta della banca dati** (tabelle, tre fusibili per famiglia, due interruttori per serie): se un dato cambia, la prova lo segnala. Una modifica voluta si registra riscrivendo il riferimento, così la volta dopo la differenza non compare più. Vedi [Prove e verifiche](Prove-e-verifiche).
