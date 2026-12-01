# Forventede poeng — generert

*Generert 01.12.2026 kl. 19:12 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–12 (data_checked). Horisont: GW14–18. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–12 summerer til sesongtotalene for alle 675 spillere, 19 felt
- ✅ Speilet hentet 01.12.2026 04:12 UTC, 15.0 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.496. Bane: hjemme ×1.088, borte ×0.912.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 38.0 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 240): konstant -0.316; cs +0.959, redninger +0.108
    - DEF (n = 956): konstant -0.049; mal +1.076, assist +0.518, cs +0.515, dc +0.081
    - MID (n = 1050): konstant +0.007; mal +1.428, assist +0.578, dc +0.059
    - FWD (n = 225): konstant +0.012; mal +1.573, assist +0.285, dc -0.012
  - Gule kort krympes med k = 7.8 kamper mot posisjonssnitt. Strafferedninger per keeper-90: 0.008.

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
| MCI | 1.19 | 0.90 |
| BOU | 1.17 | 0.97 |
| BHA | 1.17 | 0.96 |
| MUN | 1.16 | 1.09 |
| ARS | 1.12 | 0.72 |
| LIV | 1.11 | 0.90 |
| BRE | 1.11 | 1.00 |
| CHE | 1.05 | 1.02 |
| LEE | 1.02 | 0.94 |
| NFO | 1.01 | 0.97 |
| CRY | 1.01 | 1.15 |
| AVL | 0.97 | 1.03 |
| NEW | 0.95 | 1.04 |
| SUN | 0.92 | 1.01 |
| FUL | 0.91 | 1.00 |
| EVE | 0.87 | 1.03 |
| IPS | 0.86 | 1.16 |
| TOT | 0.86 | 0.91 |
| COV | 0.81 | 1.09 |
| HUL | 0.78 | 1.06 |

## Troppen (picks GW12)

