# Forventede poeng — generert

*Generert 26.12.2026 kl. 08:37 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–16 (data_checked). Horisont: GW17–21. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–16 summerer til sesongtotalene for alle 686 spillere, 19 felt
- ✅ Speilet hentet 26.12.2026 02:34 UTC, 6.0 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.533. Bane: hjemme ×1.111, borte ×0.889.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 38.0 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 319): konstant -0.351; cs +1.007, redninger +0.119
    - DEF (n = 1280): konstant -0.045; mal +0.985, assist +0.483, cs +0.484, dc +0.056
    - MID (n = 1400): konstant +0.008; mal +1.450, assist +0.600, dc +0.097
    - FWD (n = 293): konstant +0.031; mal +1.515, assist +0.218, dc -0.031
  - Gule kort krympes med k = 9.3 kamper mot posisjonssnitt. Strafferedninger per keeper-90: 0.009.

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
| MUN | 1.19 | 1.08 |
| BHA | 1.17 | 0.95 |
| ARS | 1.15 | 0.76 |
| BOU | 1.14 | 0.99 |
| LIV | 1.13 | 0.91 |
| BRE | 1.11 | 1.03 |
| CHE | 1.05 | 1.01 |
| NFO | 1.03 | 0.98 |
| LEE | 1.02 | 0.91 |
| AVL | 0.99 | 1.02 |
| CRY | 0.96 | 1.14 |
| NEW | 0.93 | 1.00 |
| FUL | 0.91 | 1.03 |
| EVE | 0.89 | 1.04 |
| SUN | 0.89 | 1.01 |
| TOT | 0.86 | 0.90 |
| IPS | 0.83 | 1.16 |
| COV | 0.80 | 1.10 |
| HUL | 0.78 | 1.04 |

## Troppen (picks GW16)

