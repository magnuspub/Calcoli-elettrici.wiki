# Formule e norme

Tutte le formule usate dal programma, con il riferimento di norma. Sono le stesse riportate nella pagina **Norme e formule** del programma, tra le schede in alto.

## Impedenze (riferite al punto di guasto)

**Rete.** Z_N = c_Q·U_nQ²/S″kQ, con S″kQ = √3·U_nQ·I″kQ, riportata al guasto con Z_Nt = Z_N/t_r² e t_r = U_prim/U_second (Formula 25). X_Q = Z_Q/√(1+(R/X)²), R_Q = (R/X)·X_Q. Il fattore c_Q è quello del livello di tensione della rete (IEC 60909-0, 6.7): c max per le massime e c min per le minime, coerente con la I″kQ minima del distributore; di tabella 1,10 e 1,00 oltre 1 kV, 1,05 e 0,95 fino a 1000 V, e si può cambiare nel modulo Cortocircuito. Senza trasformatore (fornitura diretta): Z_N = c·U_n²/S″kQ.

**Trasformatore.** Z_T = (u_kr/100)·U²_rTLV/S_rT · R_T = P_cu·U²_rTLV/S²_rT · X_T = √(Z_T² − R_T²). Correzione K_T = 0,95·c_max/(1 + 0,6·x_T), con x_T = X_T·S_rT/U²_rTLV e c_max del livello collegato al lato bassa tensione del trasformatore (quello scelto per quel livello): attiva per le massime, K_T = 1 per le minime (IEC 60909-0, 6.3.3, 7.1.2 e 7.1.3). **Trasformatori in serie:** ogni trasformatore è calcolato al suo secondario, con il c max del livello che alimenta; un'impedenza che sta a monte di più trasformatori in serie è riportata al punto di guasto dividendola per il prodotto dei (rapporti di targa)² dei trasformatori interposti, Z′ = Z/(t_r1²·t_r2²·…); nel punto la sorgente equivalente è c·U_n/√3 con la tensione nominale del suo livello.

**Cavi.** R = ρ(θ)·L/(n·S) e X = x·L/n, con ρ(θ) = ρ₂₀·[1 + α(θ − 20)]. Resistività a 20 °C: rame 1/54, alluminio 1/34 Ω·mm²/m (IEC TR 60909-2); coefficiente di temperatura 0,004/K (IEC 60909-0). Il cavo lato rete, le linee a monte dei trasformatori e il cavo a monte dedicato di ogni trasformatore sono riportati al lato BT con 1/t_r², usando il rapporto reale di targa.

**Parallelo.** Z̄_eq = (Σ 1/Z̄_i)⁻¹, somma complessa delle ammettenze. Con trasformatori in parallelo ogni ramo è «cavo a monte + trasformatore + cavo di ramo», poi i rami si combinano.

## Cortocircuito trifase (IEC 60909-0)

- I″k = c·U_n/(√3·|Z̄_k|), con Z̄_k = R_k + jX_k
- κ = 1,02 + 0,98·e^(−3R/X) · i_p = κ·√2·I″k
- I_b = I_k = I″k per la parte di rete (guasto lontano dal generatore); i motori aggiungono μ·q·I″kM a I_b e nulla a I_k a regime
- I_th = I″k·√(m + n), con m = [e^(4fT_k·ln(κ−1)) − 1]/[2fT_k·ln(κ−1)] e n = 1
- Fattore di tensione c (Tab. 1): BT c_max 1,05 e c_min 0,95; MT c_max 1,10 e c_min 1,00

**Picco in rete magliata** (rami in parallelo di impedenze diverse, IEC 60909-0:2026, 8.2)

- metodo **B**: i_p = 1,15·κ·√2·I″k, limitato a 1,8 (BT) e 2,0 (MT); il fattore 1,15 si applica solo se un ramo in parallelo ha R/X ≥ 0,3 (8.1.2 b)
- metodo **C**: frequenza equivalente f_c = 20 Hz — reattanze ×0,4, R/X = (R_c/X_c)·(f_c/f), poi κ_c dalla formula di κ
- rami in parallelo **uguali**: guasto alimentato da una sola parte, κ dalla formula con R/X nel punto, senza 1,15 e senza metodo (8.1); dentro un ramo i percorsi sono diversi e vale il metodo
- I_th: fattore m dal κ della formula nel punto, senza 1,15 (art. 14), anche nei punti di ramo

