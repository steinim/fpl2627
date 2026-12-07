# Byttepakker — generert

*Generert 07.12.2026 kl. 01:52 UTC av `scripts/bytter.py` fra `fpl-data`. **Rør ikke fila for hånd.** Horisont GW15–19. Bytter vurderes i GW15 og GW16. Maks minuspoeng per runde: 0.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–13 summerer til sesongtotalene for 0 spillere, 19 felt; 679 spillere på lag som har spilt i GW14 er kontrollert mot grunnlaget pluss live-fila
- ✅ Speilet hentet 07.12.2026 00:34 UTC, 1.3 t gammelt ved kjøring
- ✅ Bytteregler i API-et stemmer med 05 og skriptet: maks 3 per klubb, maks 5 frikjøp, halve prisstigningen ved salg, tropp på 15
- ✅ Bank regnet fra 16 overganger stemmer med historikken i alle 14 runder
- ✅ Frikjøp til GW15: 3. Kostnaden i hver runde stemmer med historikken
- ⚠️ 18 spillere på lag som har spilt i GW14 avviker fra grunnlaget pluss live-fila — runden er ikke ferdig, og bootstrap og live-fila hentes hver for seg. Brukes ikke i modellen: Raya expected_goals_conceded: sesong 13.30, runder 13; Gabriel expected_goals_conceded: sesong 13.56, runder 13.26; J.Timber expected_goals_conceded: sesong 8.84, runder 8.54

**Frikjøp, runde for runde:** GW1: første runde → 1 · GW2: 1 frikjøp, 0 brukt → 2 · GW3: 2 frikjøp, 0 brukt → 3 · GW4: 3 frikjøp, 2 brukt → 2 · GW5: 2 frikjøp, 0 brukt → 3 · GW6: 3 frikjøp, 1 brukt → 3 · GW7: 3 frikjøp, 3 brukt → 1 · GW8: 1 frikjøp, 0 brukt → 2 · GW9: 2 frikjøp, 2 brukt → 1 · GW10: 1 frikjøp, 0 brukt → 2 · GW11: 2 frikjøp, 2 brukt → 1 · GW12: wildcard, sparte overlever, ingen +1 i chiprunden (05) → 1 · GW13: 1 frikjøp, 0 brukt → 2 · GW14: 2 frikjøp, 0 brukt → 3

## Chips

Brukt i settet: Triple Captain GW5, Wildcard GW12. Igjen: **Free Hit, Bench Boost**. Frist: GW19-deadline 2027-01-01T18:30:00Z (UTC), 5 runder fra og med GW15, én chip per runde (`05`).

## Troppen inn i GW15

Bank **£0.2m**, frikjøp **3**. Salgspris etter regelen i `05`.

| Spiller | Lag | Pos | Nå | Kjøpt | Salgspris | Sum GW15–19 | Robust | P(spiller) GW15 | Eid |
|---|---|---|---|---|---|---|---|---|---|
| Tzolakis | HUL | GKP | £4.7m | £4.7m | £4.7m | 15.75 | 15.75 | 0.91 | 14.2 % |
| Trafford | LEE | GKP | £5.2m | £5.1m | £5.1m | 15.75 | 15.74 | 0.91 | 10.3 % |
| De Cuyper | BHA | DEF | £5.7m | £5.5m | £5.6m | 20.02 | 17.79 | 0.91 | 52.3 % |
| Silva | BOU | DEF | £5.2m | £5.1m | £5.1m | 18.94 | 18.01 | 0.91 | 6.3 % |
| Justin | LEE | DEF | £4.6m | £4.5m | £4.5m | 16.46 | 15.94 | 0.91 | 3.3 % |
| Thomas (COV) | COV | DEF | £4.0m | £4.0m | £4.0m | 15.62 | 15.29 | 0.91 | 6.5 % |
| Van Hecke | TOT | DEF | £5.3m | £5.1m | £5.2m | 15.41 | 14.17 | 0.91 | 24.1 % |
| Gibbs-White | NFO | MID | £7.9m | £7.8m | £7.8m | 24.32 | 23.62 | 0.91 | 13.9 % |
| B.Fernandes | MUN | MID | £11.6m | £12.0m | £11.6m | 22.89 | 19.95 | 0.86 | 20.2 % |
| Groß | BHA | MID | £6.4m | £6.1m | £6.2m | 22.07 | 20.30 | 0.91 | 48.2 % |
| Tavernier | BOU | MID | £7.0m | £6.4m | £6.7m | 20.11 | 18.80 | 0.91 | 38.2 % |
| E.Le Fée | SUN | MID | £5.6m | £5.7m | £5.6m | 18.35 | 16.72 | 0.69 | 2.1 % |
| Haaland | MCI | FWD | £15.8m | £15.5m | £15.6m | 27.66 | 26.49 | 0.91 | 77.0 % |
| Barry | EVE | FWD | £5.7m | £5.7m | £5.7m | 22.52 | 21.10 | 0.91 | 11.0 % |
| Evanilson | BOU | FWD | £6.8m | £6.3m | £6.5m | 20.73 | 19.23 | 0.91 | 31.9 % |

