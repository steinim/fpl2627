# Forventede poeng — generert

*Generert 19.12.2026 kl. 23:02 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–15 (data_checked). Horisont: GW17–21. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–15 summerer til sesongtotalene for 337 spillere, 19 felt; 346 spillere på lag som har spilt i GW16 er kontrollert mot grunnlaget pluss live-fila
- ✅ Speilet hentet 19.12.2026 18:42 UTC, 4.3 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS
- ⚠️ 43 spillere på lag som har spilt i GW16 avviker fra grunnlaget pluss live-fila — runden er ikke ferdig, og bootstrap og live-fila hentes hver for seg. Brukes ikke i modellen: Valdimarsson bps: sesong -1, runder 0; Valdimarsson expected_goals_conceded: sesong 1.26, runder 1.56; Van den Berg defensive_contribution: sesong 75, runder 76

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.525. Bane: hjemme ×1.101, borte ×0.899.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 38.0 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 300): konstant -0.360; cs +1.020, redninger +0.123
    - DEF (n = 1199): konstant -0.044; mal +1.019, assist +0.503, cs +0.495, dc +0.058
    - MID (n = 1313): konstant +0.011; mal +1.476, assist +0.596, dc +0.062
    - FWD (n = 276): konstant +0.030; mal +1.507, assist +0.228, dc -0.030
  - Gule kort krympes med k = 8.7 kamper mot posisjonssnitt. Strafferedninger per keeper-90: 0.007.

**Begrensninger:**

- Snittet ligger 4–6 % under fasit i tilbaketesten. Avviket sitter hos spillere med lav startandel (under 0,2: 16 % under); faste startere treffer innenfor 1 %. Start- og spillesannsynligheten er kalibrert uten historisk skadestatus, så FPL-status kommer i tillegg — for en flagget spiller telles en del av skaderisikoen to ganger.
- Straffer ligger i xG slik de har falt. Straffeskytterrolle vises i kolonnen «Str», men modelleres ikke separat. Bommet straffe (−2) er ikke med.
- Tilgjengelighet utover neste runde bygger på FPL-status og -nyhet. Returdatoen i nyheten tolkes som første dag spilleren er tilgjengelig. Tolkningen står i flagget.
- Spillere uten telte kamper i grunnlaget (nysignert, skadet hele perioden) får ingen forventning. De må vurderes for hånd.
- I dobbelrunder er minuttfordelingen tilnærmet. En spiller som har byttet klubb i grunnlaget, får rater som blander to roller. Begge deler flagges.
- Modellen forklarer om lag 20 % av variansen i poeng for én runde og 30–40 % over fem. Over fem runder bommer den i snitt med 5,1–5,8 poeng per spiller.

### Lagstyrke (1,00 = snitt)

| Lag | Angrep A | Forsvar D (lavere er bedre) |
|---|---|---|
| MCI | 1.21 | 0.89 |
| ARS | 1.18 | 0.74 |
| BOU | 1.16 | 0.99 |
| BHA | 1.16 | 0.94 |
| MUN | 1.15 | 1.10 |
| LIV | 1.13 | 0.91 |
| BRE | 1.13 | 1.03 |
| CHE | 1.06 | 1.01 |
| NFO | 1.01 | 0.98 |
| AVL | 0.99 | 1.02 |
| CRY | 0.97 | 1.16 |
| LEE | 0.97 | 0.92 |
| NEW | 0.92 | 1.01 |
| FUL | 0.92 | 1.00 |
| SUN | 0.92 | 1.02 |
| EVE | 0.90 | 1.03 |
| TOT | 0.85 | 0.90 |
| IPS | 0.82 | 1.15 |
| COV | 0.80 | 1.11 |
| HUL | 0.80 | 1.04 |

## Troppen (picks GW16)