## Guasto bifase, fase-terra e monofase

**Bifase (L-L).** I″k2 = (√3/2)·I″k3 ≈ 0,866·I″k3 · i_p2 = 0,866·i_p3

**Fase-terra BT.** I″k1 = √3·c·U_n/|2·Z̄₁ + Z̄₀|

Z̄₀ = Z̄_0T + Σ_tratti (Z̄₁ + 3·Z̄_N), dove per ogni cavo R₀ = R + 3·R_N, con R_N dalla sezione del conduttore di ritorno (il neutro per il guasto fase-neutro, il PE per il guasto fase-PE), e X₀ = (X₀/X)·X. Con il ritorno a piena sezione e X₀/X = 4 si ha Z̄₀ = 4·Z̄₁ (IEC TR 60909-2, Formula 19).

Z̄_0T sono i rami dei trasformatori in parallelo, ciascuno con il suo cavo di ramo. Per il trasformatore: **Dyn** R₀ = R_T e X₀ ≈ 0,95·X_T · **Dzn** Z̄₀ ≈ 0,10·Z̄_T · **Yyn** ≈ 7·Z̄_T.

I guasti fase-neutro e fase-PE sono calcolati, ognuno con il suo conduttore, nei punti in cui tutti i cavi fino al centro stella ne hanno la sezione (ritorno nel conduttore, sistema TN); un ramo con il cavo senza quel conduttore non entra nella sequenza zero. Campo vuoto: sezione della CEI 64-8 (neutro: 524.2 e 524.3; PE: Tabella 54F di 543.1.2). **Fornitura trifase in bassa tensione:** I″k1 fase-neutro = c·U n/(√3·|Z̄_anello|), con Z̄_anello = anello della rete, c·U n/(√3·I″k1Q) con il suo R/X (CEI 0-21, 5.1.3: 6 kA, cos φ 0,7), più per ogni cavo (2·Z̄₁ + Z̄₀)/3, cioè fase e neutro; il fase-PE non si calcola (sistema TT). Con i motori Z̄₁ = Z̄₂ = rete ∥ motori nella corrente massima. Picco: i_p1 = κ·√2·I″k1, con lo stesso κ del guasto trifase nel punto.

**Monofase (fase-neutro, fornitura BT monofase).** I″k = c·U/Z̄_anello, con Z̄_anello = Z̄_sorgente + 2·Z̄_conduttore (fase e neutro di pari sezione), senza √3; Z_sorgente = c·U_nQ/I″kQ. i_p e I_th dalle stesse formule del trifase.

## Verifica quadro (IEC 61439-1, §9.3)

Caratteristiche minime dei quadri dello schema (5.3.4-5.3.6, 8.5.3, 8.6.1, 8.6.4, 9.3.2):

- sbarre: I_pk ≥ picco lasciato passare dai dispositivi che le proteggono, in serie il più basso; quello presunto se nessuno limita;
- sbarre: I_cw·√t_cw ≥ √(I²t) lasciata passare; senza protezione nota I_th·√T_k, con I_th = I″_k·√(m+1) e T_k fino a 3 s;
- generale: potere di interruzione ≥ I″_k; sezionatore: I_cw e I_cm sulle sollecitazioni da monte;
- taglia proposta: la più piccola I_cw normalizzata con I_cw ≥ minimo e n·I_cw ≥ picco minimo (n dalla tabella 7).

- Picco: i_p ≤ I_pk · Termica: I_th ≤ I_cw·√(t_cw/T_k)
- Scalatura della tenuta: I = I_cw·√(1/t), con I_cw riferita a 1 s e I²t costante
- Tenuta propria: I″k ≤ I_cw · condizionata con SCPD: I″k ≤ I_cc
- Fattore n (Tab. 7): I_pk = n·I, con n = 1,5 / 1,7 / 2,0 / 2,1 / 2,2 per cos φ = 0,7 / 0,5 / 0,3 / 0,25 / 0,2. Coerenza di targa: I_pk ≥ n·I_cw
- Energia passante: I²t = I²·t; verifica termica dei cavi K²S² ≥ I²t
- Grandezze collegate: I_pk = n·I_cc · I²t = I_cc²·t · I_cw = √(I²t/t_cw) = I_cc·√(t/t_cw)
- Esenzione (§10.11.2): I_cw o I_cc ≤ 10 kA, oppure SCPD con cut-off ≤ 17 kA di picco, più i casi dei circuiti ausiliari

