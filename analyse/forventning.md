# Forventede poeng — generert

*Generert 10.12.2026 kl. 08:50 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–14 (data_checked). Horisont: GW15–19. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–14 summerer til sesongtotalene for alle 679 spillere, 19 felt
- ✅ Speilet hentet 10.12.2026 08:10 UTC, 0.7 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.497. Bane: hjemme ×1.103, borte ×0.897.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 38.0 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 280): konstant -0.321; cs +0.987, redninger +0.110
    - DEF (n = 1117): konstant -0.048; mal +1.086, assist +0.507, cs +0.505, dc +0.074
    - MID (n = 1224): konstant +0.013; mal +1.474, assist +0.593, dc +0.068
    - FWD (n = 261): konstant +0.018; mal +1.576, assist +0.249, dc -0.018
  - Gule kort krympes med k = 6.9 kamper mot posisjonssnitt. Strafferedninger per keeper-90: 0.007.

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
| MCI | 1.20 | 0.90 |
| BHA | 1.17 | 0.95 |
| MUN | 1.15 | 1.10 |
| ARS | 1.15 | 0.73 |
| BOU | 1.15 | 0.96 |
| BRE | 1.13 | 1.03 |
| LIV | 1.11 | 0.91 |
| CHE | 1.07 | 1.00 |
| NFO | 1.01 | 0.98 |
| CRY | 0.99 | 1.15 |
| LEE | 0.98 | 0.92 |
| AVL | 0.96 | 1.03 |
| NEW | 0.94 | 1.03 |
| FUL | 0.92 | 1.00 |
| EVE | 0.91 | 1.04 |
| SUN | 0.90 | 1.02 |
| TOT | 0.85 | 0.90 |
| IPS | 0.85 | 1.16 |
| COV | 0.81 | 1.08 |
| HUL | 0.79 | 1.04 |

## Troppen (picks GW14)