Bytter gjort etter GW16-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.39 | 3.38 | 3.27 | 3.21 | 3.18 | **16.43** | 16.43 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.11 | 3.23 | 3.26 | 2.96 | 3.04 | **15.61** | 15.60 | 0.00 | 0.00 | 1.00 |  |  | — |
| Silva ★ | BOU | DEF | 5.2 | 3.81 | 3.65 | 4.00 | 3.09 | 4.35 | **18.91** | 18.06 | 0.17 | 0.13 | 1.00 | 11/15 |  | — |
| De Cuyper ★ | BHA | DEF | 5.7 | 3.73 | 3.66 | 4.05 | 3.79 | 3.19 | **18.43** | 16.65 | 0.47 | 0.37 | 1.00 | 0/15 |  | — |
| Muharemović ★ | LEE | DEF | 5.4 | 3.45 | 3.80 | 3.98 | 3.32 | 3.47 | **18.02** | 17.63 | 0.10 | 0.08 | 1.00 | 10/15 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.32 | 3.17 | 2.62 | 3.23 | 3.43 | **15.78** | 15.46 | 0.12 | 0.09 | 1.00 | 8/13 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 2.94 | 3.28 | 3.48 | 2.84 | 2.96 | **15.50** | 15.05 | 0.16 | 0.12 | 1.00 | 4/15 |  | — |
| Gibbs-White ★ | NFO | MID | 8.0 | 4.91 | 4.64 | 5.17 | 5.28 | 4.10 | **24.09** | 23.47 | 0.60 | 0.56 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.26 | 3.98 | 4.86 | 4.50 | 4.02 | **21.63** | 20.25 | 0.55 | 0.48 | 1.00 | 1/15 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.9 | 3.82 | 4.27 | 4.47 | 3.72 | 4.79 | **21.07** | 19.73 | 0.58 | 0.51 | 0.85 | 1/14 | 3 | — |
| Barnes ★ | NEW | MID | 6.5 | 3.95 | 4.13 | 3.63 | 3.73 | 4.03 | **19.49** | 18.03 | 0.44 | 0.37 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.1 | 4.10 | 4.01 | 3.34 | 3.74 | 3.88 | **19.08** | 18.11 | 0.45 | 0.39 | 1.00 | 2/14 | 1 | første straffeskytter (penalties_order 1) |
| Haaland ★ | MCI | FWD | 15.8 | 5.48 | 5.42 | 5.61 | 4.90 | 5.83 | **27.24** | 26.23 | 0.84 | 0.78 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.3 | 4.52 | 4.39 | 5.15 | 4.25 | 5.18 | **23.49** | 22.51 | 0.65 | 0.58 | 1.00 | 0/14 | 2 | — |
| Barry ★ | EVE | FWD | 5.7 | 5.11 | 4.60 | 4.07 | 4.87 | 4.45 | **23.11** | 21.73 | 0.71 | 0.64 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.39 | 3.38 | 3.27 | 3.21 | 3.18 | **16.43** | 16.43 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.11 | 3.23 | 3.26 | 2.96 | 3.04 | **15.61** | 15.60 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.04 | 3.04 | 3.39 | 2.96 | 3.10 | **15.54** | 15.53 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 2.95 | 3.01 | 2.82 | 2.77 | 2.97 | **14.52** | 14.44 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 2.99 | 2.71 | 3.12 | 2.71 | 2.82 | **14.36** | 14.35 | 0.00 | 0.00 | 1.00 |  |  | — |
| Lammens | MUN | GKP | 4.7 | 2.87 | 2.90 | 2.59 | 2.81 | 2.59 | **13.76** | 13.72 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 4.9 | 2.83 | 2.85 | 2.72 | 2.68 | 2.49 | **13.57** | 13.37 | 0.02 | 0.00 | 1.00 |  |  | — |
| Kinsky | TOT | GKP | 4.5 | 2.77 | 2.72 | 2.47 | 2.67 | 2.80 | **13.41** | 13.42 | 0.00 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gabriel | ARS | DEF | 8.3 | 3.83 | 3.75 | 4.53 | 3.82 | 3.89 | **19.82** | 19.25 | 0.16 | 0.13 | 1.00 | 5/15 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 3.81 | 3.65 | 4.00 | 3.09 | 4.35 | **18.91** | 18.06 | 0.17 | 0.13 | 1.00 | 11/15 |  | — |
| De Cuyper ★ | BHA | DEF | 5.7 | 3.73 | 3.66 | 4.05 | 3.79 | 3.19 | **18.43** | 16.65 | 0.47 | 0.37 | 1.00 | 0/15 |  | — |
| Hill | BOU | DEF | 5.9 | 3.72 | 3.54 | 3.87 | 3.01 | 4.21 | **18.35** | 17.74 | 0.14 | 0.10 | 1.00 | 10/15 |  | — |
| Muharemović ★ | LEE | DEF | 5.4 | 3.45 | 3.80 | 3.98 | 3.32 | 3.47 | **18.02** | 17.63 | 0.10 | 0.08 | 1.00 | 10/15 |  | — |
| Jacquet | LIV | DEF | 5.2 | 3.72 | 3.23 | 4.07 | 3.28 | 3.65 | **17.96** | 17.64 | 0.10 | 0.08 | 1.00 | 8/15 |  | — |
| Murillo | NFO | DEF | 5.5 | 3.13 | 3.44 | 3.88 | 4.12 | 2.75 | **17.33** | 16.98 | 0.14 | 0.13 | 1.00 | 10/15 |  | GW17: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) | GW18: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) | GW19: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) | GW20: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) | GW21: tilgjengelig f.o.m. 27.12. (tolket fra FPL-nyhet) |
| Branthwaite | EVE | DEF | 5.5 | 3.86 | 3.19 | 3.09 | 3.49 | 3.42 | **17.05** | 16.35 | 0.10 | 0.07 | 0.98 | 10/14 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Hall | NEW | DEF | 5.2 | 3.30 | 3.63 | 3.00 | 2.87 | 3.67 | **16.48** | 16.28 | 0.15 | 0.13 | 1.00 | 8/15 |  | — |
| Araujo | LIV | DEF | 5.5 | 3.30 | 2.87 | 3.56 | 2.87 | 3.21 | **15.81** | 14.77 | 0.15 | 0.09 | 0.89 | 6/12 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.32 | 3.17 | 2.62 | 3.23 | 3.43 | **15.78** | 15.46 | 0.12 | 0.09 | 1.00 | 8/13 |  | — |
| Van Hecke | TOT | DEF | 5.2 | 3.32 | 3.21 | 2.55 | 3.07 | 3.38 | **15.52** | 14.29 | 0.20 | 0.13 | 1.00 | 4/14 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 2.94 | 3.28 | 3.48 | 2.84 | 2.96 | **15.50** | 15.05 | 0.16 | 0.12 | 1.00 | 4/15 |  | — |
| Elvedi | LEE | DEF | 4.5 | 3.05 | 3.31 | 3.43 | 2.79 | 2.89 | **15.47** | 14.98 | 0.13 | 0.09 | 0.97 | 6/12 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Vuskovic | BHA | DEF | 5.6 | 3.12 | 3.14 | 3.16 | 3.04 | 2.61 | **15.07** | 14.69 | 0.14 | 0.12 | 1.00 | 5/15 |  | — |