Bytter gjort etter GW16-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.33 | 3.30 | 3.19 | 3.10 | 3.08 | **16.00** | 16.00 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.17 | 3.29 | 3.32 | 2.99 | 3.05 | **15.82** | 15.81 | 0.00 | 0.00 | 1.00 |  |  | — |
| Silva ★ | BOU | DEF | 5.3 | 3.99 | 3.86 | 4.27 | 3.21 | 4.61 | **19.94** | 18.93 | 0.22 | 0.17 | 1.00 | 11/16 |  | — |
| De Cuyper ★ | BHA | DEF | 5.8 | 3.93 | 3.73 | 4.15 | 3.98 | 3.28 | **19.07** | 17.41 | 0.49 | 0.40 | 1.00 | 0/16 |  | — |
| Muharemović ★ | LEE | DEF | 5.5 | 3.47 | 3.83 | 4.04 | 3.33 | 3.42 | **18.10** | 17.73 | 0.10 | 0.08 | 1.00 | 10/16 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.50 | 3.32 | 2.68 | 3.26 | 3.55 | **16.30** | 15.98 | 0.11 | 0.08 | 1.00 | 9/14 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 3.00 | 3.35 | 3.58 | 2.89 | 2.97 | **15.80** | 15.36 | 0.15 | 0.12 | 1.00 | 4/16 |  | — |
| Gibbs-White ★ | NFO | MID | 8.0 | 4.86 | 4.60 | 5.30 | 5.29 | 4.02 | **24.07** | 23.45 | 0.59 | 0.55 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.39 | 4.00 | 4.88 | 4.56 | 4.02 | **21.85** | 20.56 | 0.56 | 0.50 | 1.00 | 1/16 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.8 | 3.88 | 4.26 | 4.51 | 3.71 | 4.80 | **21.16** | 19.86 | 0.56 | 0.49 | 0.90 | 1/15 | 3 | — |
| Barnes ★ | NEW | MID | 6.6 | 4.16 | 4.32 | 3.75 | 3.79 | 4.27 | **20.27** | 18.90 | 0.46 | 0.39 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.1 | 3.24 | 4.20 | 3.43 | 3.82 | 4.02 | **18.70** | 17.82 | 0.47 | 0.41 | 1.00 | 2/15 | 1 | første straffeskytter (penalties_order 1) | GW17: FPL-sjanse 75 % |
| Haaland ★ | MCI | FWD | 15.9 | 5.63 | 5.59 | 5.81 | 4.93 | 5.99 | **27.94** | 27.02 | 0.87 | 0.81 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.2 | 4.60 | 4.42 | 5.22 | 4.24 | 5.20 | **23.68** | 22.74 | 0.65 | 0.59 | 1.00 | 0/15 | 2 | — |
| Barry ★ | EVE | FWD | 5.7 | 5.15 | 4.60 | 4.00 | 4.84 | 4.35 | **22.94** | 21.56 | 0.67 | 0.60 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.33 | 3.30 | 3.19 | 3.10 | 3.08 | **16.00** | 16.00 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.17 | 3.29 | 3.32 | 2.99 | 3.05 | **15.82** | 15.81 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.09 | 3.07 | 3.41 | 3.00 | 3.11 | **15.69** | 15.68 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 3.11 | 2.81 | 3.20 | 2.80 | 2.90 | **14.81** | 14.81 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 2.98 | 3.01 | 2.80 | 2.72 | 2.98 | **14.48** | 14.41 | 0.00 | 0.00 | 1.00 |  |  | — |
| Lammens | MUN | GKP | 4.7 | 2.93 | 3.00 | 2.60 | 2.85 | 2.59 | **13.97** | 13.93 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 5.0 | 2.93 | 2.91 | 2.77 | 2.76 | 2.55 | **13.93** | 13.74 | 0.01 | 0.00 | 1.00 |  |  | — |
| Kinsky | TOT | GKP | 4.5 | 2.91 | 2.81 | 2.55 | 2.73 | 2.82 | **13.81** | 13.81 | 0.00 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Silva ★ | BOU | DEF | 5.3 | 3.99 | 3.86 | 4.27 | 3.21 | 4.61 | **19.94** | 18.93 | 0.22 | 0.17 | 1.00 | 11/16 |  | — |
| Gabriel | ARS | DEF | 8.3 | 3.73 | 3.66 | 4.43 | 3.75 | 3.77 | **19.34** | 18.79 | 0.15 | 0.13 | 1.00 | 5/16 |  | — |
| De Cuyper ★ | BHA | DEF | 5.8 | 3.93 | 3.73 | 4.15 | 3.98 | 3.28 | **19.07** | 17.41 | 0.49 | 0.40 | 1.00 | 0/16 |  | — |
| Hill | BOU | DEF | 6.0 | 3.71 | 3.53 | 3.90 | 2.94 | 4.20 | **18.28** | 17.71 | 0.15 | 0.11 | 1.00 | 10/16 |  | — |
| Jacquet | LIV | DEF | 5.3 | 3.82 | 3.26 | 4.14 | 3.34 | 3.71 | **18.27** | 17.96 | 0.09 | 0.08 | 1.00 | 9/16 |  | — |
| Muharemović ★ | LEE | DEF | 5.5 | 3.47 | 3.83 | 4.04 | 3.33 | 3.42 | **18.10** | 17.73 | 0.10 | 0.08 | 1.00 | 10/16 |  | — |
| Branthwaite | EVE | DEF | 5.5 | 4.10 | 3.30 | 3.05 | 3.58 | 3.43 | **17.46** | 16.78 | 0.10 | 0.06 | 0.98 | 11/15 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Hall | NEW | DEF | 5.2 | 3.45 | 3.73 | 3.09 | 2.85 | 3.80 | **16.91** | 16.72 | 0.14 | 0.13 | 1.00 | 9/16 |  | — |
| Thomas ★ | COV | DEF | 3.9 | 3.50 | 3.32 | 2.68 | 3.26 | 3.55 | **16.30** | 15.98 | 0.11 | 0.08 | 1.00 | 9/14 |  | — |
| Van Hecke | TOT | DEF | 5.2 | 3.57 | 3.39 | 2.66 | 3.21 | 3.45 | **16.28** | 15.09 | 0.20 | 0.14 | 1.00 | 5/15 |  | — |
| Elvedi | LEE | DEF | 4.5 | 3.15 | 3.41 | 3.55 | 2.83 | 2.87 | **15.81** | 15.34 | 0.13 | 0.09 | 0.98 | 6/13 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Justin ★ | LEE | DEF | 4.6 | 3.00 | 3.35 | 3.58 | 2.89 | 2.97 | **15.80** | 15.36 | 0.15 | 0.12 | 1.00 | 4/16 |  | — |
| Mukiele | SUN | DEF | 5.3 | 3.33 | 2.70 | 3.80 | 3.02 | 2.65 | **15.50** | 14.66 | 0.17 | 0.12 | 0.97 | 8/14 |  | UAVKLART FRAVÆR GW1, GW9 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Bogle | LEE | DEF | 4.9 | 2.86 | 3.24 | 3.58 | 2.86 | 2.86 | **15.39** | 14.46 | 0.30 | 0.24 | 0.90 | 0/15 |  | UAVKLART FRAVÆR GW13 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Pinnock | COV | DEF | 4.5 | 3.28 | 3.07 | 2.45 | 3.01 | 3.27 | **15.09** | 14.95 | 0.06 | 0.05 | 1.00 | 9/14 |  | — |

