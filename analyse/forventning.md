# Forventede poeng — generert

*Generert 01.01.2027 kl. 21:20 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–18 (data_checked). Horisont: GW20–24. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–18 summerer til sesongtotalene for 637 spillere, 19 felt; 58 spillere på lag som har spilt i GW19 er kontrollert mot grunnlaget pluss live-fila
- ✅ Speilet hentet 01.01.2027 20:20 UTC, 1.0 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS
- ⚠️ 22 spillere på lag som har spilt i GW19 avviker fra grunnlaget pluss live-fila — runden er ikke ferdig, og bootstrap og live-fila hentes hver for seg. Brukes ikke i modellen: Johnson minutes: sesong 533, runder 538; Pickford minutes: sesong 1631, runder 1636; Pickford bps: sesong 269, runder 270

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.531. Bane: hjemme ×1.072, borte ×0.928.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 18.1 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 359): konstant -0.340; cs +0.979, redninger +0.112
    - DEF (n = 1437): konstant -0.051; mal +0.891, assist +0.475, cs +0.480, dc +0.076
    - MID (n = 1589): konstant +0.009; mal +1.469, assist +0.614, dc +0.090
    - FWD (n = 326): konstant +0.034; mal +1.513, assist +0.279, dc -0.034
  - Gule kort krympes med k = 9.0 kamper mot posisjonssnitt. Strafferedninger per keeper-90: 0.011.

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
| BHA | 1.21 | 0.95 |
| MCI | 1.20 | 0.88 |
| LIV | 1.19 | 0.93 |
| ARS | 1.16 | 0.75 |
| BOU | 1.16 | 0.98 |
| MUN | 1.15 | 1.06 |
| BRE | 1.11 | 1.03 |
| CHE | 1.06 | 1.00 |
| NFO | 1.03 | 0.96 |
| LEE | 1.02 | 0.90 |
| AVL | 1.02 | 1.03 |
| CRY | 0.93 | 1.15 |
| NEW | 0.92 | 1.02 |
| FUL | 0.89 | 1.07 |
| TOT | 0.88 | 0.89 |
| EVE | 0.88 | 1.02 |
| SUN | 0.86 | 1.00 |
| IPS | 0.80 | 1.15 |
| COV | 0.80 | 1.12 |
| HUL | 0.78 | 1.07 |

## Troppen (picks GW19)