### MID

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B.Fernandes | MUN | MID | 11.7 | 5.41 | 5.43 | 4.34 | 5.20 | 4.48 | **24.86** | 22.11 | 0.64 | 0.50 | 0.98 | 1/14 | 1 | første straffeskytter (penalties_order 1) |
| Gibbs-White ★ | NFO | MID | 8.0 | 4.91 | 4.64 | 5.17 | 5.28 | 4.10 | **24.09** | 23.47 | 0.60 | 0.56 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Ødegaard | ARS | MID | 6.7 | 4.41 | 4.01 | 4.86 | 4.40 | 3.98 | **21.66** | 20.05 | 0.55 | 0.46 | 1.00 | 0/15 | 3 | — |
| Groß ★ | BHA | MID | 6.4 | 4.26 | 3.98 | 4.86 | 4.50 | 4.02 | **21.63** | 20.25 | 0.55 | 0.48 | 1.00 | 1/15 | 1 | første straffeskytter (penalties_order 1) |
| Mbeumo | MUN | MID | 7.6 | 4.53 | 4.63 | 3.75 | 4.54 | 3.94 | **21.40** | 19.59 | 0.69 | 0.58 | 0.75 | 0/13 | 2 | — |
| Wirtz | LIV | MID | 8.1 | 4.17 | 3.98 | 4.69 | 3.88 | 4.64 | **21.37** | 20.26 | 0.51 | 0.44 | 1.00 | 0/15 |  | — |
| Tavernier ★ | BOU | MID | 6.9 | 3.82 | 4.27 | 4.47 | 3.72 | 4.79 | **21.07** | 19.73 | 0.58 | 0.51 | 0.85 | 1/14 | 3 | — |
| Rogers | CHE | MID | 8.0 | 4.04 | 4.04 | 4.16 | 3.89 | 4.08 | **20.21** | 19.33 | 0.41 | 0.36 | 1.00 | 1/15 |  | — |
| Barnes ★ | NEW | MID | 6.5 | 3.95 | 4.13 | 3.63 | 3.73 | 4.03 | **19.49** | 18.03 | 0.44 | 0.37 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Palmer | CHE | MID | 9.5 | 3.85 | 3.85 | 3.96 | 3.70 | 3.89 | **19.25** | 18.25 | 0.36 | 0.31 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.1 | 4.10 | 4.01 | 3.34 | 3.74 | 3.88 | **19.08** | 18.11 | 0.45 | 0.39 | 1.00 | 2/14 | 1 | første straffeskytter (penalties_order 1) |
| Rayan | BOU | MID | 6.3 | 3.47 | 3.75 | 3.88 | 3.28 | 4.08 | **18.46** | 17.47 | 0.35 | 0.30 | 1.00 | 1/15 |  | — |
| Szoboszlai | LIV | MID | 6.9 | 3.68 | 3.47 | 4.01 | 3.31 | 3.91 | **18.38** | 17.19 | 0.48 | 0.41 | 0.93 | 1/12 | 1 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Gomez | BHA | MID | 5.0 | 3.64 | 3.46 | 3.98 | 3.75 | 3.42 | **18.25** | 17.12 | 0.36 | 0.30 | 1.00 | 3/15 |  | — |
| Dewsbury-Hall | EVE | MID | 6.7 | 3.93 | 3.54 | 3.24 | 3.73 | 3.48 | **17.92** | 16.57 | 0.33 | 0.27 | 1.00 | 0/15 |  | — |

