# Byttepakker — generert

*Generert 01.01.2027 kl. 21:20 UTC av `scripts/bytter.py` fra `fpl-data`. **Rør ikke fila for hånd.** Horisont GW20–24. Bytter vurderes i GW20 og GW21. Maks minuspoeng per runde: 0.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–18 summerer til sesongtotalene for 637 spillere, 19 felt; 58 spillere på lag som har spilt i GW19 er kontrollert mot grunnlaget pluss live-fila
- ✅ Speilet hentet 01.01.2027 20:20 UTC, 1.0 t gammelt ved kjøring
- ✅ Bytteregler i API-et stemmer med 05 og skriptet: maks 3 per klubb, maks 5 frikjøp, halve prisstigningen ved salg, tropp på 15
- ✅ Bank regnet fra 22 overganger stemmer med historikken i alle 19 runder
- ✅ Frikjøp til GW20: 1. Kostnaden i hver runde stemmer med historikken
- ⚠️ 22 spillere på lag som har spilt i GW19 avviker fra grunnlaget pluss live-fila — runden er ikke ferdig, og bootstrap og live-fila hentes hver for seg. Brukes ikke i modellen: Johnson minutes: sesong 533, runder 538; Pickford minutes: sesong 1631, runder 1636; Pickford bps: sesong 269, runder 270

**Frikjøp, runde for runde:** GW1: første runde → 1 · GW2: 1 frikjøp, 0 brukt → 2 · GW3: 2 frikjøp, 0 brukt → 3 · GW4: 3 frikjøp, 2 brukt → 2 · GW5: 2 frikjøp, 0 brukt → 3 · GW6: 3 frikjøp, 1 brukt → 3 · GW7: 3 frikjøp, 3 brukt → 1 · GW8: 1 frikjøp, 0 brukt → 2 · GW9: 2 frikjøp, 2 brukt → 1 · GW10: 1 frikjøp, 0 brukt → 2 · GW11: 2 frikjøp, 2 brukt → 1 · GW12: wildcard, sparte overlever, ingen +1 i chiprunden (05) → 1 · GW13: 1 frikjøp, 0 brukt → 2 · GW14: 2 frikjøp, 0 brukt → 3 · GW15: 3 frikjøp, 3 brukt → 1 · GW16: 1 frikjøp, 1 brukt → 1 · GW17: 1 frikjøp, 0 brukt → 2 · GW18: freehit, sparte overlever, ingen +1 i chiprunden (05) → 2 · GW19: 2 frikjøp, 2 brukt → 1

## Chips

Brukt i settet: ingen. Igjen: **Wildcard, Free Hit, Bench Boost, Triple Captain**.

## Troppen inn i GW20

Bank **£0.2m**, frikjøp **1**. Salgspris etter regelen i `05`.

| Spiller | Lag | Pos | Nå | Kjøpt | Salgspris | Sum GW20–24 | Robust | P(spiller) GW20 | Eid |
|---|---|---|---|---|---|---|---|---|---|
| Trafford | LEE | GKP | £5.3m | £5.1m | £5.2m | 15.76 | 15.75 | 0.91 | 12.3 % |
| Tzolakis | HUL | GKP | £4.8m | £4.7m | £4.7m | 15.68 | 15.68 | 0.91 | 15.5 % |
| De Cuyper | BHA | DEF | £5.9m | £5.5m | £5.7m | 19.28 | 17.79 | 0.91 | 57.4 % |
| Silva | BOU | DEF | £5.3m | £5.1m | £5.2m | 19.22 | 18.32 | 0.91 | 8.5 % |
| Muharemović | LEE | DEF | £5.6m | £5.4m | £5.5m | 16.93 | 16.58 | 0.91 | 18.1 % |
| Thomas (COV) | COV | DEF | £3.9m | £4.0m | £3.9m | 16.28 | 15.99 | 0.91 | 5.7 % |
| Justin | LEE | DEF | £4.6m | £4.5m | £4.5m | 15.79 | 15.17 | 0.91 | 4.0 % |
| Gibbs-White | NFO | MID | £7.9m | £7.8m | £7.8m | 24.83 | 24.34 | 0.91 | 12.8 % |
| Groß | BHA | MID | £6.4m | £6.1m | £6.2m | 22.50 | 21.33 | 0.91 | 49.5 % |
| Ødegaard | ARS | MID | £6.9m | £6.9m | £6.9m | 20.69 | 19.33 | 0.91 | 22.9 % |
| Barnes | NEW | MID | £6.8m | £6.4m | £6.6m | 19.89 | 18.75 | 0.91 | 31.3 % |
| Rudoni | COV | MID | £5.0m | £5.1m | £5.0m | 19.02 | 18.16 | 0.91 | 3.3 % |
| Haaland | MCI | FWD | £15.9m | £15.5m | £15.7m | 26.62 | 25.76 | 0.91 | 78.9 % |
| Isak | LIV | FWD | £9.0m | £9.4m | £9.0m | 24.20 | 22.86 | 0.91 | 17.4 % |
| João Pedro | CHE | FWD | £7.8m | £7.8m | £7.8m | 16.31 | 14.76 | 0.91 | 41.1 % |

