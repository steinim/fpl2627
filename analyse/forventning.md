# Forventede poeng — generert

*Generert 28.12.2026 kl. 23:48 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–17 (data_checked). Horisont: GW18–22. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–17 summerer til sesongtotalene for alle 691 spillere, 19 felt
- ✅ Speilet hentet 28.12.2026 19:56 UTC, 3.9 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.525. Bane: hjemme ×1.094, borte ×0.906.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 38.0 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 339): konstant -0.345; cs +0.992, redninger +0.117
    - DEF (n = 1358): konstant -0.049; mal +0.951, assist +0.485, cs +0.480, dc +0.069
    - MID (n = 1494): konstant +0.008; mal +1.465, assist +0.619, dc +0.105
    - FWD (n = 309): konstant +0.039; mal +1.503, assist +0.247, dc -0.039
  - Gule kort krympes med k = 9.8 kamper mot posisjonssnitt. Strafferedninger per keeper-90: 0.009.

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
| MCI | 1.22 | 0.89 |
| BHA | 1.21 | 0.93 |
| LIV | 1.16 | 0.92 |
| MUN | 1.16 | 1.07 |
| BOU | 1.14 | 0.99 |
| ARS | 1.14 | 0.75 |
| BRE | 1.09 | 1.03 |
| CHE | 1.06 | 1.01 |
| NFO | 1.02 | 0.96 |
| LEE | 1.01 | 0.91 |
| AVL | 1.00 | 1.01 |
| CRY | 0.95 | 1.13 |
| NEW | 0.92 | 1.01 |
| FUL | 0.89 | 1.05 |
| EVE | 0.89 | 1.04 |
| SUN | 0.89 | 1.01 |
| TOT | 0.86 | 0.90 |
| IPS | 0.83 | 1.15 |
| COV | 0.80 | 1.11 |
| HUL | 0.80 | 1.06 |

## Troppen (picks GW17)

