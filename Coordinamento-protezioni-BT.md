# Modulo Coordinamento protezioni BT

Mette sugli stessi grafici i fusibili e gli interruttori scelti nel modulo [Impianto](Impianto) e ne fa le verifiche. Sostituisce i due moduli «Curve dei fusibili» e «Curve degli interruttori» delle versioni fino alla 0.1.x.

Riferimenti: **IEC 60269** e **IEC 60282-1** (fusibili), **IEC 60947-2** e **EN 60898** (interruttori), **IEC 60364-4-41** e **4-43** (interruzione automatica e protezione dei cavi).

## I cataloghi

- **Fusibili BT**: cilindrici serie C, serie D e D0, a coltello NH, nelle curve gG, aM, gTr, aR, gR. **Fusibili MT**: Italweber serie FMT, back-up, da 7,2 a 36 kV.
- **Interruttori BT**: modulari, scatolati e aperti di catalogo, con sganciatori termomagnetici ed elettronici (banda LSI calcolata dalle regolazioni).

Gli elenchi si aggiornano con [Gestione curve](Gestione-curve-e-banca-dati).

## I grafici

Tre grafici, con tutti i dispositivi insieme:

- **tempo-corrente**, con le bande degli interruttori e le curve dei fusibili;
- **limitazione**, cioè il picco lasciato passare;
- **energia specifica passante I²t**.

Tutto è riportato alla **stessa tensione**, quella del primo interruttore (o del primo fusibile, se non ci sono interruttori): un fusibile MT sul punto di consegna compare con le correnti riportate alla bassa tensione. Due levette accendono o spengono le due famiglie. Il doppio clic apre un grafico in una finestra a parte.

## Le verifiche, per ogni dispositivo

- **Potere di interruzione** rispetto alla I″k della sua posizione.
- **Tempo di intervento** alla corrente massima e alla minima, e confronto con il tempo massimo di interruzione.
- **Picco lasciato passare** e soglia dei 17 kA dell'esenzione IEC 61439.
- **Cavo protetto**: K²S² ≥ I²t. Il cavo è il tratto che parte dalla posizione del dispositivo; K viene da materiale e isolante (115 Cu/PVC, 143 Cu/EPR-XLPE, 76 Al/PVC, 94 Al/EPR-XLPE).
- **Cavo al secondario del trasformatore** (tra il secondario e le sbarre), per i dispositivi a monte del trasformatore: guasto sulle sbarre trifase massimo e minimo e, se è compilato il conduttore N/PE, fase-terra minimo (con Yyn e Dzn anche bifase minimo); corrente riportata al primario per leggere il tempo sulla curva, energia riportata al secondario (× rapporto al quadrato) e confrontata con K²S². Se il dispositivo non interviene, il cavo è segnalato come non protetto.
- **Avviamento dei motori**: il dispositivo non deve intervenire durante lo spunto, riportato alla sua tensione.
- **Inserzione del trasformatore**, per i dispositivi ai suoi capi: margine rispetto all'inviluppo I(t) = k·In/√2·e^(−t/τ).
- **Protezione del trasformatore** da parte dell'interruttore: sovraccarico e tenuta termica per 2 s.

## Come il dispositivo a monte vede il guasto in bassa tensione

La corrente nella fase MT più carica, rispetto a quella del cavo riportata con il rapporto di targa, dipende dal tipo di guasto e dal gruppo del trasformatore:

| Guasto sulle sbarre BT | Dyn | Yyn, Dzn |
|---|---|---|
| Trifase | 1 | 1 |
| Bifase | 2/√3 (quanto il trifase) | 1 |
| Fase-terra | 1/√3 | 2/3 |

Per questo il guasto fase-terra è spesso il più gravoso: il cavo porta tutta la corrente, il dispositivo a monte ne vede una parte e interviene più tardi. Lo stesso criterio sceglie il «guasto minimo BT riportato al primario» copiato in [Protezioni MT](Protezioni-MT).

## Mostrare o nascondere le curve

Le levette «mostra i fusibili nei grafici» e «mostra gli interruttori nei grafici» tolgono solo le curve dai grafici: risultati e verifiche restano. Per escludere i dispositivi dai calcoli si usa «includi» nelle schede Fusibili e Interruttori del modulo [Impianto](Impianto).

## Scelta e regolazione accanto alle curve

I dispositivi si **aggiungono** nel modulo [Impianto](Impianto), con un nome e la posizione. **Il tipo e le regolazioni si scelgono qui**, in un riquadro per dispositivo accanto al grafico tempo-corrente (sotto, sugli schermi stretti): famiglia e taglia per i fusibili; serie, esecuzione, taglia e regolazioni (Ir, tr, curva, Isd, tsd, I²t, Ii) per gli interruttori. Le curve si aggiornano a ogni scelta. Ogni riquadro si può chiudere.

Spunto del motore, inserzione del trasformatore e tempo massimo di interruzione si scelgono **una volta sola** e valgono per tutti i dispositivi.

## Tratteggi delle curve

| Curva | Tratto |
|---|---|
| Dispositivi | linea continua (a tratti per distinguerne un secondo) |
| Trasformatore: inserzione, tenuta e sovraccarico, In | linea-punto |
| Avviamento del motore | punti |
| Corrente di guasto massima / minima | tratti / punti |
| Limiti: K²S² del cavo, limiti del distributore | tratti lunghi |

Gli stessi tratteggi valgono nei grafici di Protezioni MT.

## Limiti

- La sequenza ha un solo ramo: due dispositivi nello stesso punto proteggono lo stesso tratto.
- Un dispositivo senza cavo a valle non ha la verifica del cavo.
- Il cavo al secondario è verificato solo con un trasformatore singolo; con più trasformatori in parallelo la verifica non compare.
- Le curve sono quelle medie o di banda dei cataloghi: va considerata la tolleranza.