## Spar — ingen bytter

Lagets forventede poeng: **280.73** over horisonten (robust 268.87). Per runde: GW20 56.45, GW21 58.47, GW22 54.37, GW23 55.40, GW24 56.04.

GW20: elleveren 47.07 + kapteinsledd 6.12 (Gibbs-White, vise Haaland) + innbytterledd 3.26. Benk: Trafford, Muharemović, João Pedro, Justin.

## Beste planer (25514 lovlige av 55511 vurderte)

Endring = forventede poeng mot å spare, over hele horisonten, etter minuspoeng.

| Plan | Minus | Endring GW20–24 | Robust endring | Endring GW20 | Bank etter GW20 | Bank etter GW21 | Klubber med 3 |
|---|---|---|---|---|---|---|---|
| GW21: João Pedro → Calvert-Lewin, Justin → Van Hecke | 0 | **+5.09** | +4.02 | +0.00 | £0.2m | £0.8m | LEE |
| GW21: João Pedro → Calvert-Lewin, Justin → Branthwaite | 0 | **+5.02** | +4.25 | +0.00 | £0.2m | £0.4m | LEE |
| GW20: Muharemović → Van Hecke · GW21: João Pedro → Calvert-Lewin | 0 | **+4.95** | +3.45 | +0.24 | £0.6m | £1.8m | LEE |
| GW20: Muharemović → Branthwaite · GW21: João Pedro → Calvert-Lewin | 0 | **+4.94** | +3.98 | +0.41 | £0.2m | £1.4m | LEE |
| GW20: João Pedro → Thiago · GW21: Muharemović → Van Hecke | 0 | **+4.82** | +4.43 | +0.26 | £0.0m | £0.4m | — |
| GW20: Muharemović → Van Hecke · GW21: João Pedro → Thiago | 0 | **+4.80** | +4.27 | +0.24 | £0.6m | £0.4m | — |
| GW20: Muharemović → Branthwaite · GW21: João Pedro → Thiago | 0 | **+4.80** | +4.80 | +0.41 | £0.2m | £0.0m | — |
| GW21: João Pedro → Calvert-Lewin, Justin → Hall | 0 | **+4.79** | +4.25 | +0.00 | £0.2m | £0.6m | LEE |
| GW20: João Pedro → Thiago · GW21: Ødegaard → Szoboszlai | 0 | **+4.78** | +5.24 | +0.26 | £0.0m | £0.0m | LEE |
| GW21: João Pedro → Calvert-Lewin, Muharemović → Van Hecke | 0 | **+4.71** | +3.33 | +0.00 | £0.2m | £1.8m | LEE |
| GW21: João Pedro → Calvert-Lewin, Muharemović → Hill | 0 | **+4.69** | +3.82 | +0.00 | £0.2m | £0.9m | LEE |
| GW20: João Pedro → Thiago · GW21: Muharemović → Branthwaite | 0 | **+4.65** | +4.69 | +0.26 | £0.0m | £0.0m | — |
| GW21: João Pedro → Calvert-Lewin, Justin → Vuskovic | 0 | **+4.57** | +3.87 | +0.00 | £0.2m | £0.2m | BHA, LEE |
| GW21: João Pedro → Calvert-Lewin, Justin → Mukiele | 0 | **+4.57** | +3.68 | +0.00 | £0.2m | £0.6m | LEE |
| GW21: João Pedro → Thiago, Muharemović → Van Hecke | 0 | **+4.57** | +4.15 | +0.00 | £0.2m | £0.4m | — |

## Wildcard i GW20

Beste tropp innenfor £99.9m (bank + salgspriser), funnet med lokalsøk på elleveren og kapteinen, deretter regnet med innbytterledd som planene over.

| | Forventet GW20–24 | Robust | Mot å spare | Mot beste plan |
|---|---|---|---|---|
| Wildcard | **290.72** | 275.86 | +10.00 | **+4.90** |
| Beste plan | 285.82 | 272.89 | +5.09 | — |
| Spar | 280.73 | 268.87 | — | — |

Per runde mot beste plan: GW20 +2.44, GW21 -0.24, GW22 +0.96, GW23 +0.77, GW24 +0.97.

Ut (7): Trafford, Muharemović, Barnes, Ødegaard, João Pedro, Justin, Rudoni. Inn (7): Forster £3.9m, Van Hecke £5.1m, O'Shea £3.8m, B.Fernandes £11.8m, McGinn £5.3m, Gomez (BHA) £5.1m, Calvert-Lewin £6.6m.