## Spar — ingen bytter

Lagets forventede poeng: **288.59** over horisonten (robust 270.83). Per runde: GW15 57.62, GW16 61.29, GW17 55.76, GW18 56.24, GW19 57.68.

GW15: elleveren 47.10 + kapteinsledd 6.48 (Haaland, vise B.Fernandes) + innbytterledd 4.04. Benk: Trafford, Tavernier, Silva, Justin.

## Beste planer (24745 lovlige av 64558 vurderte)

Endring = forventede poeng mot å spare, over hele horisonten, etter minuspoeng.

| Plan | Minus | Endring GW15–19 | Robust endring | Endring GW15 | Bank etter GW15 | Bank etter GW16 | Klubber med 3 |
|---|---|---|---|---|---|---|---|
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard | 0 | **+3.09** | +2.38 | +1.08 | £0.3m | £0.3m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Horníček | 0 | **+2.96** | +2.24 | +1.08 | £0.3m | £0.0m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Verbruggen | 0 | **+2.93** | +2.20 | +1.08 | £0.3m | £0.2m | BHA |
| GW15: Tavernier → Ødegaard · GW16: Van Hecke → Jacquet | 0 | **+2.93** | +2.03 | +0.91 | £0.3m | £0.3m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Kelleher | 0 | **+2.91** | +2.20 | +1.08 | £0.3m | £0.0m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Roefs | 0 | **+2.84** | +2.13 | +1.08 | £0.3m | £0.2m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Lammens | 0 | **+2.83** | +2.12 | +1.08 | £0.3m | £0.3m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Sels | 0 | **+2.81** | +2.09 | +1.08 | £0.3m | £0.1m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Leno | 0 | **+2.78** | +2.07 | +1.08 | £0.3m | £0.5m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Kinsky | 0 | **+2.75** | +2.04 | +1.08 | £0.3m | £0.5m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Petrović | 0 | **+2.74** | +2.03 | +1.08 | £0.3m | £0.5m | BOU |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Martinez (CHE) | 0 | **+2.71** | +2.00 | +1.08 | £0.3m | £0.1m | — |
| GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Henderson (CRY) | 0 | **+2.69** | +1.99 | +1.08 | £0.3m | £0.1m | — |
| GW15: Van Hecke → Murillo, Tavernier → Ødegaard | 0 | **+2.66** | +2.02 | +0.96 | £0.0m | £0.0m | — |
| GW15: Tavernier → Ødegaard · GW16: Van Hecke → Murillo | 0 | **+2.60** | +1.78 | +0.91 | £0.3m | £0.0m | — |

## Wildcard i GW15

Beste tropp innenfor £100.1m (bank + salgspriser), funnet med lokalsøk på elleveren og kapteinen, deretter regnet med innbytterledd som planene over.

| | Forventet GW15–19 | Robust | Mot å spare | Mot beste plan |
|---|---|---|---|---|
| Wildcard | **289.93** | 275.07 | +1.33 | **-1.76** |
| Beste plan | 291.68 | 273.22 | +3.09 | — |
| Spar | 288.59 | 270.83 | — | — |

Per runde mot beste plan: GW15 -0.15, GW16 -0.36, GW17 -0.61, GW18 -1.15, GW19 +0.51.

Ut (6): Trafford, Justin, B.Fernandes, Evanilson, Van Hecke, E.Le Fée. Inn (6): Forster £3.9m, Gabriel £8.2m, Jacquet £5.2m, Ødegaard £6.6m, Rudoni £5.1m, Isak £9.4m.

- Klubber etter: BOU 3 · ARS 2 · BHA 2 · COV 2 · LIV 2 · EVE 1 · HUL 1 · MCI 1 · NFO 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £36.9m
- Bank etter: £0.3m
- Wildcardet beholder frikjøpene (`05`), planene bruker dem. Gevinsten over beste plan er det chipen kjøper i denne horisonten; det samme wildcardet senere kan være verdt mer eller mindre. Søket er ikke garantert optimalt.

## Beste plan som selger hver spiller

Svarer på «bør X selges?»: den beste lovlige planen der spilleren går ut, mot å spare.

