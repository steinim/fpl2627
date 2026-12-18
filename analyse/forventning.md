# Forventede poeng — generert

*Generert 18.12.2026 kl. 15:05 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–15 (data_checked). Horisont: GW16–20. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–15 summerer til sesongtotalene for alle 683 spillere, 19 felt
- ✅ Speilet hentet 18.12.2026 14:52 UTC, 0.2 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS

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

## Troppen (picks GW15)

Bytter gjort etter GW15-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW16 | GW17 | GW18 | GW19 | GW20 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.49 | 3.39 | 3.38 | 3.27 | 3.21 | **16.74** | 16.74 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.45 | 3.11 | 3.23 | 3.26 | 2.96 | **16.01** | 16.00 | 0.00 | 0.00 | 1.00 |  |  | — |
| De Cuyper ★ | BHA | DEF | 5.7 | 5.08 | 3.73 | 3.66 | 4.05 | 3.79 | **20.31** | 18.37 | 0.47 | 0.37 | 1.00 | 0/15 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 4.77 | 3.81 | 3.65 | 4.00 | 3.09 | **19.32** | 18.47 | 0.17 | 0.13 | 1.00 | 11/15 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 2.73 | 2.94 | 3.28 | 3.48 | 2.84 | **15.27** | 14.80 | 0.16 | 0.12 | 1.00 | 4/15 |  | GW16: FPL-sjanse 75 % |
| Thomas ★ | COV | DEF | 3.9 | 2.78 | 3.32 | 3.17 | 2.62 | 3.23 | **15.12** | 14.81 | 0.12 | 0.09 | 1.00 | 8/13 |  | — |
| Van Hecke ★ | TOT | DEF | 5.3 | 1.54 | 2.53 | 2.57 | 2.11 | 2.59 | **11.33** | 10.42 | 0.20 | 0.13 | 0.70 | 4/14 |  | UAVKLART FRAVÆR GW15 — telt som ikke-start; før årsaken i context/fravaer.csv | GW16: FPL-sjanse 75 % |
| Gibbs-White ★ | NFO | MID | 8.0 | 5.62 | 4.91 | 4.64 | 5.17 | 5.28 | **25.62** | 24.94 | 0.60 | 0.56 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.3 | 5.46 | 4.26 | 3.98 | 4.86 | 4.50 | **23.06** | 21.56 | 0.55 | 0.48 | 1.00 | 1/15 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.9 | 4.91 | 3.82 | 4.27 | 4.47 | 3.72 | **21.19** | 19.85 | 0.58 | 0.51 | 0.85 | 1/14 | 3 | — |
| Barnes ★ | NEW | MID | 6.5 | 3.89 | 3.95 | 4.13 | 3.63 | 3.73 | **19.35** | 17.92 | 0.44 | 0.37 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Rudoni ★ | COV | MID | 5.1 | 3.75 | 4.10 | 4.01 | 3.34 | 3.74 | **18.95** | 18.00 | 0.45 | 0.39 | 1.00 | 2/14 | 1 | første straffeskytter (penalties_order 1) |
| Haaland ★ | MCI | FWD | 15.8 | 6.64 | 5.48 | 5.42 | 5.61 | 4.90 | **28.05** | 27.01 | 0.84 | 0.78 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 4.52 | 5.11 | 4.60 | 4.07 | 4.87 | **23.17** | 21.80 | 0.71 | 0.64 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.3 | 4.82 | 4.52 | 4.39 | 5.15 | 4.25 | **23.13** | 22.18 | 0.65 | 0.58 | 1.00 | 0/14 | 2 | — |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW16 | GW17 | GW18 | GW19 | GW20 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tzolakis ★ | HUL | GKP | 4.7 | 3.49 | 3.39 | 3.38 | 3.27 | 3.21 | **16.74** | 16.74 | 0.00 | 0.00 | 1.00 |  |  | — |
| Trafford ★ | LEE | GKP | 5.2 | 3.45 | 3.11 | 3.23 | 3.26 | 2.96 | **16.01** | 16.00 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.17 | 3.04 | 3.04 | 3.39 | 2.96 | **15.60** | 15.59 | 0.00 | 0.00 | 1.00 |  |  | — |
| Kelleher | BRE | GKP | 5.0 | 3.22 | 3.06 | 3.02 | 2.98 | 2.75 | **15.04** | 15.02 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 3.24 | 2.99 | 2.71 | 3.12 | 2.71 | **14.78** | 14.77 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 2.99 | 2.95 | 3.01 | 2.82 | 2.77 | **14.53** | 14.46 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 4.9 | 3.33 | 2.83 | 2.85 | 2.72 | 2.68 | **14.40** | 14.19 | 0.02 | 0.00 | 1.00 |  |  | — |
| Donnarumma | MCI | GKP | 5.4 | 3.21 | 2.68 | 2.66 | 2.92 | 2.50 | **13.96** | 13.96 | 0.00 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW16 | GW17 | GW18 | GW19 | GW20 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| De Cuyper ★ | BHA | DEF | 5.7 | 5.08 | 3.73 | 3.66 | 4.05 | 3.79 | **20.31** | 18.37 | 0.47 | 0.37 | 1.00 | 0/15 |  | — |
| Gabriel | ARS | DEF | 8.3 | 4.15 | 3.83 | 3.75 | 4.53 | 3.82 | **20.08** | 19.47 | 0.16 | 0.13 | 1.00 | 5/15 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 4.77 | 3.81 | 3.65 | 4.00 | 3.09 | **19.32** | 18.47 | 0.17 | 0.13 | 1.00 | 11/15 |  | — |
| Hill | BOU | DEF | 5.9 | 4.62 | 3.72 | 3.54 | 3.87 | 3.01 | **18.76** | 18.14 | 0.14 | 0.10 | 1.00 | 10/15 |  | — |
| Muharemović | LEE | DEF | 5.4 | 4.18 | 3.45 | 3.80 | 3.98 | 3.32 | **18.73** | 18.30 | 0.10 | 0.08 | 1.00 | 10/15 |  | — |
| Jacquet | LIV | DEF | 5.2 | 4.11 | 3.72 | 3.23 | 4.07 | 3.28 | **18.42** | 18.11 | 0.10 | 0.08 | 1.00 | 8/15 |  | — |
| Branthwaite | EVE | DEF | 5.5 | 3.30 | 3.86 | 3.19 | 3.09 | 3.49 | **16.93** | 16.23 | 0.10 | 0.07 | 0.98 | 10/14 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Vuskovic | BHA | DEF | 5.5 | 4.03 | 3.12 | 3.14 | 3.16 | 3.04 | **16.49** | 16.07 | 0.14 | 0.12 | 1.00 | 5/15 |  | — |
| Elvedi | LEE | DEF | 4.5 | 3.85 | 3.05 | 3.31 | 3.43 | 2.79 | **16.43** | 15.90 | 0.13 | 0.09 | 0.97 | 6/12 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Araujo | LIV | DEF | 5.5 | 3.68 | 3.30 | 2.87 | 3.56 | 2.87 | **16.29** | 15.27 | 0.15 | 0.09 | 0.89 | 6/12 |  | — |
| Mukiele | SUN | DEF | 5.3 | 3.77 | 3.17 | 2.70 | 3.63 | 2.93 | **16.20** | 15.20 | 0.16 | 0.11 | 0.96 | 8/13 |  | UAVKLART FRAVÆR GW1, GW9 — telt som ikke-start; før årsaken i context/fravaer.csv |
| N.Williams | NFO | DEF | 4.8 | 3.64 | 2.57 | 2.89 | 3.34 | 3.59 | **16.03** | 15.53 | 0.17 | 0.14 | 1.00 | 2/15 |  | — |
| Hall | NEW | DEF | 5.2 | 3.10 | 3.30 | 3.63 | 3.00 | 2.87 | **15.91** | 15.71 | 0.15 | 0.13 | 1.00 | 8/15 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 2.73 | 2.94 | 3.28 | 3.48 | 2.84 | **15.27** | 14.80 | 0.16 | 0.12 | 1.00 | 4/15 |  | GW16: FPL-sjanse 75 % |
| Calafiori | ARS | DEF | 5.6 | 3.06 | 2.86 | 2.83 | 3.46 | 2.93 | **15.14** | 14.47 | 0.21 | 0.17 | 0.83 | 0/13 |  | UAVKLART FRAVÆR GW13 — telt som ikke-start; før årsaken i context/fravaer.csv |