- Klubber etter: BHA 3 · BOU 2 · AVL 1 · COV 1 · HUL 1 · IPS 1 · LEE 1 · LIV 1 · MCI 1 · MUN 1 · NFO 1 · TOT 1
- Keeper- og forsvarsbudsjett (nåpris): £35.4m → £32.7m
- Bank etter: £0.1m
- Wildcardet beholder frikjøpene (`05`), planene bruker dem. Gevinsten over beste plan er det chipen kjøper i denne horisonten; det samme wildcardet senere kan være verdt mer eller mindre. Søket er ikke garantert optimalt.

## Beste plan som selger hver spiller

Svarer på «bør X selges?»: den beste lovlige planen der spilleren går ut, mot å spare.

| Plan | Minus | Endring GW20–24 | Robust endring | Endring GW20 | Bank etter GW20 | Bank etter GW21 | Klubber med 3 |
|---|---|---|---|---|---|---|---|
| **Trafford ut:** GW20: João Pedro → Thiago · GW21: Trafford → Verbruggen | 0 | **+4.10** | +4.26 | +0.26 | £0.0m | £0.2m | BHA |
| **Tzolakis ut:** GW20: João Pedro → Thiago · GW21: Tzolakis → Kinsky | 0 | **+4.19** | +4.40 | +0.26 | £0.0m | £0.2m | LEE |
| **De Cuyper ut:** GW20: De Cuyper → Branthwaite · GW21: João Pedro → Thiago | 0 | **+2.52** | +3.50 | -0.22 | £0.4m | £0.2m | LEE |
| **Silva ut:** GW20: Silva → Van Hecke · GW21: João Pedro → Thiago | 0 | **+2.57** | +2.54 | +0.18 | £0.3m | £0.1m | LEE |
| **Muharemović ut:** GW20: Muharemović → Van Hecke · GW21: João Pedro → Calvert-Lewin | 0 | **+4.95** | +3.45 | +0.24 | £0.6m | £1.8m | LEE |
| **Thomas (COV) ut:** GW20: João Pedro → Thiago · GW21: Thomas (COV) → O'Shea | 0 | **+3.97** | +4.13 | +0.26 | £0.0m | £0.1m | LEE |
| **Justin ut:** GW21: João Pedro → Calvert-Lewin, Justin → Van Hecke | 0 | **+5.09** | +4.02 | +0.00 | £0.2m | £0.8m | LEE |
| **Gibbs-White ut:** GW20: João Pedro → Thiago · GW21: Gibbs-White → Mbeumo | 0 | **+1.70** | +0.92 | +0.26 | £0.0m | £0.3m | LEE |
| **Groß ut:** GW20: João Pedro → Thiago · GW21: Groß → Gomez (BHA) | 0 | **+1.52** | +1.90 | +0.26 | £0.0m | £1.1m | LEE |
| **Ødegaard ut:** GW20: João Pedro → Thiago · GW21: Ødegaard → Szoboszlai | 0 | **+4.78** | +5.24 | +0.26 | £0.0m | £0.0m | LEE |
| **Barnes ut:** GW20: João Pedro → N.Jackson · GW21: Barnes → Szoboszlai | 0 | **+4.31** | +3.52 | +0.44 | £1.0m | £0.7m | LEE |
| **Rudoni ut:** GW20: João Pedro → Barry · GW21: Rudoni → Szoboszlai | 0 | **+4.05** | +3.94 | +0.42 | £2.4m | £0.5m | LEE |
| **Haaland ut:** GW21: Rudoni → B.Fernandes, Haaland → Thiago | 0 | **+2.77** | +0.89 | +0.00 | £0.2m | £1.1m | LEE |
| **Isak ut:** GW20: João Pedro → N.Jackson · GW21: Isak → Thiago | 0 | **+1.85** | +1.48 | +0.44 | £1.0m | £2.0m | LEE |
| **João Pedro ut:** GW21: João Pedro → Calvert-Lewin, Justin → Van Hecke | 0 | **+5.09** | +4.02 | +0.00 | £0.2m | £0.8m | LEE |

## Anti-drift for de tre beste planene

**GW21: João Pedro → Calvert-Lewin, Justin → Van Hecke**

- Klubber etter: LEE 3 · BHA 2 · COV 2 · ARS 1 · BOU 1 · HUL 1 · LIV 1 · MCI 1 · NEW 1 · NFO 1 · TOT 1
- Keeper- og forsvarsbudsjett (nåpris): £35.4m → £35.9m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £0.2m → £0.2m etter GW20 → £0.8m etter GW21
- Endring per runde: GW20 +0.00, GW21 +0.49, GW22 +1.66, GW23 +1.35, GW24 +1.59

**GW21: João Pedro → Calvert-Lewin, Justin → Branthwaite**