Bytter gjort etter GW14-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW15 | GW16 | GW17 | GW18 | GW19 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.60 | 3.32 | 3.28 | 3.29 | 3.19 | **16.68** | 16.68 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.07 | 3.35 | 3.04 | 3.16 | 3.20 | **15.82** | 15.81 | 0.00 | 0.00 | 1.00 |  |  | — |
| De Cuyper ★ | BHA | DEF | 5.7 | 4.71 | 4.96 | 3.69 | 3.63 | 4.05 | **21.05** | 18.93 | 0.47 | 0.37 | 1.00 | 0/14 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 3.25 | 4.65 | 3.79 | 3.61 | 4.09 | **19.40** | 18.55 | 0.18 | 0.13 | 1.00 | 10/14 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 2.85 | 3.66 | 3.05 | 3.32 | 3.52 | **16.41** | 15.91 | 0.17 | 0.14 | 1.00 | 4/14 |  | — |
| Thomas ★ | COV | DEF | 4.0 | 3.70 | 2.76 | 3.31 | 3.17 | 2.66 | **15.59** | 15.26 | 0.13 | 0.10 | 1.00 | 7/12 |  | — |
| Van Hecke ★ | TOT | DEF | 5.3 | 3.65 | 2.85 | 3.30 | 3.19 | 2.57 | **15.55** | 14.33 | 0.20 | 0.13 | 1.00 | 4/14 |  | — |
| Gibbs-White ★ | NFO | MID | 8.0 | 4.94 | 5.56 | 4.87 | 4.64 | 5.18 | **25.19** | 24.52 | 0.61 | 0.58 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| B.Fernandes ★ | MUN | MID | 11.6 | 5.35 | 3.88 | 5.24 | 5.29 | 4.27 | **24.03** | 21.27 | 0.64 | 0.48 | 0.96 | 1/13 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.92 | 5.15 | 4.04 | 3.79 | 4.65 | **22.56** | 20.87 | 0.53 | 0.45 | 1.00 | 1/14 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 7.0 | 3.34 | 4.71 | 3.74 | 4.19 | 4.49 | **20.47** | 19.20 | 0.61 | 0.54 | 0.79 | 1/13 | 3 | — |
| E.Le Fée ★ | SUN | MID | 5.6 | 2.48 | 3.04 | 2.72 | 2.90 | 3.37 | **14.52** | 13.24 | 0.52 | 0.44 | 0.49 | 1/12 | 1 | UAVKLART FRAVÆR GW13, GW14 — telt som ikke-start; før årsaken i context/fravaer.csv | rollen endret? start siste 3: 33% mot 86% totalt | første straffeskytter (penalties_order 1) | GW15: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW16: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW17: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW18: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW19: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) |
| Haaland ★ | MCI | FWD | 15.8 | 6.22 | 6.21 | 5.22 | 5.17 | 5.35 | **28.17** | 27.08 | 0.78 | 0.72 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 4.58 | 4.53 | 5.21 | 4.70 | 4.13 | **23.15** | 21.80 | 0.74 | 0.67 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Evanilson ★ | BOU | FWD | 6.8 | 3.51 | 4.81 | 3.73 | 4.22 | 4.43 | **20.71** | 19.29 | 0.56 | 0.48 | 1.00 | 0/14 |  | — |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW15 | GW16 | GW17 | GW18 | GW19 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.60 | 3.32 | 3.28 | 3.29 | 3.19 | **16.68** | 16.68 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.24 | 3.14 | 3.02 | 3.05 | 3.37 | **15.82** | 15.81 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.07 | 3.35 | 3.04 | 3.16 | 3.20 | **15.82** | 15.81 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 3.16 | 3.24 | 3.01 | 2.77 | 3.14 | **15.31** | 15.30 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 3.19 | 2.96 | 2.96 | 3.01 | 2.84 | **14.96** | 14.88 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 4.8 | 3.23 | 3.25 | 2.82 | 2.86 | 2.74 | **14.90** | 14.67 | 0.02 | 0.00 | 1.00 |  |  | — |
| Kelleher | BRE | GKP | 5.0 | 2.98 | 3.06 | 2.91 | 2.90 | 2.87 | **14.72** | 14.70 | 0.00 | 0.00 | 1.00 |  |  | — |
| Donnarumma | MCI | GKP | 5.4 | 2.91 | 3.21 | 2.69 | 2.68 | 2.97 | **14.44** | 14.45 | 0.00 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW15 | GW16 | GW17 | GW18 | GW19 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| De Cuyper ★ | BHA | DEF | 5.7 | 4.71 | 4.96 | 3.69 | 3.63 | 4.05 | **21.05** | 18.93 | 0.47 | 0.37 | 1.00 | 0/14 |  | — |
| Gabriel | ARS | DEF | 8.2 | 4.19 | 4.19 | 3.86 | 3.81 | 4.58 | **20.63** | 20.00 | 0.17 | 0.14 | 1.00 | 5/14 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 3.25 | 4.65 | 3.79 | 3.61 | 4.09 | **19.40** | 18.55 | 0.18 | 0.13 | 1.00 | 10/14 |  | — |
| Murillo | NFO | DEF | 5.5 | 3.81 | 4.25 | 3.23 | 3.51 | 4.01 | **18.81** | 18.42 | 0.15 | 0.13 | 1.00 | 10/14 |  | — |
| Jacquet | LIV | DEF | 5.2 | 3.84 | 3.99 | 3.63 | 3.22 | 3.96 | **18.62** | 18.27 | 0.09 | 0.07 | 1.00 | 7/14 |  | — |
| Muharemović | LEE | DEF | 5.3 | 3.23 | 4.03 | 3.41 | 3.70 | 3.86 | **18.23** | 17.76 | 0.08 | 0.06 | 1.00 | 9/14 |  | — |
| Hill | BOU | DEF | 5.8 | 3.10 | 4.34 | 3.60 | 3.36 | 3.81 | **18.21** | 17.55 | 0.11 | 0.06 | 1.00 | 9/14 |  | — |
| Virgil | LIV | DEF | 6.5 | 2.79 | 3.87 | 3.51 | 3.10 | 3.86 | **17.13** | 16.87 | 0.09 | 0.08 | 1.00 | 7/14 |  | GW15: FPL-sjanse 75 % |
| Vuskovic | BHA | DEF | 5.4 | 3.75 | 3.87 | 3.03 | 3.06 | 3.12 | **16.83** | 16.39 | 0.15 | 0.12 | 1.00 | 4/14 |  | — |
| Elvedi | LEE | DEF | 4.5 | 3.06 | 3.74 | 3.08 | 3.28 | 3.41 | **16.57** | 16.04 | 0.14 | 0.10 | 0.96 | 6/11 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Mukiele | SUN | DEF | 5.3 | 3.58 | 3.57 | 3.06 | 2.65 | 3.57 | **16.43** | 15.32 | 0.13 | 0.08 | 0.95 | 8/12 |  | UAVKLART FRAVÆR GW1, GW9 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Justin ★ | LEE | DEF | 4.6 | 2.85 | 3.66 | 3.05 | 3.32 | 3.52 | **16.41** | 15.91 | 0.17 | 0.14 | 1.00 | 4/14 |  | — |
| Hall | NEW | DEF | 5.2 | 3.68 | 2.94 | 3.21 | 3.52 | 2.90 | **16.26** | 16.04 | 0.15 | 0.13 | 1.00 | 7/14 |  | — |
| Ajer | BRE | DEF | 4.6 | 3.09 | 3.49 | 3.18 | 3.17 | 3.31 | **16.23** | 15.31 | 0.12 | 0.08 | 1.00 | 6/14 |  | — |
| Branthwaite | EVE | DEF | 5.5 | 2.97 | 3.15 | 3.77 | 3.13 | 3.01 | **16.03** | 15.34 | 0.11 | 0.07 | 0.96 | 9/13 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |

### MID

| Spiller | Lag | Pos | Pris | GW15 | GW16 | GW17 | GW18 | GW19 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gibbs-White ★ | NFO | MID | 8.0 | 4.94 | 5.56 | 4.87 | 4.64 | 5.18 | **25.19** | 24.52 | 0.61 | 0.58 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| B.Fernandes ★ | MUN | MID | 11.6 | 5.35 | 3.88 | 5.24 | 5.29 | 4.27 | **24.03** | 21.27 | 0.64 | 0.48 | 0.96 | 1/13 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.92 | 5.15 | 4.04 | 3.79 | 4.65 | **22.56** | 20.87 | 0.53 | 0.45 | 1.00 | 1/14 | 1 | første straffeskytter (penalties_order 1) |
| Ødegaard | ARS | MID | 6.6 | 4.29 | 4.48 | 4.02 | 3.71 | 4.49 | **20.99** | 19.07 | 0.48 | 0.38 | 1.00 | 0/14 | 3 | — |
| Tavernier ★ | BOU | MID | 7.0 | 3.34 | 4.71 | 3.74 | 4.19 | 4.49 | **20.47** | 19.20 | 0.61 | 0.54 | 0.79 | 1/13 | 3 | — |
| Rogers | CHE | MID | 8.0 | 3.63 | 4.39 | 3.94 | 4.01 | 4.18 | **20.14** | 19.27 | 0.43 | 0.37 | 1.00 | 1/14 |  | — |
| Wirtz | LIV | MID | 8.0 | 4.19 | 4.09 | 3.85 | 3.71 | 4.29 | **20.13** | 18.89 | 0.44 | 0.36 | 1.00 | 0/14 |  | — |
| Barnes | NEW | MID | 6.4 | 4.33 | 3.86 | 3.97 | 4.14 | 3.64 | **19.94** | 18.43 | 0.45 | 0.38 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni | COV | MID | 5.1 | 4.41 | 3.64 | 4.05 | 4.00 | 3.35 | **19.46** | 18.46 | 0.47 | 0.41 | 1.00 | 2/13 | 1 | første straffeskytter (penalties_order 1) |
| Palmer | CHE | MID | 9.5 | 3.46 | 4.18 | 3.75 | 3.81 | 3.97 | **19.16** | 18.14 | 0.37 | 0.32 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Mbeumo | MUN | MID | 7.7 | 3.98 | 3.05 | 4.16 | 4.29 | 3.54 | **19.02** | 17.22 | 0.64 | 0.52 | 0.64 | 0/12 | 2 | rollen endret? start siste 3: 33% mot 86% totalt |
| Gomez | BHA | MID | 5.1 | 4.09 | 4.22 | 3.46 | 3.29 | 3.82 | **18.87** | 17.51 | 0.34 | 0.28 | 1.00 | 2/14 |  | — |
| Rayan | BOU | MID | 6.3 | 3.22 | 4.24 | 3.42 | 3.69 | 3.89 | **18.45** | 17.46 | 0.36 | 0.31 | 1.00 | 1/14 |  | — |
| Szoboszlai | LIV | MID | 6.9 | 3.82 | 3.65 | 3.39 | 3.24 | 3.71 | **17.80** | 16.54 | 0.46 | 0.39 | 0.90 | 1/11 | 1 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Dewsbury-Hall | EVE | MID | 6.7 | 3.50 | 3.48 | 3.93 | 3.55 | 3.23 | **17.70** | 16.38 | 0.35 | 0.28 | 1.00 | 0/14 |  | — |

