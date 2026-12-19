# Byttepakker — generert

*Generert 19.12.2026 kl. 23:02 UTC av `scripts/bytter.py` fra `fpl-data`. **Rør ikke fila for hånd.** Horisont GW17–21. Bytter vurderes i GW17 og GW18. Maks minuspoeng per runde: 0.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–15 summerer til sesongtotalene for 337 spillere, 19 felt; 346 spillere på lag som har spilt i GW16 er kontrollert mot grunnlaget pluss live-fila
- ✅ Speilet hentet 19.12.2026 18:42 UTC, 4.3 t gammelt ved kjøring
- ✅ Bytteregler i API-et stemmer med 05 og skriptet: maks 3 per klubb, maks 5 frikjøp, halve prisstigningen ved salg, tropp på 15
- ✅ Bank regnet fra 20 overganger stemmer med historikken i alle 16 runder
- ✅ Frikjøp til GW17: 1. Kostnaden i hver runde stemmer med historikken
- ⚠️ 43 spillere på lag som har spilt i GW16 avviker fra grunnlaget pluss live-fila — runden er ikke ferdig, og bootstrap og live-fila hentes hver for seg. Brukes ikke i modellen: Valdimarsson bps: sesong -1, runder 0; Valdimarsson expected_goals_conceded: sesong 1.26, runder 1.56; Van den Berg defensive_contribution: sesong 75, runder 76

**Frikjøp, runde for runde:** GW1: første runde → 1 · GW2: 1 frikjøp, 0 brukt → 2 · GW3: 2 frikjøp, 0 brukt → 3 · GW4: 3 frikjøp, 2 brukt → 2 · GW5: 2 frikjøp, 0 brukt → 3 · GW6: 3 frikjøp, 1 brukt → 3 · GW7: 3 frikjøp, 3 brukt → 1 · GW8: 1 frikjøp, 0 brukt → 2 · GW9: 2 frikjøp, 2 brukt → 1 · GW10: 1 frikjøp, 0 brukt → 2 · GW11: 2 frikjøp, 2 brukt → 1 · GW12: wildcard, sparte overlever, ingen +1 i chiprunden (05) → 1 · GW13: 1 frikjøp, 0 brukt → 2 · GW14: 2 frikjøp, 0 brukt → 3 · GW15: 3 frikjøp, 3 brukt → 1 · GW16: 1 frikjøp, 1 brukt → 1

## Chips

Brukt i settet: Triple Captain GW5, Wildcard GW12, Bench Boost GW16. Igjen: **Free Hit**. Frist: GW19-deadline 2027-01-01T18:30:00Z (UTC), 3 runder fra og med GW17, én chip per runde (`05`).

## Troppen inn i GW17

Bank **£2.8m**, frikjøp **1**. Salgspris etter regelen i `05`.

| Spiller | Lag | Pos | Nå | Kjøpt | Salgspris | Sum GW17–21 | Robust | P(spiller) GW17 | Eid |
|---|---|---|---|---|---|---|---|---|---|
| Tzolakis | HUL | GKP | £4.7m | £4.7m | £4.7m | 16.43 | 16.43 | 0.91 | 14.6 % |
| Trafford | LEE | GKP | £5.2m | £5.1m | £5.1m | 15.61 | 15.60 | 0.91 | 11.0 % |
| Silva | BOU | DEF | £5.2m | £5.1m | £5.1m | 18.91 | 18.06 | 0.91 | 7.4 % |
| De Cuyper | BHA | DEF | £5.7m | £5.5m | £5.6m | 18.43 | 16.65 | 0.91 | 54.2 % |
| Muharemović | LEE | DEF | £5.4m | £5.4m | £5.4m | 18.02 | 17.63 | 0.91 | 14.5 % |
| Thomas (COV) | COV | DEF | £3.9m | £4.0m | £3.9m | 15.78 | 15.46 | 0.91 | 6.1 % |
| Justin | LEE | DEF | £4.6m | £4.5m | £4.5m | 15.50 | 15.05 | 0.91 | 3.1 % |
| Gibbs-White | NFO | MID | £8.0m | £7.8m | £7.9m | 24.09 | 23.47 | 0.91 | 15.8 % |
| Groß | BHA | MID | £6.4m | £6.1m | £6.2m | 21.63 | 20.25 | 0.91 | 49.6 % |
| Tavernier | BOU | MID | £6.9m | £6.4m | £6.6m | 21.07 | 19.73 | 0.91 | 37.6 % |
| Barnes | NEW | MID | £6.5m | £6.4m | £6.4m | 19.49 | 18.03 | 0.91 | 23.3 % |
| Rudoni | COV | MID | £5.1m | £5.1m | £5.1m | 19.08 | 18.11 | 0.91 | 4.4 % |
| Haaland | MCI | FWD | £15.8m | £15.5m | £15.6m | 27.24 | 26.23 | 0.91 | 78.6 % |
| Isak | LIV | FWD | £9.3m | £9.4m | £9.3m | 23.49 | 22.51 | 0.91 | 24.8 % |
| Barry | EVE | FWD | £5.7m | £5.7m | £5.7m | 23.11 | 21.73 | 0.91 | 11.4 % |

