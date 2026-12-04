# Forventede poeng — generert

*Generert 04.12.2026 kl. 21:59 UTC av `scripts/forventning.py` fra `fpl-data`. **Rør ikke fila for hånd.** Grunnlag: GW1–13 (data_checked). Horisont: GW14–18. Fraværsfil: context/fravaer.csv.*

## Kontroller

- ✅ Poengregler: alle 13 kategorier i API-ets game_config stemmer med skriptet
- ✅ Rundedata GW1–13 summerer til sesongtotalene for alle 677 spillere, 19 felt
- ✅ Speilet hentet 04.12.2026 19:40 UTC, 2.3 t gammelt ved kjøring
- ✅ Lagstyrke-prior fra context/lagstyrke-prior.csv (ρ = 0.5); opprykksprior brukt for COV, HUL, IPS

## Modell og estimerte parametre

Formelen står i toppen av `scripts/forventning.py`.

- **Faste konstanter** (valgt på 2024/25 og 2025/26, se `scripts/historikk.py`): avtak i startandel 0.7, start- og spillesannsynlighet kalibrert per runde fram (fast starter: P(start) 0.92 i første runde etter grunnlaget, 0.82 i den 7.), krymping av spillerrater mot posisjon og startpris 3 kamper, krymping av DC-treffrate mot posisjonssnitt 4 kamper, CS-faktor 1.046, målfaktor GKP 1.0, DEF 0.799, MID 0.987, FWD 1.001; assistfaktor GKP 1.376, DEF 1.202, MID 1.349, FWD 2.09.
- **Estimert fra sesongens data ved hver kjøring:**
  - Liga-xG per lag og kamp μ = 1.495. Bane: hjemme ×1.091, borte ×0.909.
  - Lagstyrke krympet mot forrige sesong (dempet med ρ = 0.5) med k = 15 kamper (angrep) og 30 (forsvar).
  - Bonus: k = 38.0 kamper for spillerens eget avvik. Koeffisienter per posisjon (konstant, så felt i rekkefølge):
    - GKP (n = 260): konstant -0.309; cs +0.947, redninger +0.106
    - DEF (n = 1035): konstant -0.050; mal +1.024, assist +0.515, cs +0.514, dc +0.081
    - MID (n = 1139): konstant +0.013; mal +1.461, assist +0.584, dc +0.069
    - FWD (n = 244): konstant +0.019; mal +1.578, assist +0.261, dc -0.019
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
| MCI | 1.18 | 0.88 |
| BHA | 1.17 | 0.95 |
| BOU | 1.16 | 0.97 |
| ARS | 1.15 | 0.72 |
| MUN | 1.15 | 1.10 |
| LIV | 1.13 | 0.89 |
| BRE | 1.12 | 1.02 |
| CHE | 1.03 | 1.01 |
| CRY | 1.01 | 1.15 |
| NFO | 1.00 | 0.98 |
| LEE | 1.00 | 0.93 |
| AVL | 0.97 | 1.05 |
| NEW | 0.95 | 1.03 |
| SUN | 0.92 | 1.02 |
| FUL | 0.91 | 0.98 |
| EVE | 0.88 | 1.03 |
| IPS | 0.86 | 1.17 |
| TOT | 0.84 | 0.91 |
| COV | 0.82 | 1.08 |
| HUL | 0.80 | 1.05 |

## Troppen (picks GW13)

