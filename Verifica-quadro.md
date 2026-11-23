# Modulo Verifica cortocircuito quadri elettrici IEC 61439

Verifica della tenuta al cortocircuito di un quadro di bassa tensione, secondo **IEC EN 61439-1, §9.3**.

Con **Quadro derivato da** si sceglie da dove arrivano le correnti presunte: un interruttore o un fusibile dell'[Impianto](Impianto), un punto della sequenza, oppure a mano. Con un dispositivo, I″k, ip e Ith sono quelli della sua posizione e il cut-off è il picco che lascia passare. I campi lasciati vuoti seguono la scelta; un valore scritto a mano prevale. Le tenute di targa del quadro si inseriscono sempre a mano. Derivato da un **punto**, il quadro prende anche il picco condizionato dai dispositivi a monte di quel punto (vedi [Coordinamento](Coordinamento-protezioni)); con i trasformatori in parallelo basta scegliere il punto «Parallelo dei trasformatori».

## Le verifiche

| Verifica | Criterio |
|---|---|
| Picco (sforzo elettrodinamico) | i p ≤ I pk |
| Termica | I th ≤ I cw·√(t cw/T k) |
| Tenuta propria | I″k ≤ I cw |
| Tenuta condizionata con SCPD | I″k ≤ I cc |

La tenuta di breve durata si scala a durate diverse mantenendo costante l'energia: I = I cw·√(1/t), con I cw riferita a 1 s.

Il modulo controlla anche la **coerenza dei dati di targa**: I pk ≥ n·I cw, con n dalla Tabella 7.

## Quando la verifica non serve

Secondo §10.11.2 la verifica di tenuta al cortocircuito non è richiesta quando:

- la tenuta dichiarata del quadro (I cw oppure I cc) non supera **10 kA efficaci**; oppure
- a monte c'è un dispositivo limitatore (SCPD) la cui corrente di picco lasciata passare alla corrente presunta è **≤ 17 kA**.

Restano i casi particolari dei circuiti ausiliari previsti dalla norma. Il modulo segnala quando ricade in una di queste condizioni.

## Il fattore n

Dove non si conosce il rapporto R/X reale, il picco si ricava dal fattore n della prova: I pk = n·I, con n = 1,5 / 1,7 / 2,0 / 2,1 / 2,2 per cos φ = 0,7 / 0,5 / 0,3 / 0,25 / 0,2. Una tabella a scomparsa riporta i valori della norma.

Per le conversioni tra I cc, I cw, I pk e I²t fuori da questa verifica c'è il modulo [Relazioni rapide](Relazioni-rapide).

## Esportazioni

**↧ PDF** con i dati, l'esito di ogni verifica e la spiegazione dei criteri; **↧ Excel** con le formule.