Bytter gjort etter GW17-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW18 | GW19 | GW20 | GW21 | GW22 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.39 | 3.27 | 3.16 | 3.13 | 3.14 | **16.09** | 16.09 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.41 | 3.40 | 3.05 | 3.12 | 3.07 | **16.05** | 16.04 | 0.00 | 0.00 | 1.00 |  |  | — |
| De Cuyper ★ | BHA | DEF | 5.8 | 3.96 | 4.27 | 4.06 | 3.48 | 3.63 | **19.40** | 17.82 | 0.50 | 0.42 | 1.00 | 0/17 |  | — |
| Silva ★ | BOU | DEF | 5.3 | 3.97 | 4.20 | 3.17 | 4.53 | 3.42 | **19.29** | 18.31 | 0.21 | 0.16 | 1.00 | 11/17 |  | — |
| Muharemović ★ | LEE | DEF | 5.5 | 3.90 | 4.02 | 3.27 | 3.44 | 3.50 | **18.13** | 17.75 | 0.10 | 0.08 | 1.00 | 10/17 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 3.44 | 3.59 | 2.86 | 3.01 | 3.10 | **16.00** | 15.57 | 0.15 | 0.12 | 1.00 | 4/17 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.32 | 2.65 | 3.29 | 3.48 | 3.03 | **15.77** | 15.47 | 0.10 | 0.08 | 1.00 | 9/15 |  | — |
| Gibbs-White ★ | NFO | MID | 7.9 | 4.93 | 5.58 | 5.52 | 4.21 | 5.03 | **25.27** | 24.69 | 0.61 | 0.58 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.21 | 5.02 | 4.68 | 4.19 | 4.25 | **22.36** | 21.12 | 0.57 | 0.51 | 1.00 | 1/17 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.7 | 4.47 | 4.59 | 3.81 | 4.83 | 3.81 | **21.49** | 20.21 | 0.55 | 0.49 | 0.93 | 1/16 | 3 | — |
| Barnes ★ | NEW | MID | 6.7 | 4.41 | 3.92 | 3.94 | 4.39 | 3.19 | **19.85** | 18.63 | 0.47 | 0.42 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.0 | 4.32 | 3.57 | 3.93 | 4.05 | 3.56 | **19.43** | 18.52 | 0.47 | 0.41 | 1.00 | 2/15 | 1 | første straffeskytter (penalties_order 1) |
| Haaland ★ | MCI | FWD | 15.9 | 5.94 | 5.95 | 5.19 | 6.02 | 5.11 | **28.21** | 27.34 | 0.87 | 0.82 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.1 | 4.89 | 5.71 | 4.67 | 5.59 | 4.70 | **25.56** | 24.02 | 0.72 | 0.65 | 1.00 | 0/16 | 2 | — |
| Barry ★ | EVE | FWD | 5.7 | 4.68 | 4.14 | 4.85 | 4.48 | 4.77 | **22.92** | 21.64 | 0.67 | 0.60 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW18 | GW19 | GW20 | GW21 | GW22 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.39 | 3.27 | 3.16 | 3.13 | 3.14 | **16.09** | 16.09 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.41 | 3.40 | 3.05 | 3.12 | 3.07 | **16.05** | 16.04 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.19 | 3.46 | 3.03 | 3.13 | 3.16 | **15.97** | 15.96 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 2.87 | 3.22 | 2.84 | 2.92 | 2.56 | **14.41** | 14.40 | 0.00 | 0.00 | 1.00 |  |  | — |
| Henderson | CRY | GKP | 4.9 | 3.21 | 2.98 | 2.80 | 2.69 | 2.64 | **14.31** | 14.31 | 0.00 | 0.00 | 0.97 |  |  | UAVKLART FRAVÆR GW4, GW5, GW6, GW7, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Horníček | NEW | GKP | 5.0 | 3.07 | 2.83 | 2.74 | 3.00 | 2.67 | **14.31** | 14.24 | 0.00 | 0.00 | 1.00 |  |  | — |
| Kinsky | TOT | GKP | 4.5 | 2.90 | 2.67 | 2.88 | 2.90 | 2.73 | **14.07** | 14.07 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 5.0 | 3.04 | 2.86 | 2.82 | 2.64 | 2.67 | **14.02** | 13.84 | 0.01 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW18 | GW19 | GW20 | GW21 | GW22 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gabriel | ARS | DEF | 8.4 | 3.84 | 4.44 | 3.76 | 3.81 | 3.94 | **19.78** | 19.23 | 0.14 | 0.12 | 1.00 | 5/17 |  | — |
| De Cuyper ★ | BHA | DEF | 5.8 | 3.96 | 4.27 | 4.06 | 3.48 | 3.63 | **19.40** | 17.82 | 0.50 | 0.42 | 1.00 | 0/17 |  | — |
| Silva ★ | BOU | DEF | 5.3 | 3.97 | 4.20 | 3.17 | 4.53 | 3.42 | **19.29** | 18.31 | 0.21 | 0.16 | 1.00 | 11/17 |  | — |
| Muharemović ★ | LEE | DEF | 5.5 | 3.90 | 4.02 | 3.27 | 3.44 | 3.50 | **18.13** | 17.75 | 0.10 | 0.08 | 1.00 | 10/17 |  | — |
| Hill | BOU | DEF | 6.0 | 3.72 | 3.93 | 3.00 | 4.23 | 3.24 | **18.11** | 17.55 | 0.14 | 0.10 | 1.00 | 11/17 |  | — |
| Branthwaite | EVE | DEF | 5.5 | 3.46 | 3.28 | 3.68 | 3.61 | 3.40 | **17.42** | 16.79 | 0.11 | 0.07 | 0.99 | 12/16 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Jacquet | LIV | DEF | 5.3 | 3.29 | 4.11 | 3.37 | 3.67 | 2.80 | **17.25** | 16.94 | 0.09 | 0.07 | 1.00 | 9/17 |  | — |
| Bogle | LEE | DEF | 4.9 | 3.52 | 3.75 | 2.96 | 3.04 | 3.27 | **16.55** | 15.60 | 0.29 | 0.24 | 0.93 | 1/16 |  | UAVKLART FRAVÆR GW13 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Elvedi | LEE | DEF | 4.5 | 3.69 | 3.72 | 2.93 | 3.03 | 3.06 | **16.43** | 15.96 | 0.12 | 0.09 | 0.99 | 7/14 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Van Hecke | TOT | DEF | 5.1 | 3.43 | 2.80 | 3.42 | 3.52 | 3.27 | **16.43** | 15.31 | 0.19 | 0.13 | 1.00 | 6/16 |  | — |
| Hall | NEW | DEF | 5.2 | 3.74 | 3.11 | 2.91 | 3.80 | 2.71 | **16.28** | 16.10 | 0.14 | 0.13 | 1.00 | 9/17 |  | — |
| Mukiele | SUN | DEF | 5.3 | 2.93 | 3.91 | 3.04 | 2.74 | 3.62 | **16.25** | 15.40 | 0.17 | 0.13 | 0.98 | 8/15 |  | UAVKLART FRAVÆR GW1, GW9 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Justin ★ | LEE | DEF | 4.6 | 3.44 | 3.59 | 2.86 | 3.01 | 3.10 | **16.00** | 15.57 | 0.15 | 0.12 | 1.00 | 4/17 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.32 | 2.65 | 3.29 | 3.48 | 3.03 | **15.77** | 15.47 | 0.10 | 0.08 | 1.00 | 9/15 |  | — |
| Murillo | NFO | DEF | 5.5 | 2.89 | 3.40 | 3.60 | 2.43 | 3.00 | **15.33** | 15.03 | 0.14 | 0.12 | 0.79 | 10/16 |  | UAVKLART FRAVÆR GW16 — telt som ikke-start; før årsaken i context/fravaer.csv |