### FWD

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.8 | 5.48 | 5.42 | 5.61 | 4.90 | 5.83 | **27.24** | 26.23 | 0.84 | 0.78 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.3 | 4.52 | 4.39 | 5.15 | 4.25 | 5.18 | **23.49** | 22.51 | 0.65 | 0.58 | 1.00 | 0/14 | 2 | — |
| Barry ★ | EVE | FWD | 5.7 | 5.11 | 4.60 | 4.07 | 4.87 | 4.45 | **23.11** | 21.73 | 0.71 | 0.64 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Evanilson | BOU | FWD | 6.8 | 3.77 | 4.26 | 4.39 | 3.67 | 4.63 | **20.72** | 19.31 | 0.54 | 0.46 | 1.00 | 0/15 |  | — |
| Calvert-Lewin | LEE | FWD | 6.4 | 4.13 | 4.10 | 4.53 | 4.10 | 3.62 | **20.48** | 19.27 | 0.58 | 0.51 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | 7.1 | 4.19 | 4.08 | 3.72 | 3.77 | 4.42 | **20.18** | 17.85 | 0.63 | 0.48 | 1.00 | 0/14 | 3 | — |
| Havertz | ARS | FWD | 7.4 | 3.47 | 3.16 | 3.78 | 3.50 | 3.14 | **17.06** | 16.44 | 0.44 | 0.39 | 0.83 | 0/13 | 4 | — |
| Thiago | BRE | FWD | 7.8 | 3.33 | 3.26 | 3.89 | 2.55 | 3.37 | **16.41** | 15.61 | 0.65 | 0.58 | 0.68 | 0/12 | 1 | UAVKLART FRAVÆR GW11, GW12, GW13 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Delap | NFO | FWD | 5.3 | 2.88 | 2.74 | 3.06 | 3.13 | 2.55 | **14.37** | 13.45 | 0.45 | 0.38 | 0.79 | 0/12 | 3 | UAVKLART FRAVÆR GW14 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Thomas-Asante | COV | FWD | 5.0 | 3.06 | 2.97 | 2.50 | 2.70 | 2.76 | **13.98** | 12.68 | 0.38 | 0.25 | 0.73 | 1/8 | 5 | rollen endret? start siste 3: 100% mot 53% totalt |

## Uavklart fravær i troppen og valgte spillere

Ingen.

