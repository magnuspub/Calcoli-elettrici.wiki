# Prove e verifiche

Due cose diverse: le **prove di regressione**, che controllano che una versione nuova dia gli stessi risultati della precedente, e il **confronto con gli esempi della norma**, che controlla che quei risultati siano giusti.

## Prove di regressione

Stanno in `prove/` nel repository.

| File | Che cos'è |
|---|---|
| `casi/` | 118 casi campione nel formato di «Salva tutto» |
| `riferimento.json` | i risultati della versione di riferimento, più l'impronta della banca dati |
| `prova.py` | apre ogni caso nel programma, raccoglie i risultati e li confronta |
| `impronta.js` | che cosa viene raccolto da ogni modulo |
| `banca.js` | che cosa viene raccolto della banca dati |
| `genera_casi.py` | come sono stati costruiti i casi |
| `LEGGIMI.md` | la spiegazione completa |

I casi coprono tutti i moduli: 44 di cortocircuito, 11 di fusibili, 13 di interruttori, 13 di coordinamento delle protezioni BT, 20 di protezioni MT, 4 di verifica quadro, 5 di guasto a terra MT, 3 di relazioni rapide, 5 di rischio da fulmine. Diversi casi sono stati salvati con versioni vecchie, così riaprirli prova anche la compatibilità dei file.

### Che cosa viene confrontato

- **risultati**: i riquadri, le verifiche con il loro esito, le tabelle e le note mostrate a schermo, e i valori interni a dieci cifre (correnti, impedenze, curve, margini); per il cortocircuito anche le correnti massime e minime di ogni punto della catena;
- **esportazioni**: il contenuto dei fogli Excel (compreso il foglio «Punti») e del PDF; con `--excel` anche i fogli **ricalcolati da LibreOffice**, cioè le formule esportate rifatte da un altro programma;
- **aspetto**: legende e geometria dei grafici.

### Come si eseguono

```
python3 prove/prova.py                       confronto con il riferimento (circa 40 secondi)
python3 prove/prova.py --excel               anche il ricalcolo dei fogli Excel
python3 prove/prova.py altro.html            confronto di un altro file
python3 prove/prova.py --solo cc,pm          solo i casi il cui nome inizia così
python3 prove/prova.py --aggiorna --excel    riscrive il riferimento
```

Servono Python con Playwright e Chromium; per `--excel` anche LibreOffice e openpyxl. Le stesse prove si eseguono **senza Python** da `Manutenzione.html`, scheda «Prove»: i casi girano nel browser e vengono confrontati con `riferimento.json`; manca solo il ricalcolo con LibreOffice.

Una differenza non è per forza un errore: può essere una correzione voluta. In quel caso si controlla che le differenze siano solo quelle attese e si riscrive il riferimento nella stessa modifica che cambia il programma.

## Confronto con IEC TR 60909-4

Il rapporto tecnico IEC TR 60909-4 contiene esempi completi con i risultati attesi. Due sono riprodotti come casi di prova e confrontati valore per valore.

**Articolo 5 — rete BT 400 V**, due trasformatori con i rispettivi cavi di ramo e due linee a valle. Alle sbarre (F2) e a fine linea (F3) coincidono entro lo 0,05 %: resistenze e reattanze, I″k, i p con il metodo C, il fattore m e l'integrale di Joule, e dalla versione 0.1.25 anche I″k1 e i p1 del guasto fase-terra (34,98 e 70,82 kA alle sbarre, 4,83 e 7,21 kA a fine linea).

**Articolo 6 — rete MT 6 kV con motori asincroni**, due trasformatori 33/6,3 kV. Tutti i valori entro lo 0,2–0,3 %: I″k senza motori 14,78 contro 14,74 kA, con motori 19,55 contro 19,52 kA, I b 17,08 contro 17,04 kA, picco 37,11 contro 37,03 kA. Lo scarto viene dall'arrotondamento della tabella dell'esempio, le cui righe sommano X = 0,2569 Ω mentre la tabella stampa 0,2575.

### Che cosa non è confrontato

- Il punto F1 dell'esempio dell'art. 5 non è un punto della catena del programma.
- La componente continua i_DC non è calcolata.
- Gli esempi con generatori e gruppi di centrale: il programma non ha generatori.
- Il calcolo delle impedenze di linee e trasformatori dalla geometria: il programma parte dai dati di targa.

## Verifiche indipendenti

Oltre alle prove di regressione, a ogni modifica rilevante i risultati vengono ricalcolati da zero con programmi scritti a parte, che non condividono il codice con la pagina: il punto finale, ogni punto intermedio confrontato con l'impianto «troncato» a quel punto, il contributo dei motori e i fogli Excel riaperti con LibreOffice. È il controllo che un errore nel programma non venga confermato da sé stesso.