### MID

| Spiller | Lag | Pos | Pris | GW16 | GW17 | GW18 | GW19 | GW20 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gibbs-White ★ | NFO | MID | 8.0 | 5.62 | 4.91 | 4.64 | 5.17 | 5.28 | **25.62** | 24.94 | 0.60 | 0.56 | 1.00 | 0/14 | 1 | første straffeskytter (penalties_order 1) |
| B.Fernandes | MUN | MID | 11.7 | 4.07 | 5.41 | 5.43 | 4.34 | 5.20 | **24.46** | 21.80 | 0.64 | 0.50 | 0.98 | 1/14 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.3 | 5.46 | 4.26 | 3.98 | 4.86 | 4.50 | **23.06** | 21.56 | 0.55 | 0.48 | 1.00 | 1/15 | 1 | første straffeskytter (penalties_order 1) |
| Ødegaard | ARS | MID | 6.7 | 4.94 | 4.41 | 4.01 | 4.86 | 4.40 | **22.62** | 20.89 | 0.55 | 0.46 | 1.00 | 0/15 | 3 | — |
| Tavernier ★ | BOU | MID | 6.9 | 4.91 | 3.82 | 4.27 | 4.47 | 3.72 | **21.19** | 19.85 | 0.58 | 0.51 | 0.85 | 1/14 | 3 | — |
| Wirtz | LIV | MID | 8.1 | 4.46 | 4.17 | 3.98 | 4.69 | 3.88 | **21.19** | 20.12 | 0.51 | 0.44 | 1.00 | 0/15 |  | — |
| Mbeumo | MUN | MID | 7.6 | 3.33 | 4.53 | 4.63 | 3.75 | 4.54 | **20.78** | 19.06 | 0.69 | 0.58 | 0.75 | 0/13 | 2 | — |
| Rogers | CHE | MID | 8.0 | 4.44 | 4.04 | 4.04 | 4.16 | 3.89 | **20.57** | 19.66 | 0.41 | 0.36 | 1.00 | 1/15 |  | — |
| Palmer | CHE | MID | 9.5 | 4.23 | 3.85 | 3.85 | 3.96 | 3.70 | **19.59** | 18.56 | 0.36 | 0.31 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Barnes ★ | NEW | MID | 6.5 | 3.89 | 3.95 | 4.13 | 3.63 | 3.73 | **19.35** | 17.92 | 0.44 | 0.37 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Gomez | BHA | MID | 5.0 | 4.46 | 3.64 | 3.46 | 3.98 | 3.75 | **19.29** | 18.06 | 0.36 | 0.30 | 1.00 | 3/15 |  | — |
| Rudoni ★ | COV | MID | 5.1 | 3.75 | 4.10 | 4.01 | 3.34 | 3.74 | **18.95** | 18.00 | 0.45 | 0.39 | 1.00 | 2/14 | 1 | første straffeskytter (penalties_order 1) |
| Rayan | BOU | MID | 6.3 | 4.38 | 3.47 | 3.75 | 3.88 | 3.28 | **18.75** | 17.75 | 0.35 | 0.30 | 1.00 | 1/15 |  | — |
| Szoboszlai | LIV | MID | 6.9 | 4.02 | 3.68 | 3.47 | 4.01 | 3.31 | **18.49** | 17.32 | 0.48 | 0.41 | 0.93 | 1/12 | 1 | UAVKLART FRAVÆR GW6, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Dewsbury-Hall | EVE | MID | 6.7 | 3.54 | 3.93 | 3.54 | 3.24 | 3.73 | **17.97** | 16.63 | 0.33 | 0.27 | 1.00 | 0/15 |  | — |