Bytter gjort etter GW19-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW20 | GW21 | GW22 | GW23 | GW24 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford ★ | LEE | GKP | 5.3 | 3.16 | 3.22 | 3.14 | 3.23 | 3.01 | **15.76** | 15.75 | 0.00 | 0.00 | 1.00 |  |  | — |
| Tzolakis ★ | HUL | GKP | 4.8 | 3.19 | 3.14 | 3.20 | 3.15 | 3.00 | **15.68** | 15.68 | 0.00 | 0.00 | 1.00 |  |  | — |
| De Cuyper ★ | BHA | DEF | 5.9 | 3.93 | 3.51 | 3.56 | 3.73 | 4.56 | **19.28** | 17.79 | 0.48 | 0.40 | 1.00 | 0/18 |  | — |
| Silva ★ | BOU | DEF | 5.3 | 3.36 | 4.64 | 3.55 | 4.23 | 3.43 | **19.22** | 18.32 | 0.20 | 0.15 | 1.00 | 12/18 |  | — |
| Muharemović ★ | LEE | DEF | 5.6 | 3.26 | 3.45 | 3.42 | 3.63 | 3.18 | **16.93** | 16.58 | 0.09 | 0.07 | 1.00 | 10/18 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.48 | 3.51 | 3.18 | 3.10 | 3.01 | **16.28** | 15.99 | 0.10 | 0.07 | 1.00 | 10/16 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 3.03 | 3.18 | 3.21 | 3.40 | 2.98 | **15.79** | 15.17 | 0.18 | 0.15 | 1.00 | 4/18 |  | — |
| Gibbs-White ★ | NFO | MID | 7.9 | 5.66 | 4.40 | 5.05 | 4.62 | 5.10 | **24.83** | 24.34 | 0.61 | 0.58 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.74 | 4.37 | 4.29 | 4.27 | 4.83 | **22.50** | 21.33 | 0.58 | 0.52 | 1.00 | 1/18 | 1 | første straffeskytter (penalties_order 1) |
| Ødegaard ★ | ARS | MID | 6.9 | 4.48 | 4.23 | 4.35 | 3.62 | 4.00 | **20.69** | 19.33 | 0.50 | 0.43 | 1.00 | 0/18 | 3 | — |
| Barnes ★ | NEW | MID | 6.8 | 4.12 | 4.54 | 3.32 | 4.03 | 3.87 | **19.89** | 18.75 | 0.49 | 0.44 | 1.00 | 0/18 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.0 | 4.06 | 4.01 | 3.62 | 3.61 | 3.72 | **19.02** | 18.16 | 0.45 | 0.40 | 1.00 | 2/16 | 1 | første straffeskytter (penalties_order 1) |
| Haaland ★ | MCI | FWD | 15.9 | 5.21 | 5.89 | 5.19 | 4.82 | 5.51 | **26.62** | 25.76 | 0.83 | 0.78 | 1.00 | 0/18 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.0 | 4.83 | 5.66 | 4.80 | 5.07 | 3.84 | **24.20** | 22.86 | 0.71 | 0.64 | 1.00 | 0/17 | 2 | — |
| João Pedro ★ | CHE | FWD | 7.8 | 3.14 | 3.34 | 2.98 | 3.45 | 3.39 | **16.31** | 14.76 | 0.73 | 0.57 | 0.34 | 0/7 |  | rollen endret? start siste 3: 33% mot 78% totalt |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW20 | GW21 | GW22 | GW23 | GW24 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford ★ | LEE | GKP | 5.3 | 3.16 | 3.22 | 3.14 | 3.23 | 3.01 | **15.76** | 15.75 | 0.00 | 0.00 | 1.00 |  |  | — |
| Tzolakis ★ | HUL | GKP | 4.8 | 3.19 | 3.14 | 3.20 | 3.15 | 3.00 | **15.68** | 15.68 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.01 | 3.23 | 3.14 | 2.61 | 2.75 | **14.74** | 14.73 | 0.00 | 0.00 | 1.00 |  |  | — |
| Kinsky | TOT | GKP | 4.5 | 2.97 | 2.93 | 2.82 | 3.03 | 2.92 | **14.67** | 14.67 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 2.90 | 3.08 | 2.79 | 2.80 | 2.86 | **14.43** | 14.37 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 2.98 | 2.98 | 2.65 | 2.96 | 2.59 | **14.16** | 14.16 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 5.0 | 2.81 | 2.66 | 2.67 | 2.75 | 3.09 | **13.99** | 13.82 | 0.01 | 0.00 | 1.00 |  |  | — |
| Suzuki | AVL | GKP | 5.1 | 2.86 | 2.69 | 2.71 | 2.89 | 2.66 | **13.81** | 13.80 | 0.00 | 0.00 | 1.00 |  |  | UAVKLART FRAVÆR GW1 — telt som ikke-start; før årsaken i context/fravaer.csv |

### DEF