Bytter gjort etter GW13-deadline vises ikke.

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford ★ | LEE | GKP | 5.1 | 3.53 | 3.04 | 3.31 | 3.03 | 3.16 | **16.07** | 16.06 | 0.00 | 0.00 | 1.00 |  |  | — |
| Tzolakis ★ | HUL | GKP | 4.7 | 3.25 | 3.40 | 3.10 | 3.09 | 3.12 | **15.97** | 15.97 | 0.00 | 0.00 | 1.00 |  |  | — |
| De Cuyper ★ | BHA | DEF | 5.6 | 3.58 | 4.44 | 4.64 | 3.55 | 3.57 | **19.78** | 17.64 | 0.45 | 0.33 | 1.00 | 0/13 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 4.72 | 3.18 | 4.47 | 3.78 | 3.54 | **19.69** | 18.74 | 0.16 | 0.11 | 1.00 | 10/13 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 4.06 | 2.81 | 3.63 | 3.07 | 3.37 | **16.95** | 16.41 | 0.18 | 0.15 | 1.00 | 4/13 |  | — |
| Van Hecke ★ | TOT | DEF | 5.3 | 3.22 | 3.61 | 2.80 | 3.22 | 3.16 | **16.01** | 14.76 | 0.22 | 0.14 | 1.00 | 4/13 |  | — |
| Thomas ★ | COV | DEF | 4.0 | 2.99 | 3.62 | 2.78 | 3.36 | 3.19 | **15.94** | 15.58 | 0.13 | 0.10 | 1.00 | 7/11 |  | — |
| Gibbs-White ★ | NFO | MID | 7.9 | 5.22 | 4.77 | 5.31 | 4.75 | 4.55 | **24.60** | 23.89 | 0.60 | 0.56 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| B.Fernandes ★ | MUN | MID | 11.6 | 5.78 | 5.06 | 3.70 | 4.95 | 5.04 | **24.52** | 21.32 | 0.60 | 0.43 | 0.95 | 1/12 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.19 | 4.73 | 5.02 | 3.96 | 3.79 | **21.70** | 20.01 | 0.53 | 0.45 | 1.00 | 1/13 | 1 | første straffeskytter (penalties_order 1) |
| Tavernier ★ | BOU | MID | 6.9 | 4.39 | 3.21 | 4.56 | 3.71 | 4.18 | **20.06** | 18.76 | 0.63 | 0.55 | 0.70 | 1/12 | 3 | — |
| E.Le Fée ★ | SUN | MID | 5.6 | 0.00 | 3.53 | 3.97 | 3.41 | 3.50 | **14.42** | 13.14 | 0.52 | 0.44 | 0.70 | 1/12 | 1 | UAVKLART FRAVÆR GW13 — telt som ikke-start; før årsaken i context/fravaer.csv | første straffeskytter (penalties_order 1) | GW14: ute til 13.12. ifølge FPL-nyhet | GW15: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW16: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW17: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) | GW18: tilgjengelig f.o.m. 13.12. (tolket fra FPL-nyhet) |
| Haaland ★ | MCI | FWD | 15.7 | 5.48 | 6.04 | 6.06 | 5.17 | 5.12 | **27.87** | 26.70 | 0.78 | 0.71 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 5.24 | 4.43 | 4.43 | 5.03 | 4.52 | **23.65** | 22.14 | 0.74 | 0.66 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| Evanilson ★ | BOU | FWD | 6.7 | 4.89 | 3.46 | 4.76 | 3.77 | 4.28 | **21.15** | 19.62 | 0.58 | 0.49 | 1.00 | 0/13 |  | — |

## Beste per posisjon (sum over horisonten)

Spillere med minst 180 minutter og status ulik «u». ★ = i troppen. Sortert på sum; «Robust» er samme modell uten spillerens beste xGI-kamp — en følsomhetssjekk, ikke et bedre estimat. Sjekk begge før et bytte. Forskjeller under 2–3 poeng over fem runder er innenfor modellens usikkerhet.

