# Modulo Relazioni tra grandezze di corrente

Conversioni tra le grandezze del cortocircuito, senza rifare il calcolo di rete. Serve quando si ha un dato — dal distributore, da una relazione, da una targa — e ne occorre un altro.

In ogni sezione si sceglie quale grandezza ricavare e si scrivono le altre.

## Icc, Icw, Ipk, I²t

Le quattro grandezze legate tra loro: si scrive il valore che si conosce in uno qualsiasi dei campi e gli altri si ricalcolano.

- I cc è la corrente efficace che dura per il tempo t;
- I cw è la tenuta termicamente equivalente riferita alla durata t cw (con t = t cw i due valori coincidono);
- cambiando una durata, I cc resta ferma e si aggiorna il resto.

I pk = n·I cc · I²t = I cc²·t · I cw = √(I²t/t cw) = I cc·√(t/t cw)

## Picco da R/X

Lega il picco i p alla corrente efficace I″k con κ = 1,02 + 0,98·e^(−3R/X), nei due versi. Serve il rapporto R/X nel punto considerato. Utile quando I″k arriva dal distributore o da un'altra verifica.

## Picco dal fattore n

Lega I pk alla corrente efficace con il fattore n della prova dei quadri (IEC 61439-1), quando non si conosce il R/X reale: n e cos φ sono scelti in automatico in base al valore efficace. È più conservativo del calcolo con R/X. Nel verso inverso, se I pk cade in un salto di banda il risultato è indicativo.

## Tenuta a durate diverse

Converte la tenuta di breve durata del quadro (I cw, riferita a 1 s) tra durate diverse mantenendo costante l'energia: I = I cw·√(1/t). Serve per confrontarla con un tempo di guasto reale t ≠ 1 s: più lungo, corrente ammessa minore.

## Energia passante

Calcola I²t da corrente e tempo, o ricava una delle due dall'energia. Utile per la verifica termica dei cavi (K²S² ≥ I²t) e per il confronto con l'I²t di targa di fusibili e interruttori limitatori.

## Esportazioni

**↧ PDF** e **↧ Excel** con i valori e le formule usate.