### MID

| Spiller | Lag | Pos | Pris | GW18 | GW19 | GW20 | GW21 | GW22 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B.Fernandes | MUN | MID | 11.7 | 6.13 | 4.81 | 5.73 | 4.87 | 5.12 | **26.66** | 24.25 | 0.70 | 0.57 | 0.99 | 1/16 | 1 | første straffeskytter (penalties_order 1) |
| Gibbs-White ★ | NFO | MID | 7.9 | 4.93 | 5.58 | 5.52 | 4.21 | 5.03 | **25.27** | 24.69 | 0.61 | 0.58 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.21 | 5.02 | 4.68 | 4.19 | 4.25 | **22.36** | 21.12 | 0.57 | 0.51 | 1.00 | 1/17 | 1 | første straffeskytter (penalties_order 1) |
| Ødegaard | ARS | MID | 6.8 | 4.23 | 4.85 | 4.39 | 4.01 | 4.27 | **21.74** | 20.20 | 0.51 | 0.43 | 1.00 | 0/17 | 3 | — |
| Mbeumo | MUN | MID | 7.5 | 4.89 | 3.92 | 4.67 | 4.02 | 4.24 | **21.74** | 19.98 | 0.64 | 0.54 | 0.88 | 0/15 | 2 | — |
| Tavernier ★ | BOU | MID | 6.7 | 4.47 | 4.59 | 3.81 | 4.83 | 3.81 | **21.49** | 20.21 | 0.55 | 0.49 | 0.93 | 1/16 | 3 | — |
| Szoboszlai | LIV | MID | 6.9 | 4.07 | 4.58 | 3.76 | 4.29 | 3.60 | **20.29** | 19.19 | 0.49 | 0.43 | 0.96 | 2/14 | 1 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Barnes ★ | NEW | MID | 6.7 | 4.41 | 3.92 | 3.94 | 4.39 | 3.19 | **19.85** | 18.63 | 0.47 | 0.42 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Rogers | CHE | MID | 8.1 | 4.11 | 4.16 | 3.85 | 4.02 | 3.34 | **19.49** | 18.67 | 0.39 | 0.34 | 1.00 | 1/17 |  | — |
| Rudoni ★ | COV | MID | 5.0 | 4.32 | 3.57 | 3.93 | 4.05 | 3.56 | **19.43** | 18.52 | 0.47 | 0.41 | 1.00 | 2/15 | 1 | første straffeskytter (penalties_order 1) |
| Gomez | BHA | MID | 5.1 | 3.64 | 4.11 | 3.88 | 3.54 | 3.57 | **18.75** | 17.75 | 0.38 | 0.34 | 1.00 | 3/17 |  | — |
| Wirtz | LIV | MID | 8.1 | 3.38 | 4.07 | 3.49 | 4.14 | 3.55 | **18.63** | 17.72 | 0.51 | 0.44 | 0.70 | 0/16 |  | — |
| Dewsbury-Hall | EVE | MID | 6.6 | 3.75 | 3.40 | 3.87 | 3.63 | 3.77 | **18.42** | 17.23 | 0.36 | 0.30 | 1.00 | 0/17 |  | — |
| Neto | CHE | MID | 6.6 | 3.81 | 3.81 | 3.51 | 3.64 | 3.05 | **17.82** | 17.19 | 0.38 | 0.35 | 0.96 | 1/15 |  | — |
| Palmer | CHE | MID | 9.5 | 3.56 | 3.69 | 3.48 | 3.68 | 3.08 | **17.49** | 16.67 | 0.37 | 0.33 | 0.79 | 0/16 | 1 | første straffeskytter (penalties_order 1) |