### GKP

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Trafford ★ | LEE | GKP | 5.1 | 3.53 | 3.04 | 3.31 | 3.03 | 3.16 | **16.07** | 16.06 | 0.00 | 0.00 | 1.00 |  |  | — |
| Tzolakis ★ | HUL | GKP | 4.7 | 3.25 | 3.40 | 3.10 | 3.09 | 3.12 | **15.97** | 15.97 | 0.00 | 0.00 | 1.00 |  |  | — |
| Raya | ARS | GKP | 6.2 | 3.39 | 3.11 | 3.06 | 2.95 | 3.04 | **15.54** | 15.53 | 0.00 | 0.00 | 1.00 |  |  | — |
| Horníček | NEW | GKP | 5.0 | 3.30 | 3.12 | 2.93 | 2.92 | 2.99 | **15.25** | 15.17 | 0.00 | 0.00 | 1.00 |  |  | — |
| Verbruggen | BHA | GKP | 4.8 | 2.87 | 3.15 | 3.14 | 2.79 | 2.85 | **14.81** | 14.58 | 0.02 | 0.00 | 1.00 |  |  | — |
| A.Becker | LIV | GKP | 5.5 | 2.82 | 2.98 | 3.15 | 2.93 | 2.68 | **14.57** | 14.56 | 0.00 | 0.00 | 1.00 |  |  | — |
| Suzuki | AVL | GKP | 5.1 | 3.08 | 2.97 | 2.73 | 2.80 | 2.67 | **14.26** | 14.25 | 0.00 | 0.00 | 1.00 |  |  | UAVKLART FRAVÆR GW1 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Kelleher | BRE | GKP | 5.0 | 2.87 | 2.85 | 2.92 | 2.80 | 2.81 | **14.25** | 14.23 | 0.00 | 0.00 | 1.00 |  |  | — |

### DEF

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gabriel | ARS | DEF | 8.1 | 4.26 | 4.06 | 4.12 | 3.83 | 3.85 | **20.11** | 19.51 | 0.18 | 0.15 | 1.00 | 5/13 |  | — |
| De Cuyper ★ | BHA | DEF | 5.6 | 3.58 | 4.44 | 4.64 | 3.55 | 3.57 | **19.78** | 17.64 | 0.45 | 0.33 | 1.00 | 0/13 |  | — |
| Silva ★ | BOU | DEF | 5.2 | 4.72 | 3.18 | 4.47 | 3.78 | 3.54 | **19.69** | 18.74 | 0.16 | 0.11 | 1.00 | 10/13 |  | — |
| Hill | BOU | DEF | 5.8 | 4.51 | 3.09 | 4.26 | 3.66 | 3.36 | **18.88** | 18.16 | 0.11 | 0.06 | 1.00 | 9/13 |  | én kamp (GW2) står for 52% av xGI |
| Jacquet | LIV | DEF | 5.2 | 3.41 | 3.77 | 4.03 | 3.70 | 3.30 | **18.21** | 17.87 | 0.10 | 0.08 | 1.00 | 7/13 |  | — |
| Muharemović | LEE | DEF | 5.3 | 4.28 | 3.07 | 3.88 | 3.31 | 3.63 | **18.17** | 17.66 | 0.09 | 0.06 | 1.00 | 8/13 |  | — |
| Murillo | NFO | DEF | 5.5 | 3.73 | 3.66 | 4.14 | 3.16 | 3.42 | **18.12** | 17.72 | 0.16 | 0.14 | 1.00 | 9/13 |  | — |
| Virgil | LIV | DEF | 6.5 | 3.29 | 3.66 | 3.91 | 3.59 | 3.18 | **17.62** | 17.36 | 0.10 | 0.08 | 1.00 | 7/13 |  | — |
| Hall | NEW | DEF | 5.1 | 3.97 | 3.61 | 2.96 | 3.16 | 3.48 | **17.19** | 16.94 | 0.14 | 0.12 | 1.00 | 7/13 |  | — |
| Justin ★ | LEE | DEF | 4.6 | 4.06 | 2.81 | 3.63 | 3.07 | 3.37 | **16.95** | 16.41 | 0.18 | 0.15 | 1.00 | 4/13 |  | — |
| Vuskovic | BHA | DEF | 5.4 | 3.03 | 3.66 | 3.75 | 3.02 | 3.08 | **16.54** | 16.11 | 0.16 | 0.13 | 1.00 | 4/13 |  | — |
| Branthwaite | EVE | DEF | 5.5 | 3.82 | 2.81 | 3.03 | 3.55 | 2.99 | **16.20** | 15.43 | 0.10 | 0.06 | 0.95 | 8/12 |  | UAVKLART FRAVÆR GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Elvedi | LEE | DEF | 4.5 | 4.00 | 2.72 | 3.42 | 2.85 | 3.09 | **16.08** | 15.49 | 0.14 | 0.09 | 0.94 | 5/10 |  | UAVKLART FRAVÆR GW1, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Van Hecke ★ | TOT | DEF | 5.3 | 3.22 | 3.61 | 2.80 | 3.22 | 3.16 | **16.01** | 14.76 | 0.22 | 0.14 | 1.00 | 4/13 |  | — |
| Thomas ★ | COV | DEF | 4.0 | 2.99 | 3.62 | 2.78 | 3.36 | 3.19 | **15.94** | 15.58 | 0.13 | 0.10 | 1.00 | 7/11 |  | — |