## Sicurezza — guasto a terra MT (CEI EN 50522)

- Corrente verso terra: I_E = r·I_g · Tensione totale di terra: U_E = R_E·I_E = r·R_E·I_g
- Resistenza limite: R_E,max = 2·U_Tp/(r·I_g)
- Criteri (§5.4.2): **C1** impianto in sistema di terra globale · U_E ≤ U_Tp verifica diretta · **C2** U_E ≤ 2·U_Tp · **C3** U_E ≤ 4·U_Tp con misure M · **C4** altrimenti verificare U_T
- U_Tp(t_F) dalla curva tabellare CEI 99-3 (Fig. 8); limite permanente 80 V per t_F > 10 s

## Motori, magnetizzazione, fornitura BT

**Motori asincroni** (60909-0, §6 e §13). I″kM = c·U_n/(√3·Z_M), con Z_M = (1/(I_avv/I_r))·U²/S_rM. Corrente di interruzione I_bM = μ·q·I″kM, con μ da I″kM/I_rM e t_min, q dalla potenza per coppia polare. Picco i_pM = κ_M·√2·I″kM. Con più motori i contributi si sommano.

**Inserzione del trasformatore e spunto del motore.** I = k·I_n, con I_n = S/(√3·U) per il trasformatore e P/(√3·U·cos φ·η) per il motore; k da targa o da valori tipici per taglia. Corrente a vuoto I₀ = i₀%·I_n. Valori riferiti a un'altra tensione: I·(U/U_rif).

**CEI 0-21**, cortocircuito convenzionale al punto di consegna BT: 6 kA monofase (cos φ 0,7) · 10 kA trifase fino a 33 kW (0,5) · 15 kA trifase oltre 33 kW (0,3).

## Curve dei fusibili (dati di catalogo)

- Tempo di intervento per interpolazione lineare su assi logaritmici: ln t = ln t₁ + (ln t₂ − ln t₁)·(ln I − ln I₁)/(ln I₂ − ln I₁). Sotto il primo punto il fusibile non interviene in tempi utili; oltre l'ultimo il tempo è inferiore al minimo della curva.
- Picco lasciato passare: curva di limitazione in funzione di I″k, limitata al picco presunto i_p.
- Energia passante: I²t = I²·t dalla curva tempo-corrente, curva I²t di catalogo nella zona di limitazione; si assume il valore maggiore.
- Cavo protetto: K²S² ≥ I²t, con K = 115 (Cu/PVC), 143 (Cu/EPR-XLPE), 76 (Al/PVC), 94 (Al/EPR-XLPE), da verificare alla corrente massima e alla minima.
- Inserzione del trasformatore: inviluppo efficace indicativo I(t) = k·I_n/√2·e^(−t/τ).

## Linee: portata, sovraccarico e caduta di tensione

- Portata in aria (CEI-UNEL 35024/1): I_z = n·I_0·k_1·k_2, con I_0 dalle tabelle 1 e 2 a 30 °C, k_1 per la temperatura ambiente, k_2 per i circuiti raggruppati, n cavi in parallelo; alluminio × 0,78.
- Posa interrata (CEI-UNEL 35026): I_0 a 20 °C, 0,8 m e 1,5 K·m/W, con i fattori per temperatura del terreno, circuiti affiancati, profondità e resistività termica.
- Cavi di media tensione in gomma G7 (CEI-UNEL 35027): I_0 secondo posa, sezione e tensione di isolamento (da 3,6/6 a 18/30 kV), a 30 °C in aria e a 20 °C, 0,8 m e 1,5 K·m/W nel terreno, con i fattori per temperatura, profondità e resistività; i circuiti vicini sono compresi nella posa; alluminio × 0,78.
- Sovraccarico (CEI 64-8, 433.2): I_b ≤ I_n ≤ I_z e I_2 ≤ 1,45·I_z, con I_2 = 1,3·I_r per gli interruttori CEI EN 60947-2, 1,45·I_n per i modulari CEI EN 60898, 1,6·I_n per i fusibili gG da 16 A (1,9 sotto 16 A, 2,1 fino a 4 A).
- Caduta di tensione (CEI-UNEL 35023): ΔU = k·I_b·L·(R·cos φ + X·sen φ), k = 2 monofase e 1,73 trifase, R e X di tabella alla temperatura massima dell'isolante.
- Temperatura di lavoro stimata: θ ≈ θ_a + (θ_max − θ_a)·(I_b/I_z)². Con una θ massima di lavoro impostata la portata si riduce di √((θ − θ_a)/(θ_max − θ_a)) e R(θ) = R·(1 + α(θ − 20))/(1 + α(θ_max − 20)), α = 0,00393 rame e 0,00403 alluminio.
- Guasto minimo a fondo linea: intervento entro il tempo della tabella 41.1 della CEI 64-8 (0,4 s a 230 V verso terra) per i dispositivi fino a 63 A, entro 5 s oltre.

