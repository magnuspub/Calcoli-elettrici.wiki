# Modulo Verifica guasto a terra MT

Visibile solo con fornitura in media tensione. Corrente di guasto a terra e tempo di eliminazione, lasciati vuoti, sono quelli comunicati dal distributore nel modulo [Protezioni MT](Protezioni-MT); un valore scritto a mano prevale.

Verifica dell'impianto di terra lato media tensione. Il quadro normativo è diverso da quello del cortocircuito IEC 60909: qui il criterio è la **sicurezza delle persone**, non la tenuta dei componenti.

Riferimenti: **CEI 0-16** e **CEI EN 50522**; tensioni di contatto ammissibili dalla **CEI 99-3**.

## I dati

| Campo | Che cos'è |
|---|---|
| I g | Corrente di guasto a terra della rete, comunicata dal distributore |
| t F | Durata del guasto, dalla protezione di rete |
| r | Fattore di riduzione (schermi dei cavi, funi di guardia) |
| R E | Resistenza dell'impianto di terra, da misura o da progetto |

## Che cosa calcola

- Corrente verso terra: **I E = r·I g**
- Tensione totale di terra: **U E = R E·I E = r·R E·I g**
- Resistenza limite: **R E,max = 2·U Tp/(r·I g)** — il valore di R E da non superare

La tensione di contatto ammissibile **U Tp** si ricava dalla curva tabellare della CEI 99-3 (Fig. 8) in funzione della durata del guasto; oltre 10 s vale il limite permanente di 80 V.

## I criteri di verifica (§5.4.2)

| Criterio | Condizione |
|---|---|
| C1 | L'impianto fa parte di un **sistema di terra globale**: verifica assolta |
| — | U E ≤ U Tp: verifica diretta |
| C2 | U E ≤ 2·U Tp |
| C3 | U E ≤ 4·U Tp, con le misure M previste dalla norma |
| C4 | Negli altri casi occorre verificare la tensione di contatto U T con misure in campo |

Il modulo indica quale criterio è soddisfatto e, quando serve, che cosa resta da fare.

## Esportazioni

**↧ PDF** con dati, calcolo, criterio applicato ed esito; **↧ Excel** con le formule.