Bytter gjort etter GW12-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford ★ | LEE | GKP | 5.1 | 3.48 | 3.08 | 3.30 | 3.07 | 3.21 | **16.14** | 16.13 | 0.00 | 0.00 | 1.00 |  |  | — |
| Tzolakis ★ | HUL | GKP | 4.7 | 3.19 | 3.32 | 3.07 | 3.07 | 3.08 | **15.72** | 15.72 | 0.00 | 0.00 | 1.00 |  |  | — |
| Silva ★ | BOU | DEF | 5.1 | 4.60 | 3.13 | 4.38 | 3.65 | 3.47 | **19.23** | 18.22 | 0.17 | 0.11 | 1.00 | 9/12 |  | — |
| De Cuyper ★ | BHA | DEF | 5.6 | 3.41 | 4.31 | 4.46 | 3.48 | 3.45 | **19.11** | 16.83 | 0.42 | 0.29 | 1.00 | 0/12 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 4.08 | 2.88 | 3.71 | 3.14 | 3.52 | **17.32** | 16.74 | 0.18 | 0.14 | 1.00 | 4/12 |  | — |
| Van Hecke ★ | TOT | DEF | 5.3 | 3.40 | 3.84 | 2.98 | 3.39 | 3.34 | **16.95** | 15.61 | 0.22 | 0.14 | 1.00 | 4/12 |  | — |
| Thomas ★ | COV | DEF | 4.0 | 2.88 | 3.51 | 2.70 | 3.27 | 3.13 | **15.49** | 15.13 | 0.15 | 0.12 | 1.00 | 6/10 |  | — |
| B.Fernandes ★ | MUN | MID | 11.6 | 5.71 | 5.06 | 3.72 | 4.96 | 5.07 | **24.53** | 21.31 | 0.65 | 0.46 | 0.93 | 1/11 | 1 | første straffeskytter (penalties_order 1) |
| Gibbs-White ★ | NFO | MID | 7.8 | 4.95 | 4.52 | 5.07 | 4.54 | 4.40 | **23.47** | 22.68 | 0.59 | 0.54 | 1.00 | 0/11 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.9 | 5.33 | 3.73 | 5.20 | 4.16 | 4.63 | **23.05** | 21.51 | 0.64 | 0.56 | 1.00 | 1/12 | 3 | — |
| Groß ★ | BHA | MID | 6.4 | 4.04 | 4.63 | 4.88 | 3.93 | 3.74 | **21.23** | 19.46 | 0.54 | 0.45 | 1.00 | 1/12 | 1 | første straffeskytter (penalties_order 1) |
| E.Le Fée ★ | SUN | MID | 5.7 | 0.00 | 4.50 | 4.89 | 4.10 | 4.11 | **17.60** | 16.05 | 0.52 | 0.44 | 1.00 | 1/12 | 1 | første straffeskytter (penalties_order 1) | FPL-sjansen gjelder GW13; brukt for GW14 | GW14: ute til 13.12. ifølge FPL-nyhet | GW15: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW16: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW17: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW18: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) |
| Haaland ★ | MCI | FWD | 15.7 | 5.34 | 6.01 | 6.08 | 5.22 | 5.15 | **27.80** | 26.59 | 0.79 | 0.72 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 5.02 | 4.30 | 4.25 | 4.82 | 4.42 | **22.81** | 21.20 | 0.72 | 0.64 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| Evanilson ★ | BOU | FWD | 6.7 | 4.92 | 3.47 | 4.82 | 3.83 | 4.36 | **21.40** | 19.81 | 0.61 | 0.52 | 1.00 | 0/12 |  | — |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford ★ | LEE | GKP | 5.1 | 3.48 | 3.08 | 3.30 | 3.07 | 3.21 | **16.14** | 16.13 | 0.00 | 0.00 | 1.00 |  |  | — |
| Tzolakis ★ | HUL | GKP | 4.7 | 3.19 | 3.32 | 3.07 | 3.07 | 3.08 | **15.72** | 15.72 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.28 | 3.06 | 3.02 | 2.93 | 3.02 | **15.31** | 15.30 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 3.24 | 3.10 | 2.94 | 2.94 | 2.99 | **15.22** | 15.13 | 0.00 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 2.75 | 2.91 | 3.06 | 2.93 | 2.67 | **14.32** | 14.31 | 0.00 | 0.00 | 1.00 |  |  | — |
| Kelleher | BRE | GKP | 5.0 | 2.80 | 2.82 | 2.89 | 2.79 | 2.82 | **14.12** | 14.10 | 0.00 | 0.00 | 1.00 |  |  | — |
| Suzuki | AVL | GKP | 5.1 | 2.99 | 2.94 | 2.70 | 2.78 | 2.68 | **14.09** | 14.08 | 0.00 | 0.00 | 0.99 |  |  | UAVKLART FRAVÆR GW1 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Verbruggen | BHA | GKP | 4.8 | 2.68 | 3.02 | 2.99 | 2.66 | 2.70 | **14.06** | 13.82 | 0.02 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Silva ★ | BOU | DEF | 5.1 | 4.60 | 3.13 | 4.38 | 3.65 | 3.47 | **19.23** | 18.22 | 0.17 | 0.11 | 1.00 | 9/12 |  | — |
| Gabriel | ARS | DEF | 8.1 | 4.01 | 3.85 | 3.89 | 3.67 | 3.73 | **19.15** | 18.46 | 0.15 | 0.11 | 1.00 | 5/12 |  | — |
| De Cuyper ★ | BHA | DEF | 5.6 | 3.41 | 4.31 | 4.46 | 3.48 | 3.45 | **19.11** | 16.83 | 0.42 | 0.29 | 1.00 | 0/12 |  | — |
| Hill | BOU | DEF | 5.7 | 4.39 | 3.05 | 4.18 | 3.54 | 3.30 | **18.45** | 17.70 | 0.12 | 0.06 | 1.00 | 8/12 |  | én kamp (GW2) står for 53% av xGI |
| Muharemović | LEE | DEF | 5.2 | 4.14 | 3.05 | 3.82 | 3.27 | 3.65 | **17.93** | 17.38 | 0.08 | 0.05 | 1.00 | 8/12 |  | — |
| Murillo | NFO | DEF | 5.5 | 3.58 | 3.54 | 4.06 | 3.07 | 3.36 | **17.62** | 17.20 | 0.16 | 0.14 | 1.00 | 8/12 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 4.08 | 2.88 | 3.71 | 3.14 | 3.52 | **17.32** | 16.74 | 0.18 | 0.14 | 1.00 | 4/12 |  | — |
| Virgil | LIV | DEF | 6.4 | 3.19 | 3.56 | 3.81 | 3.60 | 3.16 | **17.32** | 17.04 | 0.09 | 0.08 | 1.00 | 7/12 |  | — |
| Bogle | LEE | DEF | 4.9 | 4.18 | 2.79 | 3.73 | 3.09 | 3.48 | **17.28** | 15.98 | 0.31 | 0.25 | 1.00 | 0/12 |  | FPL-sjansen gjelder GW13; brukt for GW14 | GW14: tilgjengelig f.o.m. 05.12. (tolket fra FPL-nyhet) | GW15: tilgjengelig f.o.m. 05.12. (tolket fra FPL-nyhet) | GW16: tilgjengelig f.o.m. 05.12. (tolket fra FPL-nyhet) | GW17: tilgjengelig f.o.m. 05.12. (tolket fra FPL-nyhet) | GW18: tilgjengelig f.o.m. 05.12. (tolket fra FPL-nyhet) |
| Jacquet | LIV | DEF | 5.2 | 3.14 | 3.51 | 3.75 | 3.55 | 3.11 | **17.07** | 16.75 | 0.08 | 0.06 | 1.00 | 6/12 |  | — |
| Van Hecke ★ | TOT | DEF | 5.3 | 3.40 | 3.84 | 2.98 | 3.39 | 3.34 | **16.95** | 15.61 | 0.22 | 0.14 | 1.00 | 4/12 |  | — |
| Konsa | ARS | DEF | 4.9 | 3.67 | 3.38 | 3.33 | 3.14 | 3.21 | **16.74** | 16.17 | 0.07 | 0.04 | 0.99 | 4/10 |  | UAVKLART FRAVÆR GW1 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Hall | NEW | DEF | 5.1 | 3.79 | 3.49 | 2.88 | 3.07 | 3.38 | **16.60** | 16.33 | 0.14 | 0.12 | 1.00 | 6/12 |  | — |
| Ajer | BRE | DEF | 4.5 | 3.03 | 3.11 | 3.43 | 3.20 | 3.25 | **16.03** | 15.05 | 0.12 | 0.07 | 1.00 | 6/12 |  | — |
| Calafiori | ARS | DEF | 5.8 | 3.31 | 3.21 | 3.26 | 3.06 | 3.08 | **15.91** | 15.18 | 0.23 | 0.19 | 0.93 | 0/11 |  | — |