### MID

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B.Fernandes | MUN | MID | 11.7 | 6.13 | 6.09 | 4.77 | 5.75 | 4.86 | **27.60** | 25.06 | 0.71 | 0.58 | 0.98 | 1/15 | 1 | første straffeskytter (penalties_order 1) |
| Gibbs-White ★ | NFO | MID | 8.0 | 4.86 | 4.60 | 5.30 | 5.29 | 4.02 | **24.07** | 23.45 | 0.59 | 0.55 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Mbeumo | MUN | MID | 7.5 | 4.80 | 4.85 | 3.88 | 4.69 | 4.00 | **22.22** | 20.44 | 0.67 | 0.57 | 0.82 | 0/14 | 2 | — |
| Groß ★ | BHA | MID | 6.4 | 4.39 | 4.00 | 4.88 | 4.56 | 4.02 | **21.85** | 20.56 | 0.56 | 0.50 | 1.00 | 1/16 | 1 | første straffeskytter (penalties_order 1) |
| Wirtz | LIV | MID | 8.1 | 4.25 | 4.01 | 4.76 | 3.89 | 4.67 | **21.58** | 20.51 | 0.50 | 0.44 | 1.00 | 0/16 |  | — |
| Ødegaard | ARS | MID | 6.8 | 4.34 | 4.02 | 4.83 | 4.37 | 3.89 | **21.45** | 19.88 | 0.52 | 0.43 | 1.00 | 0/16 | 3 | — |
| Tavernier ★ | BOU | MID | 6.8 | 3.88 | 4.26 | 4.51 | 3.71 | 4.80 | **21.16** | 19.86 | 0.56 | 0.49 | 0.90 | 1/15 | 3 | — |
| Barnes ★ | NEW | MID | 6.6 | 4.16 | 4.32 | 3.75 | 3.79 | 4.27 | **20.27** | 18.90 | 0.46 | 0.39 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Rogers | CHE | MID | 8.0 | 4.02 | 4.01 | 4.14 | 3.80 | 4.06 | **20.03** | 19.18 | 0.40 | 0.35 | 1.00 | 1/16 |  | — |
| Gomez | BHA | MID | 5.1 | 3.86 | 3.58 | 4.15 | 3.92 | 3.53 | **19.04** | 17.99 | 0.39 | 0.34 | 1.00 | 3/16 |  | — |
| Szoboszlai | LIV | MID | 6.9 | 3.83 | 3.54 | 4.09 | 3.33 | 3.92 | **18.72** | 17.53 | 0.45 | 0.39 | 0.95 | 1/13 | 1 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.1 | 3.24 | 4.20 | 3.43 | 3.82 | 4.02 | **18.70** | 17.82 | 0.47 | 0.41 | 1.00 | 2/15 | 1 | første straffeskytter (penalties_order 1) | GW17: FPL-sjanse 75 % |
| Dewsbury-Hall | EVE | MID | 6.7 | 4.00 | 3.57 | 3.20 | 3.73 | 3.43 | **17.94** | 16.64 | 0.32 | 0.26 | 1.00 | 0/16 |  | — |
| Neto | CHE | MID | 6.6 | 3.64 | 3.59 | 3.67 | 3.36 | 3.56 | **17.80** | 17.14 | 0.38 | 0.35 | 0.95 | 1/14 |  | — |
| Enciso | IPS | MID | 5.5 | 3.94 | 3.81 | 2.88 | 3.91 | 3.14 | **17.67** | 17.18 | 0.41 | 0.37 | 1.00 | 0/16 |  | — |

### FWD

| Spiller | Lag | Pos | Pris | GW17 | GW18 | GW19 | GW20 | GW21 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.9 | 5.63 | 5.59 | 5.81 | 4.93 | 5.99 | **27.94** | 27.02 | 0.87 | 0.81 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.2 | 4.60 | 4.42 | 5.22 | 4.24 | 5.20 | **23.68** | 22.74 | 0.65 | 0.59 | 1.00 | 0/15 | 2 | — |
| Calvert-Lewin | LEE | FWD | 6.5 | 4.69 | 4.62 | 5.25 | 4.64 | 4.02 | **23.21** | 20.92 | 0.70 | 0.58 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 5.15 | 4.60 | 4.00 | 4.84 | 4.35 | **22.94** | 21.56 | 0.67 | 0.60 | 1.00 | 0/16 | 1 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | 7.0 | 4.29 | 4.18 | 3.76 | 3.80 | 4.43 | **20.46** | 18.17 | 0.61 | 0.47 | 1.00 | 0/15 | 3 | — |
| Evanilson | BOU | FWD | 6.7 | 3.74 | 4.14 | 4.33 | 3.60 | 4.55 | **20.37** | 19.01 | 0.52 | 0.44 | 1.00 | 0/16 |  | — |
| Havertz | ARS | FWD | 7.5 | 3.64 | 3.36 | 3.99 | 3.67 | 3.23 | **17.90** | 17.30 | 0.45 | 0.40 | 0.88 | 0/14 | 4 | — |
| Thiago | BRE | FWD | 7.9 | 3.72 | 3.53 | 4.18 | 2.76 | 3.61 | **17.81** | 17.01 | 0.65 | 0.59 | 0.77 | 0/13 | 1 | UAVKLART FRAVÆR GW11, GW12, GW13 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Thomas-Asante | COV | FWD | 5.0 | 3.62 | 3.45 | 2.80 | 3.01 | 3.11 | **16.00** | 14.72 | 0.42 | 0.32 | 0.81 | 1/9 | 5 | rollen endret? start siste 3: 100% mot 56% totalt |
| Delap | NFO | FWD | 5.3 | 3.16 | 2.99 | 3.43 | 3.42 | 2.71 | **15.72** | 14.83 | 0.49 | 0.43 | 0.85 | 0/13 | 3 | UAVKLART FRAVÆR GW14 — telt som ikke-start; før årsaken i context/fravaer.csv |

## Uavklart fravær i troppen og valgte spillere

Ingen.

