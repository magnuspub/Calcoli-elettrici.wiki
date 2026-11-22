# Manutenzione e sviluppo

## Il repository

```
Calcoli_elettrici.html    il programma
Gestione_curve.html       editor dei dati di catalogo
Manutenzione.html         ambiente di manutenzione
versione.json             versioni pubblicate e novità
icone/                    le icone delle tre pagine come file SVG e PNG
prove/                    prove di regressione
```

Ogni pagina è autonoma: HTML, stile e codice in un file solo, senza librerie esterne e senza passi di compilazione. Si modifica con un editor di testo, oppure con `Manutenzione.html`.

## Manutenzione.html

Ambiente pensato per lavorare su un file grande senza perdersi. Si lavora su una copia in memoria: nulla cambia su disco finché non si preme «Salva», e al primo salvataggio la versione precedente resta in `…bak.html` nella stessa cartella.

| Comando | Che cosa fa |
|---|---|
| Ctrl + S | salva il file |
| Ctrl + P | vai a una funzione o a una sezione scrivendone il nome |
| F12 o Ctrl + clic | vai alla definizione del nome sotto il cursore |
| Maiusc + F12 | cerca dove è usato il nome sotto il cursore |
| Alt + ← | torna alla posizione precedente |
| Ctrl + Maiusc + F | cerca in tutto il file |
| Ctrl + F, Ctrl + G | cerca nella sezione aperta, risultato successivo |
| Ctrl + / | commenta o toglie il commento alle righe scelte |
| Ctrl + Invio | aggiorna l'anteprima |

Ha inoltre: l'anteprima della pagina modificata, la scheda **Prove** che esegue le prove di regressione nel browser, il controllo dei **numeri di versione** (che devono coincidere in tutti i punti del file e in `versione.json`), il confronto con la versione pubblicata e la preparazione del testo per la pull request.

## Numerazione delle versioni

Ogni modifica pubblicata alza la versione. Il numero compare in tre punti di `Calcoli_elettrici.html` — la costante `APP_VER`, il piè di pagina e l'etichetta in alto — e va allineato in `versione.json` insieme alla data e alle novità. Lo stesso vale per `Gestione_curve.html` (`ED_VER`) e `Manutenzione.html` (`IDE_VER`).

## Come si pubblica una modifica

1. Nuovo ramo dal ramo `main`.
2. Modifica, con le prove che girano: `python3 prove/prova.py Calcoli_elettrici.html --excel`.
3. Se le differenze sono volute, riscrittura del riferimento con `--aggiorna --excel` nello stesso ramo.
4. Numeri di versione alzati nei tre punti e `versione.json` allineato.
5. Pull request con la descrizione di che cosa cambia, che cosa è stato verificato e che cosa no.
6. Unione nel ramo `main`: da quel momento il pulsante «cerca aggiornamenti» delle copie in giro segnala la versione nuova.

Vedi anche [Prove e verifiche](Prove-e-verifiche).

## Criteri seguiti nel programma

- **Un file solo, offline.** Niente librerie esterne, niente chiamate di rete salvo la ricerca degli aggiornamenti quando la si chiede.
- **Niente dati fuori dalla pagina.** Tutto il calcolo avviene nel browser.
- **Compatibilità all'indietro.** I file salvati con le versioni precedenti si devono riaprire; quando un dato cambia significato, all'apertura compare un avviso.
- **Formule visibili.** Ogni risultato deve essere rintracciabile: nel PDF con la formula e il riferimento di norma, nell'Excel con il passaggio di calcolo.
- **Ogni modifica provata.** Nessuna versione viene pubblicata senza il confronto con il riferimento.