## Spar — ingen bytter

Lagets forventede poeng: **285.32** over horisonten (robust 272.49). Per runde: GW17 56.20, GW18 56.13, GW19 58.92, GW20 55.50, GW21 58.57.

GW17: elleveren 46.72 + kapteinsledd 5.93 (Haaland, vise Barry) + innbytterledd 3.56. Benk: Trafford, Tavernier, Thomas (COV), Justin.

## Beste planer (36395 lovlige av 51975 vurderte)

Endring = forventede poeng mot å spare, over hele horisonten, etter minuspoeng.

| Plan | Minus | Endring GW17–21 | Robust endring | Endring GW17 | Bank etter GW17 | Bank etter GW18 | Klubber med 3 |
|---|---|---|---|---|---|---|---|
| GW17: Barnes → Mbeumo · GW18: Rudoni → Ødegaard | 0 | **+3.96** | +3.16 | +0.58 | £1.6m | £0.0m | LEE |
| GW17: Barnes → Ødegaard · GW18: Rudoni → Mbeumo | 0 | **+3.83** | +3.10 | +0.45 | £2.5m | £0.0m | LEE |
| GW17: Rudoni → Mbeumo · GW18: Barnes → Ødegaard | 0 | **+3.81** | +2.94 | +0.43 | £0.3m | £0.0m | LEE |
| GW17: Rudoni → Ødegaard · GW18: Barnes → Mbeumo | 0 | **+3.69** | +2.88 | +0.30 | £1.2m | £0.0m | LEE |
| GW17: Rudoni → Ødegaard · GW18: Justin → Murillo | 0 | **+3.67** | +3.24 | +0.30 | £1.2m | £0.2m | — |
| GW17: Barnes → Ødegaard · GW18: Justin → Hill | 0 | **+3.55** | +3.41 | +0.45 | £2.5m | £1.1m | BOU |
| GW17: Barnes → Ødegaard · GW18: Justin → Murillo | 0 | **+3.49** | +3.43 | +0.45 | £2.5m | £1.5m | — |
| GW17: Justin → Hill · GW18: Barnes → Ødegaard | 0 | **+3.46** | +3.32 | +0.35 | £1.4m | £1.1m | BOU |
| GW17: Justin → Jacquet · GW18: Rudoni → Ødegaard | 0 | **+3.40** | +3.22 | +0.36 | £2.1m | £0.5m | — |
| GW17: Justin → Murillo · GW18: Rudoni → Ødegaard | 0 | **+3.38** | +3.07 | +0.02 | £1.8m | £0.2m | — |
| GW18: Barnes → Ødegaard, Rudoni → Mbeumo | 0 | **+3.38** | +2.69 | +0.00 | £2.8m | £0.0m | LEE |
| GW18: Rudoni → Ødegaard, Justin → Murillo | 0 | **+3.36** | +3.05 | +0.00 | £2.8m | £0.2m | — |
| GW17: Rudoni → Ødegaard · GW18: Justin → Jacquet | 0 | **+3.35** | +3.04 | +0.30 | £1.2m | £0.5m | — |
| GW17: Barnes → Ødegaard · GW18: Thomas (COV) → Hill | 0 | **+3.35** | +3.07 | +0.45 | £2.5m | £0.5m | BOU, LEE |
| GW17: Barnes → Mbeumo · GW18: Justin → Hill | 0 | **+3.32** | +3.00 | +0.58 | £1.6m | £0.2m | BOU |

## Wildcard i GW17

Beste tropp innenfor £99.9m (bank + salgspriser), funnet med lokalsøk på elleveren og kapteinen, deretter regnet med innbytterledd som planene over.