### MID

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B.Fernandes ★ | MUN | MID | 11.6 | 5.71 | 5.06 | 3.72 | 4.96 | 5.07 | **24.53** | 21.31 | 0.65 | 0.46 | 0.93 | 1/11 | 1 | første straffeskytter (penalties_order 1) |
| Gibbs-White ★ | NFO | MID | 7.8 | 4.95 | 4.52 | 5.07 | 4.54 | 4.40 | **23.47** | 22.68 | 0.59 | 0.54 | 1.00 | 0/11 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.9 | 5.33 | 3.73 | 5.20 | 4.16 | 4.63 | **23.05** | 21.51 | 0.64 | 0.56 | 1.00 | 1/12 | 3 | — |
| Groß ★ | BHA | MID | 6.4 | 4.04 | 4.63 | 4.88 | 3.93 | 3.74 | **21.23** | 19.46 | 0.54 | 0.45 | 1.00 | 1/12 | 1 | første straffeskytter (penalties_order 1) |
| Mbeumo | MUN | MID | 7.7 | 4.49 | 4.09 | 3.10 | 4.13 | 4.25 | **20.05** | 17.79 | 0.62 | 0.48 | 0.70 | 0/11 | 2 | — |
| Ødegaard | ARS | MID | 6.7 | 3.73 | 4.06 | 4.25 | 3.92 | 3.63 | **19.60** | 17.68 | 0.50 | 0.38 | 1.00 | 0/12 | 3 | — |
| Rogers | CHE | MID | 8.2 | 4.01 | 3.51 | 4.20 | 3.88 | 3.96 | **19.55** | 18.59 | 0.43 | 0.36 | 1.00 | 1/12 |  | — |
| Wirtz | LIV | MID | 7.7 | 3.86 | 4.03 | 3.97 | 3.84 | 3.68 | **19.40** | 18.08 | 0.47 | 0.37 | 1.00 | 0/12 | 4 | — |
| Rayan | BOU | MID | 6.3 | 4.31 | 3.16 | 4.19 | 3.45 | 3.75 | **18.85** | 17.75 | 0.37 | 0.32 | 1.00 | 1/12 |  | — |
| McAtee | NFO | MID | 5.5 | 3.86 | 3.64 | 3.91 | 3.57 | 3.52 | **18.51** | 18.08 | 0.29 | 0.27 | 1.00 | 6/12 |  | — |
| Barnes | NEW | MID | 6.1 | 3.98 | 3.80 | 3.39 | 3.50 | 3.65 | **18.32** | 17.23 | 0.37 | 0.33 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| Palmer | CHE | MID | 9.7 | 3.73 | 3.28 | 3.90 | 3.61 | 3.68 | **18.21** | 17.01 | 0.33 | 0.26 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| Gomez | BHA | MID | 5.1 | 3.50 | 3.90 | 4.05 | 3.40 | 3.27 | **18.12** | 16.74 | 0.35 | 0.28 | 1.00 | 2/12 |  | — |
| Barcola | LIV | MID | 8.1 | 3.63 | 3.77 | 3.69 | 3.56 | 3.40 | **18.05** | 16.37 | 0.47 | 0.34 | 0.99 | 0/9 |  | — |
| Rudoni | COV | MID | 5.0 | 3.60 | 3.80 | 3.25 | 3.61 | 3.52 | **17.78** | 16.59 | 0.44 | 0.36 | 0.99 | 1/11 | 1 | første straffeskytter (penalties_order 1) |