### MID

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Gibbs-White ★ | NFO | MID | 7.9 | 5.22 | 4.77 | 5.31 | 4.75 | 4.55 | **24.60** | 23.89 | 0.60 | 0.56 | 1.00 | 0/12 | 1 | første straffeskytter (penalties_order 1) |
| B.Fernandes ★ | MUN | MID | 11.6 | 5.78 | 5.06 | 3.70 | 4.95 | 5.04 | **24.52** | 21.32 | 0.60 | 0.43 | 0.95 | 1/12 | 1 | første straffeskytter (penalties_order 1) |
| Groß ★ | BHA | MID | 6.4 | 4.19 | 4.73 | 5.02 | 3.96 | 3.79 | **21.70** | 20.01 | 0.53 | 0.45 | 1.00 | 1/13 | 1 | første straffeskytter (penalties_order 1) |
| Barnes | NEW | MID | 6.2 | 4.54 | 4.28 | 3.81 | 3.86 | 4.09 | **20.58** | 18.89 | 0.45 | 0.37 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| Ødegaard | ARS | MID | 6.6 | 3.89 | 4.22 | 4.44 | 4.04 | 3.71 | **20.29** | 18.46 | 0.50 | 0.40 | 1.00 | 0/13 | 3 | — |
| Tavernier ★ | BOU | MID | 6.9 | 4.39 | 3.21 | 4.56 | 3.71 | 4.18 | **20.06** | 18.76 | 0.63 | 0.55 | 0.70 | 1/12 | 3 | — |
| Wirtz | LIV | MID | 7.8 | 4.00 | 4.14 | 4.08 | 3.89 | 3.77 | **19.88** | 18.63 | 0.46 | 0.37 | 1.00 | 0/13 | 4 | — |
| Rogers | CHE | MID | 8.1 | 4.06 | 3.52 | 4.27 | 3.87 | 3.98 | **19.71** | 18.78 | 0.43 | 0.36 | 1.00 | 1/13 |  | — |
| Rayan | BOU | MID | 6.3 | 4.33 | 3.17 | 4.18 | 3.44 | 3.72 | **18.85** | 17.79 | 0.36 | 0.31 | 1.00 | 1/13 |  | — |
| Mbeumo | MUN | MID | 7.7 | 4.03 | 3.78 | 2.91 | 3.98 | 4.14 | **18.85** | 16.95 | 0.66 | 0.53 | 0.49 | 0/11 | 2 | rollen endret? start siste 3: 33% mot 85% totalt |
| Rudoni | COV | MID | 5.0 | 3.84 | 4.04 | 3.42 | 3.77 | 3.70 | **18.77** | 17.61 | 0.43 | 0.36 | 1.00 | 2/12 | 1 | første straffeskytter (penalties_order 1) |
| Palmer | CHE | MID | 9.6 | 3.85 | 3.34 | 4.04 | 3.67 | 3.77 | **18.66** | 17.55 | 0.35 | 0.29 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| Gomez | BHA | MID | 5.1 | 3.59 | 3.95 | 4.12 | 3.40 | 3.29 | **18.36** | 17.01 | 0.34 | 0.27 | 1.00 | 2/13 |  | — |
| Enciso | IPS | MID | 5.5 | 3.49 | 3.99 | 3.34 | 3.78 | 3.75 | **18.36** | 17.78 | 0.44 | 0.40 | 1.00 | 0/13 |  | — |
| McGinn | AVL | MID | 5.5 | 4.01 | 3.45 | 3.23 | 3.39 | 3.27 | **17.34** | 16.18 | 0.44 | 0.38 | 0.82 | 0/11 | 1 | første straffeskytter (penalties_order 1) |