### FWD

| Spiller | Lag | Pos | Pris | GW16 | GW17 | GW18 | GW19 | GW20 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.8 | 6.64 | 5.48 | 5.42 | 5.61 | 4.90 | **28.05** | 27.01 | 0.84 | 0.78 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 4.52 | 5.11 | 4.60 | 4.07 | 4.87 | **23.17** | 21.80 | 0.71 | 0.64 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) |
| Isak ★ | LIV | FWD | 9.3 | 4.82 | 4.52 | 4.39 | 5.15 | 4.25 | **23.13** | 22.18 | 0.65 | 0.58 | 1.00 | 0/14 | 2 | — |
| Evanilson | BOU | FWD | 6.7 | 4.92 | 3.77 | 4.26 | 4.39 | 3.67 | **21.01** | 19.59 | 0.54 | 0.46 | 1.00 | 0/15 |  | — |
| Calvert-Lewin | LEE | FWD | 6.4 | 3.56 | 4.13 | 4.10 | 4.53 | 4.10 | **20.42** | 19.19 | 0.58 | 0.51 | 1.00 | 0/15 | 1 | første straffeskytter (penalties_order 1) | GW16: FPL-sjanse 75 % |
| N.Jackson | AVL | FWD | 7.1 | 4.03 | 4.19 | 4.08 | 3.72 | 3.77 | **19.79** | 17.55 | 0.63 | 0.48 | 1.00 | 0/14 | 3 | — |
| Havertz | ARS | FWD | 7.4 | 3.85 | 3.47 | 3.16 | 3.78 | 3.50 | **17.76** | 17.11 | 0.44 | 0.39 | 0.83 | 0/13 | 4 | — |
| Thiago | BRE | FWD | 7.7 | 3.46 | 3.33 | 3.26 | 3.89 | 2.55 | **16.50** | 15.70 | 0.65 | 0.58 | 0.68 | 0/12 | 1 | UAVKLART FRAVÆR GW11, GW12, GW13 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) |
| Delap | NFO | FWD | 5.3 | 3.13 | 2.88 | 2.74 | 3.06 | 3.13 | **14.95** | 13.96 | 0.45 | 0.38 | 0.79 | 0/12 | 3 | UAVKLART FRAVÆR GW14 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Isidor | SUN | FWD | 5.3 | 3.08 | 3.09 | 2.99 | 3.07 | 2.73 | **14.95** | 12.98 | 0.57 | 0.38 | 0.85 | 0/6 |  | UAVKLART FRAVÆR GW7, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | rollen endret? start siste 3: 100% mot 40% totalt | GW16: FPL-sjanse 75 % |

## Uavklart fravær i troppen og valgte spillere

Telles som ikke-start til årsaken er ført i `context/fravaer.csv`. Slå opp årsaken — ikke gjett.

| Spiller | Lag | Runder |
|---|---|---|
| Van Hecke | TOT | GW15 |