### FWD

| Spiller | Lag | Pos | Pris | GW15 | GW16 | GW17 | GW18 | GW19 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.8 | 6.22 | 6.21 | 5.22 | 5.17 | 5.35 | **28.17** | 27.08 | 0.78 | 0.72 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Isak | LIV | FWD | 9.4 | 4.91 | 4.69 | 4.38 | 4.26 | 4.94 | **23.17** | 22.21 | 0.68 | 0.62 | 0.98 | 0/13 | 2 | UAVKLART FRAVÆR GW6 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Barry ★ | EVE | FWD | 5.7 | 4.58 | 4.53 | 5.21 | 4.70 | 4.13 | **23.15** | 21.80 | 0.74 | 0.67 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Calvert-Lewin | LEE | FWD | 6.3 | 3.93 | 4.60 | 4.03 | 3.98 | 4.47 | **21.00** | 19.64 | 0.58 | 0.51 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Evanilson ★ | BOU | FWD | 6.8 | 3.51 | 4.81 | 3.73 | 4.22 | 4.43 | **20.71** | 19.29 | 0.56 | 0.48 | 1.00 | 0/14 |  | — |
| N.Jackson | AVL | FWD | 7.1 | 3.69 | 3.43 | 3.59 | 3.53 | 3.20 | **17.44** | 16.21 | 0.48 | 0.40 | 1.00 | 0/13 | 3 | — |
| Havertz | ARS | FWD | 7.4 | 3.27 | 3.49 | 3.17 | 2.94 | 3.53 | **16.40** | 15.76 | 0.39 | 0.35 | 0.75 | 0/12 |  | — |
| Isidor | SUN | FWD | 5.3 | 3.56 | 3.56 | 2.78 | 2.71 | 2.82 | **15.44** | 13.01 | 0.47 | 0.27 | 0.78 | 0/5 |  | UAVKLART FRAVÆR GW7, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | rollen endret? start siste 3: 100% mot 36% totalt |
| Thiago | BRE | FWD | 7.7 | 2.42 | 3.00 | 2.95 | 2.89 | 3.54 | **14.80** | 14.01 | 0.66 | 0.59 | 0.54 | 0/11 | 1 | UAVKLART FRAVÆR GW11, GW12, GW13 — telt som ikke-start; før årsaken i context/fravaer.csv | rollen endret? start siste 3: 33% mot 79% totalt | første straffeskytter (penalties_order 1) |
| Muniz | FUL | FWD | 5.3 | 3.80 | 2.81 | 2.96 | 2.38 | 2.37 | **14.33** | 13.71 | 0.58 | 0.50 | 0.77 | 0/4 | 1 | UAVKLART FRAVÆR GW2, GW7 — telt som ikke-start; før årsaken i context/fravaer.csv | rollen endret? start siste 3: 100% mot 29% totalt | første straffeskytter (penalties_order 1) |

## Uavklart fravær i troppen og valgte spillere

Telles som ikke-start til årsaken er ført i `context/fravaer.csv`. Slå opp årsaken — ikke gjett.

| Spiller | Lag | Runder |
|---|---|---|
| E.Le Fée | SUN | GW13 GW14 |