| | Forventet GW17–21 | Robust | Mot å spare | Mot beste plan |
|---|---|---|---|---|
| Wildcard | **290.45** | 274.94 | +5.13 | **+1.17** |
| Beste plan | 289.28 | 275.65 | +3.96 | — |
| Spar | 285.32 | 272.49 | — | — |

Per runde mot beste plan: GW17 +1.00, GW18 +0.77, GW19 -0.63, GW20 +1.07, GW21 -1.05.

Ut (5): Barnes, Isak, Trafford, Rudoni, Justin. Inn (5): Kinsky £4.5m, O'Shea £3.9m, B.Fernandes £11.7m, Ødegaard £6.7m, Calvert-Lewin £6.4m.

- Klubber etter: BHA 2 · BOU 2 · LEE 2 · ARS 1 · COV 1 · EVE 1 · HUL 1 · IPS 1 · MCI 1 · MUN 1 · NFO 1 · TOT 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £33.3m
- Bank etter: £0.0m
- Wildcardet beholder frikjøpene (`05`), planene bruker dem. Gevinsten over beste plan er det chipen kjøper i denne horisonten; det samme wildcardet senere kan være verdt mer eller mindre. Søket er ikke garantert optimalt.

## Beste plan som selger hver spiller

Svarer på «bør X selges?»: den beste lovlige planen der spilleren går ut, mot å spare.

| Plan | Minus | Endring GW17–21 | Robust endring | Endring GW17 | Bank etter GW17 | Bank etter GW18 | Klubber med 3 |
|---|---|---|---|---|---|---|---|
| **Tzolakis ut:** GW17: Barnes → Ødegaard · GW18: Tzolakis → Raya | 0 | **+1.81** | +1.63 | +0.45 | £2.5m | £1.0m | LEE |
| **Trafford ut:** GW17: Rudoni → Ødegaard · GW18: Trafford → Raya | 0 | **+2.51** | +1.93 | +0.30 | £1.2m | £0.1m | — |
| **Silva ut:** GW17: Rudoni → Ødegaard · GW18: Silva → Hill | 0 | **+1.96** | +1.57 | +0.30 | £1.2m | £0.4m | LEE |
| **De Cuyper ut:** GW17: Rudoni → Ødegaard · GW18: De Cuyper → Hill | 0 | **+2.25** | +2.47 | +0.30 | £1.2m | £0.9m | BOU, LEE |
| **Muharemović ut:** GW17: Rudoni → Ødegaard · GW18: Muharemović → Hill | 0 | **+2.49** | +1.71 | +0.30 | £1.2m | £0.7m | BOU |
| **Thomas (COV) ut:** GW17: Barnes → Ødegaard · GW18: Thomas (COV) → Hill | 0 | **+3.35** | +3.07 | +0.45 | £2.5m | £0.5m | BOU, LEE |
| **Justin ut:** GW17: Rudoni → Ødegaard · GW18: Justin → Murillo | 0 | **+3.67** | +3.24 | +0.30 | £1.2m | £0.2m | — |
| **Gibbs-White ut:** GW18: Gibbs-White → B.Fernandes, Barnes → Gomez (BHA) | 0 | **+0.62** | -1.55 | +0.00 | £2.8m | £0.4m | BHA, LEE |
| **Groß ut:** GW17: Barnes → Ødegaard · GW18: Groß → Wirtz | 0 | **+2.01** | +2.06 | +0.45 | £2.5m | £0.6m | LEE |
| **Tavernier ut:** GW17: Tavernier → Mbeumo · GW18: Rudoni → Ødegaard | 0 | **+2.35** | +1.48 | +0.64 | £1.8m | £0.2m | LEE |
| **Barnes ut:** GW17: Barnes → Mbeumo · GW18: Rudoni → Ødegaard | 0 | **+3.96** | +3.16 | +0.58 | £1.6m | £0.0m | LEE |
| **Rudoni ut:** GW17: Barnes → Mbeumo · GW18: Rudoni → Ødegaard | 0 | **+3.96** | +3.16 | +0.58 | £1.6m | £0.0m | LEE |
| **Haaland ut:** GW18: Rudoni → B.Fernandes, Haaland → Evanilson | 0 | **-0.82** | -3.12 | +0.00 | £2.8m | £5.0m | BOU, LEE |
| **Isak ut:** GW18: Barnes → B.Fernandes, Isak → Evanilson | 0 | **+2.81** | +0.98 | +0.00 | £2.8m | £0.0m | BOU, LEE |
| **Barry ut:** GW17: Rudoni → Ødegaard · GW18: Barry → Evanilson | 0 | **+1.35** | +0.66 | +0.30 | £1.2m | £0.1m | BOU, LEE |