- Klubber etter: LEE 3 · BHA 2 · COV 2 · ARS 1 · BOU 1 · EVE 1 · HUL 1 · LIV 1 · MCI 1 · NEW 1 · NFO 1
- Keeper- og forsvarsbudsjett (nåpris): £35.4m → £36.3m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £0.2m → £0.2m etter GW20 → £0.4m etter GW21
- Endring per runde: GW20 +0.00, GW21 +0.79, GW22 +1.67, GW23 +0.90, GW24 +1.65

**GW20: Muharemović → Van Hecke · GW21: João Pedro → Calvert-Lewin**

- Klubber etter: LEE 3 · BHA 2 · COV 2 · ARS 1 · BOU 1 · HUL 1 · LIV 1 · MCI 1 · NEW 1 · NFO 1 · TOT 1
- Keeper- og forsvarsbudsjett (nåpris): £35.4m → £34.9m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £0.2m → £0.6m etter GW20 → £1.8m etter GW21
- Endring per runde: GW20 +0.24, GW21 +0.45, GW22 +1.53, GW23 +1.23, GW24 +1.49

## Spillere inn i planene over

Flaggene kommer fra `forventning.py`. Én kamp som bærer xGI-en, slår ut i robust endring.

| Spiller | Lag | Pos | Pris | Eid | Sum GW20–24 | Robust | P(spiller) GW20 | Flagg |
|---|---|---|---|---|---|---|---|---|
| Kinsky | TOT | GKP | £4.5m | 16.3 % | 14.67 | 14.67 | 0.91 | — |
| Verbruggen | BHA | GKP | £5.0m | 29.6 % | 13.99 | 13.82 | 0.91 | — |
| Van Hecke | TOT | DEF | £5.1m | 18.9 % | 17.71 | 16.59 | 0.91 | — |
| Branthwaite | EVE | DEF | £5.5m | 2.2 % | 17.05 | 16.45 | 0.90 | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Hill | BOU | DEF | £6.0m | 10.5 % | 16.41 | 15.92 | 0.68 | GW20: FPL-sjanse 75 % |
| Hall | NEW | DEF | £5.3m | 18.3 % | 16.41 | 16.24 | 0.91 | — |
| Vuskovic | BHA | DEF | £5.7m | 15.8 % | 15.71 | 15.36 | 0.91 | — |
| Mukiele | SUN | DEF | £5.3m | 1.7 % | 15.45 | 14.70 | 0.88 | UAVKLART FRAVÆR GW1, GW9 — telt som ikke-start; før årsaken i context/fravaer.csv |
| O'Shea | IPS | DEF | £3.8m | 2.2 % | 14.58 | 14.36 | 0.91 | — |
| B.Fernandes | MUN | MID | £11.8m | 21.8 % | 26.73 | 24.48 | 0.90 | første straffeskytter (penalties_order 1) |
| Mbeumo | MUN | MID | £7.5m | 10.1 % | 21.26 | 19.55 | 0.91 | — |
| Szoboszlai | LIV | MID | £6.9m | 17.9 % | 20.04 | 19.11 | 0.88 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv · første straffeskytter (penalties_order 1) |
| Gomez (BHA) | BHA | MID | £5.1m | 7.6 % | 18.67 | 17.73 | 0.91 | — |
| Calvert-Lewin | LEE | FWD | £6.6m | 33.3 % | 22.70 | 20.59 | 0.91 | første straffeskytter (penalties_order 1) |
| Thiago | BRE | FWD | £8.0m | 13.2 % | 21.74 | 20.92 | 0.91 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | £7.0m | 28.7 % | 21.12 | 19.07 | 0.91 | — |
| Barry | EVE | FWD | £5.6m | 8.4 % | 19.92 | 18.83 | 0.91 | første straffeskytter (penalties_order 1) |

## Søkets omfang og forutsetninger

- Kandidater per posisjon: GKP 25, DEF 26, MID 29, FWD 25 (25 beste på forventning, 10 beste per million).
- 400 enkeltbytter vurdert i hver runde. Utvalg for kombinasjoner: 114 i GW20, 114 i GW21. Søket er ikke uttømmende for kombinasjoner.
- Priser er dagens. Prisendringer før byttet er ikke modellert.
- De operative reglene i `arkiv/01` (template i premiumslottene, differensialer bare mellom £4,0m og £5,5m og maks tre samtidig, ett bytte per runde) er ikke modellert. Eierandelen står i tabellene; sjekk reglene for spillerne som kommer inn.
- Bytter i tredje runde og senere er ikke med. En plan som sparer, har verdi utover horisonten som tabellen ikke viser.
- I tilbaketesten avviker realiserte poeng over fem runder i snitt 5–6 poeng per spiller fra forventningen. En planforskjell på noen få poeng er en svak preferanse, ikke en dom.