| Plan | Minus | Endring GW15–19 | Robust endring | Endring GW15 | Bank etter GW15 | Bank etter GW16 | Klubber med 3 |
|---|---|---|---|---|---|---|---|
| **Tzolakis ut:** GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Horníček | 0 | **+2.96** | +2.24 | +1.08 | £0.3m | £0.0m | — |
| **Trafford ut:** GW15: Van Hecke → Jacquet, Trafford → Verbruggen · GW16: Thomas (COV) → Elvedi | 0 | **+1.96** | +2.27 | +0.17 | £0.5m | £0.0m | BHA, BOU |
| **De Cuyper ut:** GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: De Cuyper → Hill | 0 | **+2.57** | +2.92 | +1.08 | £0.3m | £0.1m | BOU |
| **Silva ut:** GW15: Silva → Jacquet · GW16: Van Hecke → Muharemović | 0 | **+1.62** | +1.93 | +0.51 | £0.1m | £0.0m | LEE |
| **Justin ut:** GW15: Van Hecke → Jacquet, Tavernier → Gomez (BHA) · GW16: Justin → Muharemović | 0 | **+2.06** | +1.54 | +0.81 | £1.8m | £1.0m | BHA |
| **Thomas (COV) ut:** GW15: Van Hecke → Jacquet, Tavernier → Gomez (BHA) · GW16: Thomas (COV) → Muharemović | 0 | **+2.48** | +1.85 | +0.81 | £1.8m | £0.5m | BHA, LEE |
| **Van Hecke ut:** GW15: Van Hecke → Jacquet, Tavernier → Ødegaard | 0 | **+3.09** | +2.38 | +1.08 | £0.3m | £0.3m | — |
| **Gibbs-White ut:** GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Gibbs-White → Rogers | 0 | **-0.34** | -1.33 | +1.08 | £0.3m | £0.1m | — |
| **B.Fernandes ut:** GW16: Van Hecke → Gabriel, B.Fernandes → Ødegaard | 0 | **+0.93** | +1.93 | +0.00 | £0.2m | £2.2m | BOU |
| **Groß ut:** GW15: Van Hecke → Jacquet, Tavernier → Barnes · GW16: Groß → Ødegaard | 0 | **+1.54** | +0.97 | +1.14 | £0.5m | £0.1m | — |
| **Tavernier ut:** GW15: Van Hecke → Jacquet, Tavernier → Ødegaard | 0 | **+3.09** | +2.38 | +1.08 | £0.3m | £0.3m | — |
| **E.Le Fée ut:** GW15: Van Hecke → Jacquet, Tavernier → Gomez (BHA) · GW16: E.Le Fée → Ødegaard | 0 | **+1.37** | +1.26 | +0.81 | £1.8m | £0.8m | BHA |
| **Haaland ut:** GW16: Van Hecke → Gabriel, Haaland → Isak | 0 | **-0.12** | -0.47 | +0.00 | £0.2m | £3.4m | BOU |
| **Barry ut:** GW15: Van Hecke → Jacquet, Trafford → Lammens · GW16: Barry → Calvert-Lewin | 0 | **+0.18** | +0.44 | +0.13 | £0.6m | £0.0m | BOU |
| **Evanilson ut:** GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Evanilson → Calvert-Lewin | 0 | **+2.35** | +1.73 | +1.08 | £0.3m | £0.5m | LEE |

## Anti-drift for de tre beste planene

**GW15: Van Hecke → Jacquet, Tavernier → Ødegaard**

- Klubber etter: BHA 2 · BOU 2 · LEE 2 · ARS 1 · COV 1 · EVE 1 · HUL 1 · LIV 1 · MCI 1 · MUN 1 · NFO 1 · SUN 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £34.6m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £0.2m → £0.3m etter GW15 → £0.3m etter GW16
- Endring per runde: GW15 +1.08, GW16 +0.67, GW17 +0.74, GW18 -0.40, GW19 +1.01

**GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Horníček**

- Klubber etter: BHA 2 · BOU 2 · LEE 2 · ARS 1 · COV 1 · EVE 1 · LIV 1 · MCI 1 · MUN 1 · NEW 1 · NFO 1 · SUN 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £34.9m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £0.2m → £0.3m etter GW15 → £0.0m etter GW16
- Endring per runde: GW15 +1.08, GW16 +0.66, GW17 +0.67, GW18 -0.42, GW19 +0.98

**GW15: Van Hecke → Jacquet, Tavernier → Ødegaard · GW16: Tzolakis → Verbruggen**

- Klubber etter: BHA 3 · BOU 2 · LEE 2 · ARS 1 · COV 1 · EVE 1 · LIV 1 · MCI 1 · MUN 1 · NFO 1 · SUN 1
- Keeper- og forsvarsbudsjett (nåpris): £34.7m → £34.7m. Flytter det mer enn £1,0m, er det en strukturendring (CLAUDE.md).
- Bank: £0.2m → £0.3m etter GW15 → £0.2m etter GW16
- Endring per runde: GW15 +1.08, GW16 +0.68, GW17 +0.65, GW18 -0.44, GW19 +0.96