### FWD

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.7 | 5.34 | 6.01 | 6.08 | 5.22 | 5.15 | **27.80** | 26.59 | 0.79 | 0.72 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 5.02 | 4.30 | 4.25 | 4.82 | 4.42 | **22.81** | 21.20 | 0.72 | 0.64 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| Isak | LIV | FWD | 9.5 | 4.57 | 4.73 | 4.55 | 4.40 | 4.26 | **22.51** | 21.53 | 0.73 | 0.65 | 0.96 | 0/11 | 2 | UAVKLART FRAVÆR GW6 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Evanilson ★ | BOU | FWD | 6.7 | 4.92 | 3.47 | 4.82 | 3.83 | 4.36 | **21.40** | 19.81 | 0.61 | 0.52 | 1.00 | 0/12 |  | — |
| Calvert-Lewin | LEE | FWD | 6.1 | 5.09 | 3.78 | 4.42 | 3.99 | 4.02 | **21.30** | 19.77 | 0.60 | 0.52 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | 7.3 | 4.52 | 3.83 | 3.62 | 3.78 | 3.66 | **19.40** | 17.89 | 0.52 | 0.42 | 1.00 | 0/11 | 3 | — |
| Havertz | ARS | FWD | 7.4 | 3.27 | 3.64 | 3.82 | 3.52 | 3.22 | **17.46** | 16.79 | 0.42 | 0.38 | 0.93 | 0/11 |  | — |
| Delap | NFO | FWD | 5.3 | 3.55 | 3.21 | 3.52 | 3.24 | 3.10 | **16.62** | 15.28 | 0.41 | 0.32 | 0.99 | 0/10 | 3 | — |
| Gonzalo | FUL | FWD | 5.7 | 3.16 | 3.40 | 2.98 | 3.30 | 2.84 | **15.68** | 14.84 | 0.49 | 0.42 | 0.79 | 0/11 | 2 | — |
| McBurnie | HUL | FWD | 5.6 | 3.08 | 3.20 | 2.85 | 3.08 | 3.11 | **15.33** | 14.06 | 0.32 | 0.24 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |

## Uavklart fravær i troppen og valgte spillere

Ingen.