| Spiller | Lag | Pos | Pris | GW20 | GW21 | GW22 | GW23 | GW24 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| De Cuyper ★ | BHA | DEF | 5.9 | 3.93 | 3.51 | 3.56 | 3.73 | 4.56 | **19.28** | 17.79 | 0.48 | 0.40 | 1.00 | 0/18 |  | — |
| Silva ★ | BOU | DEF | 5.3 | 3.36 | 4.64 | 3.55 | 4.23 | 3.43 | **19.22** | 18.32 | 0.20 | 0.15 | 1.00 | 12/18 |  | — |
| Gabriel | ARS | DEF | 8.4 | 3.73 | 3.96 | 3.91 | 2.96 | 3.31 | **17.86** | 17.39 | 0.15 | 0.12 | 1.00 | 5/18 |  | — |
| Van Hecke | TOT | DEF | 5.1 | 3.54 | 3.47 | 3.38 | 3.74 | 3.58 | **17.71** | 16.59 | 0.18 | 0.12 | 1.00 | 6/17 |  | — |
| Branthwaite | EVE | DEF | 5.5 | 3.66 | 3.72 | 3.33 | 2.79 | 3.55 | **17.05** | 16.45 | 0.10 | 0.07 | 0.99 | 12/17 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Muharemović ★ | LEE | DEF | 5.6 | 3.26 | 3.45 | 3.42 | 3.63 | 3.18 | **16.93** | 16.58 | 0.09 | 0.07 | 1.00 | 10/18 |  | — |
| Hill | BOU | DEF | 6.0 | 2.25 | 4.12 | 3.18 | 3.77 | 3.09 | **16.41** | 15.92 | 0.13 | 0.10 | 1.00 | 11/18 |  | GW20: FPL-sjanse 75 % |
| Hall | NEW | DEF | 5.3 | 3.11 | 3.89 | 2.83 | 3.16 | 3.40 | **16.41** | 16.24 | 0.14 | 0.13 | 1.00 | 10/18 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.48 | 3.51 | 3.18 | 3.10 | 3.01 | **16.28** | 15.99 | 0.10 | 0.07 | 1.00 | 10/16 |  | — |
| Jacquet | LIV | DEF | 5.4 | 3.48 | 3.63 | 2.82 | 3.59 | 2.64 | **16.16** | 15.88 | 0.08 | 0.07 | 1.00 | 9/18 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 3.03 | 3.18 | 3.21 | 3.40 | 2.98 | **15.79** | 15.17 | 0.18 | 0.15 | 1.00 | 4/18 |  | — |
| Bogle | LEE | DEF | 5.0 | 3.00 | 3.11 | 3.22 | 3.40 | 2.98 | **15.73** | 14.85 | 0.27 | 0.23 | 0.95 | 1/17 |  | UAVKLART FRAVÆR GW13 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Vuskovic | BHA | DEF | 5.7 | 3.15 | 2.85 | 2.92 | 3.09 | 3.70 | **15.71** | 15.36 | 0.13 | 0.11 | 1.00 | 7/18 |  | — |
| Elvedi | LEE | DEF | 4.6 | 3.09 | 3.19 | 3.14 | 3.29 | 2.86 | **15.58** | 15.17 | 0.13 | 0.10 | 0.99 | 7/15 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Mukiele | SUN | DEF | 5.3 | 3.01 | 2.82 | 3.63 | 2.93 | 3.06 | **15.45** | 14.70 | 0.17 | 0.13 | 0.99 | 8/16 |  | UAVKLART FRAVÆR GW1, GW9 — telt som ikke-start; før årsaken i context/fravaer.csv |

### MID

| Spiller | Lag | Pos | Pris | GW20 | GW21 | GW22 | GW23 | GW24 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B.Fernandes | MUN | MID | 11.8 | 5.92 | 5.22 | 5.24 | 4.98 | 5.37 | **26.73** | 24.48 | 0.72 | 0.61 | 0.99 | 1/17 | 1 | første straffeskytter (penalties_order 1) |
| Gibbs-White ★ | NFO | MID | 7.9 | 5.66 | 4.40 | 5.05 | 4.62 | 5.10 | **24.83** | 24.34 | 0.61 | 0.58 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.74 | 4.37 | 4.29 | 4.27 | 4.83 | **22.50** | 21.33 | 0.58 | 0.52 | 1.00 | 1/18 | 1 | første straffeskytter (penalties_order 1) |
| Mbeumo | MUN | MID | 7.5 | 4.65 | 4.14 | 4.18 | 3.99 | 4.29 | **21.26** | 19.55 | 0.63 | 0.54 | 0.91 | 0/16 | 2 | — |
| Ødegaard ★ | ARS | MID | 6.9 | 4.48 | 4.23 | 4.35 | 3.62 | 4.00 | **20.69** | 19.33 | 0.50 | 0.43 | 1.00 | 0/18 | 3 | — |
| Szoboszlai | LIV | MID | 6.9 | 4.16 | 4.63 | 3.90 | 4.14 | 3.21 | **20.04** | 19.11 | 0.51 | 0.46 | 0.98 | 3/15 | 1 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Barnes ★ | NEW | MID | 6.8 | 4.12 | 4.54 | 3.32 | 4.03 | 3.87 | **19.89** | 18.75 | 0.49 | 0.44 | 1.00 | 0/18 | 1 | første straffeskytter (penalties_order 1) |
| Wirtz | LIV | MID | 8.1 | 3.88 | 4.53 | 3.89 | 4.22 | 3.26 | **19.78** | 18.96 | 0.55 | 0.50 | 0.79 | 0/17 |  | — |
| McGinn | AVL | MID | 5.3 | 3.76 | 4.00 | 3.68 | 4.15 | 3.47 | **19.05** | 18.15 | 0.46 | 0.42 | 0.97 | 1/16 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.0 | 4.06 | 4.01 | 3.62 | 3.61 | 3.72 | **19.02** | 18.16 | 0.45 | 0.40 | 1.00 | 2/16 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier | BOU | MID | 6.6 | 3.46 | 4.33 | 3.57 | 4.16 | 3.47 | **18.99** | 17.92 | 0.56 | 0.50 | 0.65 | 1/16 | 3 | — |
| Gomez | BHA | MID | 5.1 | 3.91 | 3.64 | 3.58 | 3.58 | 3.95 | **18.67** | 17.73 | 0.38 | 0.34 | 1.00 | 4/18 |  | — |
| Dewsbury-Hall | EVE | MID | 6.6 | 3.95 | 3.79 | 3.77 | 3.29 | 3.72 | **18.52** | 17.36 | 0.35 | 0.29 | 1.00 | 0/18 |  | — |
| Rogers | CHE | MID | 8.2 | 3.91 | 3.92 | 3.31 | 3.68 | 3.47 | **18.29** | 17.54 | 0.38 | 0.33 | 1.00 | 1/18 |  | — |
| Neto | CHE | MID | 6.6 | 3.82 | 3.80 | 3.22 | 3.53 | 3.33 | **17.70** | 17.15 | 0.40 | 0.37 | 0.97 | 1/16 |  | — |