### FWD

| Spiller | Lag | Pos | Pris | GW18 | GW19 | GW20 | GW21 | GW22 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.9 | 5.94 | 5.95 | 5.19 | 6.02 | 5.11 | **28.21** | 27.34 | 0.87 | 0.82 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.1 | 4.89 | 5.71 | 4.67 | 5.59 | 4.70 | **25.56** | 24.02 | 0.72 | 0.65 | 1.00 | 0/16 | 2 | — |
| Calvert-Lewin | LEE | FWD | 6.5 | 4.76 | 5.16 | 4.56 | 4.02 | 4.84 | **23.34** | 21.02 | 0.67 | 0.54 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 4.68 | 4.14 | 4.85 | 4.48 | 4.77 | **22.92** | 21.64 | 0.67 | 0.60 | 1.00 | 0/17 | 1 | første straffeskytter (penalties_order 1) |
| Thiago | BRE | FWD | 7.9 | 4.62 | 5.19 | 3.47 | 4.38 | 4.10 | **21.76** | 20.80 | 0.62 | 0.57 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | 7.0 | 4.35 | 3.94 | 3.97 | 4.49 | 3.90 | **20.65** | 18.55 | 0.62 | 0.49 | 1.00 | 0/16 | 3 | — |
| Havertz | ARS | FWD | 7.5 | 3.69 | 4.18 | 3.84 | 3.44 | 3.67 | **18.82** | 18.23 | 0.46 | 0.42 | 0.92 | 0/15 | 4 | — |
| João Pedro | CHE | FWD | 7.7 | 2.90 | 4.11 | 3.97 | 4.21 | 3.52 | **18.70** | 16.76 | 0.72 | 0.56 | 0.61 | 0/7 |  | GW18: FPL-sjanse 75 % |
| Evanilson | BOU | FWD | 6.6 | 3.55 | 3.75 | 3.25 | 4.09 | 3.32 | **17.97** | 16.81 | 0.52 | 0.45 | 0.70 | 0/16 |  | — |
| Delap | NFO | FWD | 5.3 | 3.16 | 3.54 | 3.49 | 2.78 | 3.26 | **16.23** | 15.32 | 0.47 | 0.41 | 0.90 | 0/14 | 3 | UAVKLART FRAVÆR GW14 — telt som ikke-start; før årsaken i context/fravaer.csv |

## Uavklart fravær i troppen og valgte spillere

Ingen.

