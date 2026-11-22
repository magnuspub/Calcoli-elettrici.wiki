# Modulo Progettazione protezioni MT

Visibile solo con fornitura in media tensione (sorgente dell'[Impianto](Impianto) oltre 1000 V).

Curve di intervento dei relè di massima corrente sul lato media tensione, per la taratura e la verifica della selettività con il distributore.

Riferimenti: **CEI 0-16** e **IEC 60255-151**.

## Che cosa contiene

- Protezioni di **fase (50/51)** e di **terra (51N, 67N)**, con più protezioni in cascata per verificare la selettività tra loro.
- **Curve** a tempo indipendente (DT) e a tempo dipendente: IEC normalmente inversa, molto inversa, estremamente inversa, a tempo lungo e corto; ANSI; curve RI e RD.
- **Curva limite del distributore**, compresa la soglia I> a tempo dipendente quando richiesta.
- **Interruttori BT** riportati alla tensione MT, per la selettività tra protezione generale MT e interruttore generale BT.
- **Corrente di inserzione** complessiva dei trasformatori e **tenuta al cortocircuito** del trasformatore, da confrontare con le curve.

## Dati e tarature del distributore

- **Tensione della rete MT**: lasciata vuota segue la sorgente dell'impianto. Tutte le curve dei grafici (trasformatori, fusibili, interruttori) sono riportate a questa tensione.
- **Limiti delle soglie** di fase e di terra, **tarature 67N** richieste (U0 in volt primari, I0, settore, tempo) e **tempo di eliminazione del guasto a terra**.
- **Importazione del report «Tarature Impianti»** in PDF del distributore: compila questi dati leggendo solo i valori tecnici. La stessa importazione compila anche la sorgente nel modulo [Impianto](Impianto): tensione, I″k massima e minima.

## Direzionale di terra 67N

Un **diagramma vettoriale** mostra i settori di intervento: U0 in alto a 0°, angolo di ritardo di I0 crescente in senso orario, raggio in scala logaritmica. Le tarature richieste dal distributore sono tratteggiate, le soglie delle protezioni a tinta. Accanto, una **barra delle tensioni** riporta il consenso U0 in volt primari. Le verifiche confrontano ogni soglia con la taratura richiesta e controllano il guasto esterno (contributo capacitivo dell'utente a 270°) e quello interno.

## Che cosa si sovrappone

Il **cavo tra il secondario del trasformatore e le sbarre** è verificato con la protezione MT più rapida: I²·t al guasto sulle sbarre BT (massimo e minimo, riportati al primario), riportato al secondario e confrontato con K²S².

Con le levette si scelgono i trasformatori (inserzione e tenuta, sommate) e i fusibili e gli interruttori dell'impianto da riportare nei grafici.

## Importazione delle tarature

Il pulsante **⭳ importa le tarature dal file del relè (NA016)** legge il file prodotto dal relè e riempie le soglie e i tempi delle protezioni, così si verifica la taratura effettivamente in campo invece di ribatterla a mano.

## Sotto-moduli

Alcune sezioni sono a scomparsa, per tenere la pagina leggibile; si aprono con un clic sul titolo:

- **Rete e limiti comunicati dal distributore** — i dati della lettera del distributore, con il pulsante dei valori minimi della CEI 0-16 sempre a vista;
- **Correnti di riferimento sul lato MT** — correnti nominali e di inserzione riportate in MT, con il tasto per copiarle;
- **Opzioni dei grafici e delle verifiche** — che cosa mostrare sul grafico, fasce di tolleranza, limiti.

## Verifiche

- Selettività tra le protezioni in cascata e con la curva limite del distributore, anche con le **fasce di tolleranza**.
- Nessun intervento all'inserzione dei trasformatori.
- Tenuta al cortocircuito del trasformatore entro la curva di protezione.
- Coordinamento con l'interruttore generale BT.

## Esportazioni

**↧ PDF** con le curve e l'esito delle verifiche; **↧ Excel** con i punti delle curve e le formule.