### FWD

| Spiller | Lag | Pos | Pris | GW20 | GW21 | GW22 | GW23 | GW24 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.9 | 5.21 | 5.89 | 5.19 | 4.82 | 5.51 | **26.62** | 25.76 | 0.83 | 0.78 | 1.00 | 0/18 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.0 | 4.83 | 5.66 | 4.80 | 5.07 | 3.84 | **24.20** | 22.86 | 0.71 | 0.64 | 1.00 | 0/17 | 2 | — |
| Calvert-Lewin | LEE | FWD | 6.6 | 4.56 | 4.12 | 4.78 | 4.63 | 4.61 | **22.70** | 20.59 | 0.69 | 0.57 | 1.00 | 0/18 | 1 | første straffeskytter (penalties_order 1) |
| Thiago | BRE | FWD | 8.0 | 3.75 | 4.65 | 4.36 | 4.86 | 4.12 | **21.74** | 20.92 | 0.67 | 0.62 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | 7.0 | 4.10 | 4.50 | 4.07 | 4.62 | 3.83 | **21.12** | 19.07 | 0.61 | 0.49 | 1.00 | 0/17 | 3 | — |
| Barry | EVE | FWD | 5.6 | 4.07 | 3.97 | 4.14 | 3.60 | 4.14 | **19.92** | 18.83 | 0.66 | 0.60 | 0.70 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Evanilson | BOU | FWD | 6.5 | 3.51 | 4.26 | 3.51 | 4.05 | 3.37 | **18.70** | 17.57 | 0.53 | 0.47 | 0.79 | 0/17 |  | — |
| Havertz | ARS | FWD | 7.6 | 3.99 | 3.67 | 3.79 | 3.20 | 3.51 | **18.16** | 17.65 | 0.47 | 0.43 | 0.94 | 0/16 | 4 | — |
| João Pedro ★ | CHE | FWD | 7.8 | 3.14 | 3.34 | 2.98 | 3.45 | 3.39 | **16.31** | 14.76 | 0.73 | 0.57 | 0.34 | 0/7 |  | rollen endret? start siste 3: 33% mot 78% totalt |
| Delap | NFO | FWD | 5.3 | 3.59 | 2.88 | 3.26 | 2.99 | 3.28 | **16.00** | 15.16 | 0.46 | 0.40 | 0.93 | 0/15 | 3 | UAVKLART FRAVÆR GW14 — telt som ikke-start; før årsaken i context/fravaer.csv |

## Uavklart fravær i troppen og valgte spillere

Ingen.