Il dettaglio è nella pagina [Coordinamento protezioni](Coordinamento-protezioni).

## Curve degli interruttori (dati di catalogo)

- Banda di intervento tra tempo minimo e massimo, per punti, riferita in catalogo alle regolazioni massime. Parte termica riportata alla regolazione scelta: I′ = I·I_r/I_r,max. Soglia magnetica scelta con la tolleranza di catalogo.
- Tempi per interpolazione log-log sulle due curve: il massimo vale per l'interruzione del guasto, il minimo per avviamenti e inserzioni. Potere di interruzione I_cu alla tensione di esercizio.
- Energia passante: curva I²t di catalogo oltre la soglia magnetica massima; nella zona termica, o dove la curva manca, I²t = I²·t_max. Picco lasciato passare dalla curva di limitazione, non oltre i_p.
- Sganciatori elettronici: bande calcolate dalle tolleranze dichiarate, diverse per Eaton LSI e ABB Ekip LSI (dettaglio in [Coordinamento protezioni](Coordinamento-protezioni)).

## Rischio da fulmine (CEI EN IEC 62305-2)

**Eventi pericolosi all'anno (All. A)**

- N_SG = k·N_G (k = 2 se non fornito)
- A_D = L·W + 2·(3H)·(L+W) + π·(3H)²
- N_D = N_SG·A_D·C_D·10⁻⁶
- N_M = (N_SG/k)·A_M·10⁻⁶, con A_M = 2·r_M·(L+W) + π·r_M² e r_M = 350/U_w
- N_L = N_SG·40·L_L·C_I·C_E·C_T·10⁻⁶
- N_I = (N_SG/k)·2·r_I·L_L·C_I·C_E·C_T·10⁻⁶, con r_I = 2000/U_w^1,8
- N_DJ = N_SG·A_DJ·C_DJ·C_T·10⁻⁶

**Probabilità di danno (All. B)**

- P_AT = P_LPS·P_am·r_t·P_TWS · P_AD = P_TWS·P_am·P_O·P_LPS
- P_B = P_S·P_LPS·r_f·r_p (P_S = 1 con LPS)
- P_C = 1 − Π(1 − P_SPD·C_LD) · P_M = 1 − Π(1 − P_SPD·(K_S1·K_S2·K_S3)²)
- P_U = P_am·P_EB·P_LD·P_TWS·C_LD·r_t · P_V = P_EB·P_LD·P_TWS·C_LD·r_f·r_p
- P_W = P_SPD·P_TWS·P_LD·C_LD · P_Z = P_SPD·P_TWS·C_LI
- P_P = t_z/8760 · P_e = t_e/8760

**Rischio R e frequenza F (art. 6–9)**

- R_X = N_X·P_X·L_X (Tabella 3)
- R_L1 = R_AT + R_AD + R_B1 + R_C1 + R_M1 + R_U + R_V1 + R_W1 + R_Z1
- R_L2 = R_B2 + R_C2 + R_M2 + R_V2 + R_W2 + R_Z2
- R = R_L1 + R_L2 ≤ R_T, per ciascuna zona
- F = F_C + F_M + F_W + F_Z ≤ F_T (Tabella 4), con F_C = N_D·P_C·P_e, F_M = N_M·P_M·P_e, F_W = (N_L + N_DJ)·P_W·P_e, F_Z = N_I·P_Z·P_e
- Ambiente (All. E): L_BT = L_B + L_E

## Avvertenza

Strumento di supporto al predimensionamento. Non sostituisce il calcolo di progetto né le verifiche di targa del costruttore del quadro. Verificare sempre i dati con le norme vigenti: IEC EN 60909-0, IEC EN 61439-1/-2, IEC 60947-1/-2, CEI 0-21 §5.1.3.