## Anti-drift for de tre beste planene

**GW17: Barnes → Mbeumo · GW18: Rudoni → Ødegaard**

- Klubber etter: LEE 3 · BHA 2 · BOU 2 · ARS 1 · COV 1 · EVE 1 · HUL 1 · LIV 1 · MCI 1 · MUN 1 · NFO 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £34.7m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £2.8m → £1.6m etter GW17 → £0.0m etter GW18
- Endring per runde: GW17 +0.58, GW18 +0.50, GW19 +1.43, GW20 +1.47, GW21 -0.01

**GW17: Barnes → Ødegaard · GW18: Rudoni → Mbeumo**

- Klubber etter: LEE 3 · BHA 2 · BOU 2 · ARS 1 · COV 1 · EVE 1 · HUL 1 · LIV 1 · MCI 1 · MUN 1 · NFO 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £34.7m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £2.8m → £2.5m etter GW17 → £0.0m etter GW18
- Endring per runde: GW17 +0.45, GW18 +0.50, GW19 +1.43, GW20 +1.47, GW21 -0.01

**GW17: Rudoni → Mbeumo · GW18: Barnes → Ødegaard**

- Klubber etter: LEE 3 · BHA 2 · BOU 2 · ARS 1 · COV 1 · EVE 1 · HUL 1 · LIV 1 · MCI 1 · MUN 1 · NFO 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £34.7m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £2.8m → £0.3m etter GW17 → £0.0m etter GW18
- Endring per runde: GW17 +0.43, GW18 +0.50, GW19 +1.43, GW20 +1.47, GW21 -0.01

## Spillere inn i planene over

Flaggene kommer fra `forventning.py`. Én kamp som bærer xGI-en, slår ut i robust endring.

| Spiller | Lag | Pos | Pris | Eid | Sum GW17–21 | Robust | P(spiller) GW17 | Flagg |
|---|---|---|---|---|---|---|---|---|
| Raya | ARS | GKP | £6.2m | 42.6 % | 15.54 | 15.53 | 0.91 | — |
| Hill | BOU | DEF | £5.9m | 13.0 % | 18.35 | 17.74 | 0.91 | — |
| Jacquet | LIV | DEF | £5.2m | 8.2 % | 17.96 | 17.64 | 0.91 | — |
| Murillo | NFO | DEF | £5.5m | 1.8 % | 17.33 | 16.98 | 0.91 | GW17: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) · GW18: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) · GW19: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) · GW20: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) · GW21: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) |
| B.Fernandes | MUN | MID | £11.7m | 19.7 % | 24.86 | 22.11 | 0.88 | første straffeskytter (penalties_order 1) |
| Ødegaard | ARS | MID | £6.7m | 19.4 % | 21.66 | 20.05 | 0.91 | — |
| Mbeumo | MUN | MID | £7.6m | 11.6 % | 21.40 | 19.59 | 0.91 | — |
| Wirtz | LIV | MID | £8.1m | 37.0 % | 21.37 | 20.26 | 0.91 | — |
| Gomez (BHA) | BHA | MID | £5.0m | 4.7 % | 18.25 | 17.12 | 0.91 | — |
| Evanilson | BOU | FWD | £6.8m | 33.0 % | 20.72 | 19.31 | 0.91 | — |

## Søkets omfang og forutsetninger

- Kandidater per posisjon: GKP 25, DEF 27, MID 25, FWD 25 (25 beste på forventning, 10 beste per million).
- 385 enkeltbytter vurdert i hver runde. Utvalg for kombinasjoner: 112 i GW17, 111 i GW18. Søket er ikke uttømmende for kombinasjoner.
- Priser er dagens. Prisendringer før byttet er ikke modellert.
- De operative reglene i `arkiv/01` (template i premiumslottene, differensialer bare mellom £4,0m og £5,5m og maks tre samtidig, ett bytte per runde) er ikke modellert. Eierandelen står i tabellene; sjekk reglene for spillerne som kommer inn.
- Bytter i tredje runde og senere er ikke med. En plan som sparer, har verdi utover horisonten som tabellen ikke viser.
- I tilbaketesten avviker realiserte poeng over fem runder i snitt 5–6 poeng per spiller fra forventningen. En planforskjell på noen få poeng er en svak preferanse, ikke en dom.