### FWD

| Spiller | Lag | Pos | Pris | GW14 | GW15 | GW16 | GW17 | GW18 | Sum | Robust | xGI/90 | Uten beste | Start | DC | Str | Flagg |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Haaland ★ | MCI | FWD | 15.7 | 5.48 | 6.04 | 6.06 | 5.17 | 5.12 | **27.87** | 26.70 | 0.78 | 0.71 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| Barry ★ | EVE | FWD | 5.7 | 5.24 | 4.43 | 4.43 | 5.03 | 4.52 | **23.65** | 22.14 | 0.74 | 0.66 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| Isak | LIV | FWD | 9.5 | 4.75 | 4.84 | 4.66 | 4.44 | 4.36 | **23.05** | 22.10 | 0.71 | 0.65 | 0.98 | 0/12 | 2 | UAVKLART FRAVÆR GW6 — telt som ikke-start; før årsaken i context/fravaer.csv |
| Evanilson ★ | BOU | FWD | 6.7 | 4.89 | 3.46 | 4.76 | 3.77 | 4.28 | **21.15** | 19.62 | 0.58 | 0.49 | 1.00 | 0/13 |  | — |
| Calvert-Lewin | LEE | FWD | 6.1 | 5.13 | 3.74 | 4.34 | 3.96 | 3.92 | **21.09** | 19.57 | 0.55 | 0.47 | 1.00 | 0/13 | 1 | første straffeskytter (penalties_order 1) |
| N.Jackson | AVL | FWD | 7.2 | 4.54 | 3.81 | 3.59 | 3.72 | 3.60 | **19.26** | 17.82 | 0.49 | 0.41 | 1.00 | 0/12 | 3 | — |
| Havertz | ARS | FWD | 7.4 | 2.73 | 3.11 | 3.36 | 3.13 | 2.88 | **15.21** | 14.66 | 0.42 | 0.37 | 0.65 | 0/11 |  | — |
| Isidor | SUN | FWD | 5.3 | 3.13 | 3.08 | 3.16 | 2.53 | 2.52 | **14.41** | 12.07 | 0.52 | 0.28 | 0.69 | 0/4 |  | UAVKLART FRAVÆR GW7, GW8 — telt som ikke-start; før årsaken i context/fravaer.csv | rollen endret? start siste 3: 100% mot 31% totalt |
| Emersonn | IPS | FWD | 5.4 | 2.61 | 2.95 | 2.57 | 2.86 | 2.84 | **13.83** | 13.07 | 0.41 | 0.34 | 0.85 | 0/12 |  | — |
| Gonzalo | FUL | FWD | 5.7 | 2.65 | 2.97 | 2.63 | 2.96 | 2.60 | **13.81** | 13.13 | 0.48 | 0.41 | 0.55 | 0/11 | 2 | rollen endret? start siste 3: 33% mot 85% totalt |

## Uavklart fravær i troppen og valgte spillere

Telles som ikke-start til årsaken er ført i `context/fravaer.csv`. Slå opp årsaken — ikke gjett.

| Spiller | Lag | Runder |
|---|---|---|
| E.Le Fée | SUN | GW13 |