## Spillere inn i planene over

Flaggene kommer fra `forventning.py`. Én kamp som bærer xGI-en, slår ut i robust endring.

| Spiller | Lag | Pos | Pris | Eid | Sum GW15–19 | Robust | P(spiller) GW15 | Flagg |
|---|---|---|---|---|---|---|---|---|
| Horníček | NEW | GKP | £5.0m | 1.3 % | 14.79 | 14.71 | 0.91 | — |
| Verbruggen | BHA | GKP | £4.8m | 26.6 % | 14.64 | 14.40 | 0.91 | — |
| Kelleher | BRE | GKP | £5.0m | 5.9 % | 14.14 | 14.12 | 0.91 | — |
| Roefs | SUN | GKP | £4.8m | 2.2 % | 13.46 | 13.46 | 0.91 | — |
| Lammens | MUN | GKP | £4.7m | 6.3 % | 13.32 | 13.27 | 0.91 | — |
| Sels | NFO | GKP | £4.9m | 1.2 % | 13.05 | 13.00 | 0.91 | — |
| Leno | FUL | GKP | £4.5m | 4.0 % | 12.88 | 12.88 | 0.91 | — |
| Kinsky | TOT | GKP | £4.5m | 17.4 % | 12.86 | 12.86 | 0.91 | — |
| Henderson (CRY) | CRY | GKP | £4.9m | 1.0 % | 12.15 | 12.16 | 0.74 | UAVKLART FRAVÆR GW4, GW5, GW6, GW7, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv · rollen endret? start siste 3: 100% mot 62% totalt |
| Petrović | BOU | GKP | £4.5m | 3.7 % | 11.98 | 11.98 | 0.91 | — |
| Martinez (CHE) | CHE | GKP | £4.9m | 3.1 % | 11.96 | 11.94 | 0.71 | UAVKLART FRAVÆR GW8, GW9, GW10 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Gabriel | ARS | DEF | £8.2m | 28.2 % | 20.39 | 19.75 | 0.91 | — |
| Jacquet | LIV | DEF | £5.2m | 7.3 % | 18.78 | 18.43 | 0.91 | — |
| Murillo | NFO | DEF | £5.5m | 2.0 % | 18.29 | 17.90 | 0.91 | — |
| Hill | BOU | DEF | £5.8m | 9.5 % | 18.15 | 17.45 | 0.91 | én kamp (GW2) står for 52% av xGI |
| Muharemović | LEE | DEF | £5.3m | 11.7 % | 17.69 | 17.21 | 0.91 | — |
| Elvedi | LEE | DEF | £4.5m | 0.3 % | 15.31 | 14.75 | 0.84 | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Ødegaard | ARS | MID | £6.6m | 14.9 % | 20.90 | 18.94 | 0.91 | — |
| Rogers | CHE | MID | £8.0m | 43.8 % | 19.72 | 18.79 | 0.91 | — |
| Barnes | NEW | MID | £6.4m | 21.0 % | 19.72 | 18.11 | 0.91 | første straffeskytter (penalties_order 1) |
| Gomez (BHA) | BHA | MID | £5.1m | 4.2 % | 18.52 | 17.12 | 0.91 | — |
| Isak | LIV | FWD | £9.4m | 29.1 % | 23.27 | 22.30 | 0.88 | UAVKLART FRAVÆR GW6 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Calvert-Lewin | LEE | FWD | £6.3m | 23.9 % | 20.27 | 18.82 | 0.91 | første straffeskytter (penalties_order 1) |

## Søkets omfang og forutsetninger

- Kandidater per posisjon: GKP 25, DEF 27, MID 25, FWD 25 (25 beste på forventning, 10 beste per million).
- 385 enkeltbytter vurdert i hver runde. Utvalg for kombinasjoner: 111 i GW15, 114 i GW16. Søket er ikke uttømmende for kombinasjoner.
- Priser er dagens. Prisendringer før byttet er ikke modellert.
- De operative reglene i `arkiv/01` (template i premiumslottene, differensialer bare mellom £4,0m og £5,5m og maks tre samtidig, ett bytte per runde) er ikke modellert. Eierandelen står i tabellene; sjekk reglene for spillerne som kommer inn.
- Bytter i tredje runde og senere er ikke med. En plan som sparer, har verdi utover horisonten som tabellen ikke viser.
- I tilbaketesten avviker realiserte poeng over fem runder i snitt 5–6 poeng per spiller fra forventningen. En planforskjell på noen få poeng er en svak preferanse, ikke en dom.

