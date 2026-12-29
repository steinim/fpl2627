# Status — det som ikke ligger i `fpl-data`

*Sist oppdatert: 29. desember 2026, før GW18-fristen — GW17 låst; Free Hit aktiv i GW18; troppen satt i appen kl. 11:10 med Fernandes (C).*

**Regel for fila:** maks én skjermside. Ingenting som kan leses fra speilet kopieres hit. Fila oppdateres i samme økt som en beslutning tas, via PR.

## Hvor status ligger

| Hva | Kilde |
|---|---|
| Tropp, kaptein, poeng, rank | `fpl-data`: `entry/picks/gw{n}.csv`, `entry/history.csv` |
| Bank, frikjøp, salgspriser | `analyse/bytter.md` (kontrollert mot historikken ved hver kjøring) |
| Forventede poeng | `analyse/forventning.md` |
| Kampprogram og datoer | `04` (generert blokk), `fixtures2627.csv` |

## Roller

Claude foreslår og begrunner bytter, kaptein og chips. Laget diskuteres med brukeren før noe endres (brukeren 17.12.). Brukeren utfører i appen. Fullmakten til å pushe og merge uten godkjenning gjelder repoet, ikke laget.

## Chips

| Chip | Status |
|---|---|
| Triple Captain 1 | Brukt GW5 (Haaland, 6 × 3 = 18) |
| Wildcard 1 | Spilt GW12 (besluttet 26.11.) |
| Free Hit 1 | Brukt i GW18 (aktivert 28.12.) |
| Bench Boost 1 | Brukt GW16 |

**Frist for Free Hit: GW19-deadline, fredag 1. januar kl. 19:30 norsk tid** (`2027-01-01T18:30:00Z`, `fpl-data/events.csv` og `analyse/bytter.md`; rettet 11.12. — sto som «lørdag 2. januar kl. 14:30», som ikke stemmer med speilet: GW19 åpner med Leeds–Everton fredag 1.1. 20:00 UK). Én chip per runde, så de tre trenger tre ulike runder blant GW11–19.

**Plan, 26.11.:**
- **Wildcard:** spilt GW12. +6,99 mot beste plan over GW12–16 (robust +7,31); samme chip i GW13 ga +3,73.
- **Bench Boost:** spilt GW16.
- **Free Hit:** aktivert i GW18 (28.12.).

**Trukket 19.11.:** «Wildcard GW16» fra `02`. Skrevet før sesongen på fikstursvanskelighet, aldri regnet med modellen og aldri besluttet av brukeren.

## Bytter siden 17. oktober (fra speilet)

| Runde | Ut | Inn |
|---|---|---|
| GW8 | — | — |
| GW9 | João Pedro, Saka | Evanilson, Tavernier |
| GW10 | — | — |

## GW11 — fasit

38 poeng (snitt 35). OR 3 024 051 → 2 930 717. Benkepoeng 12. Plass 100 000: 737 poeng, vi 634 (−103).

## GW12 — besluttet 26.11., deadline fredag 27.11. kl. 19:30

**Wildcard:** Verbruggen → Trafford, Kinsky → Tzolakis, Calafiori → De Cuyper, Diop → Silva, Davis → Justin, Mbeumo → Gibbs-White. Brukeren godkjente strukturendringen (+£2,0m bak, Arsenal ut av bakre ledd).

Oppstilling 3-4-3: Trafford; De Cuyper, Silva, Justin; Fernandes (C), Gibbs-White (V), Tavernier, Groß; Haaland, Barry, Evanilson. Benk: Tzolakis, Le Fée, Van Hecke, Thomas. Evanilson starter foran Le Fée (overstyrer modellen med 0,50, begrunnet med markedets lagmål). **Endret 27.11.: kaptein Gibbs-White, vise Barry. Fernandes på benken, Le Fée starter.** Fernandes har virus (FPL «d» 75 % kl. 14:29 UTC), avgjøres lørdag morgen — etter deadline. Selv frisk ga modellen ham bare 0,39 mer enn Le Fée (5,29 mot 4,90); et innhopp på slutten (1–2 poeng, ingen automatisk innbytter) koster rundt 3,4. Benk: Tzolakis, Fernandes, Van Hecke, Thomas — Fernandes dekker Groß (belastningsspørsmål før Newcastle).

Bank £0,2m. Frikjøp inn i GW13: 1 (rettet 30.11.; chiprunden gir ikke +1, `05`). Alle 15 med status «a» i speilet 27.11. 10:07 UTC.

## GW13 — besluttet 30.11., deadline tirsdag 1.12. kl. 19:30

**Ingen bytter.** Frikjøpet rulles (1 → 2 inn i GW14; bekreftet i appen 30.11.). `bytter.py` 30.11.: spar 296,31 over GW13–17; beste plan (GW14: Van Hecke → Hill, Evanilson → Calvert-Lewin) +0,69 — støy.

Oppstilling 3-4-3: Tzolakis; Silva, Van Hecke, Thomas; Fernandes, Tavernier, Gibbs-White, Groß; Haaland (C), Barry, Evanilson. Vise: Tavernier. Benk: Trafford, De Cuyper, Justin, Le Fée (kne, «d» 25 %, 29.11.).

Bank £0,2m. Klubber: BOU 3 · BHA 2 · LEE 2 · øvrige 1. Keeper/forsvar £34,4m.

**Satt i appen før fristen (skjermbilde 1.12. 20:17):** oppstillingen over, Haaland (C), Tavernier (V). Le Fée er «i» (kne, «expected back 13 Dec», FPL 1.12.), sist på benken. Frikjøp inn i GW14: 2.

**Fernandes vurdert 30.11., beholdes:** 6 mål+assist på 7,13 xGI (ikke underprestasjon); 33 av 51 poeng i GW2 og GW10. Robust 20,15 mot Gibbs-White 21,81 til £3,8m mindre — er salgskandidaten når £3–4m trengs. Beste salgsplan −1,36.

## Beslutning 4.12.: ingen Man Utd-spillere — **opphevet 18.12.**

Besluttet av brukeren. Man Utd er nr. 19 etter GW13 (8 poeng, 15–29, 1 seier på 13). 9 av 15 mål kom i GW2 (5–2 Ipswich) og GW10 (4–4 Villa); de andre elleve kampene ga 0,55 per kamp. Fernandes' poeng følger de samme to kampene (23 og 10; 2 poeng eller mindre i 10 av 12 starter). **Regelen overstyrer `bytter.py`**, som holder Man Utds angrep oppe (A 1,16; prior 1,21) og derfor foreslår Mbeumo og Fernandes. Vurderes på nytt før GW19, eller tidligere hvis Man Utd scorer i minst fire av seks kamper under Pochettino.

**Opphevet av brukeren 18.12., før GW16-fristen.** Regelen bygde på mål, og målene var avslutningsvarians, ikke mekanisme (`03`). Man Utds xG per kamp, summert fra `live/gw{n}.json` for dagens tropp: sesong 1,83 (nr. 4 av 20), GW10–15 2,18 (nr. 3), under Pochettino GW11–15 1,90 (nr. 6). Under Pochettino: 5 mål på 9,51 xG (0,64 / 2,45 / 1,42 / 2,22 / 2,78). Utløseren teller også mål og har samme svakhet. Modellens A 1,15 stemmer med xG. Man Utd-spillere vurderes fra nå av som alle andre, med minimumskravene i `03`. Forbehold: spillere som har forlatt klubben er ikke med i summen; forsvaret er ikke vurdert.

**Fernandes selges.** Tidspunkt (GW14 eller GW15) avgjøres før GW14-fristen. `bytter.py` 4.12. mot spar 295,00 (robust 275,07), GW14–18:

| Pakke | Endring | Robust |
|---|---|---|
| GW14: Fernandes → Rogers, Evanilson → Isak | −5,45 | −1,63 |
| GW14: Fernandes → Ødegaard, Evanilson → Isak | −5,50 | −2,46 |
| GW14: Fernandes → Rogers (alene) | −7,29 | −4,01 |
| GW15: Fernandes → Ødegaard, Evanilson → Isak | −2,37 | −0,55 |

Alle tallene bygger på Man Utd-styrken regelen over sa var for høy. *Rettet 18.12.: xG viser at den ikke var for høy (se over).* Minimumskravene i `03` er ikke gjennomført for Rogers, Ødegaard eller Isak.

## GW13 — fasit

56 poeng (snitt 43). OR 1 479 555 (`entry/history.csv`, data_checked). Totalt 766.

## GW14 — deadline lørdag 5.12. kl. 12:00

**Endelig 5.12. kl. 10:30, etter statuskjøring:** oppstillingen under står. Alle 15 «a» unntatt Le Fée («i», kne, «expected back 13 Dec») i speilet 5.12. `forventning.py` med GW1–13 (02:27 UTC, ingen ❌): Fernandes 5,78, Haaland 5,48, Barry 5,24, Gibbs-White 5,22. `bytter.py` spar 290,93; beste plan (Van Hecke → Hill, Tavernier → Barnes) +2,60, robust +1,93 — **avvist**: drevet av Tavernier-skjevheten under (åpne saker), og bruker frikjøpene GW15-salget av Fernandes trenger. Pressekonferanser 3.–5.12.: Van Hecke tatt av i GW13 for gult kort, ikke skade (De Zerbi); Maresca «full squad», antyder rotasjon, Haaland «playing many minutes, is doing well»; Bogle tilbake hos Leeds, men Justin har startet 13 av 13 med Bogle i laget.

**Foreløpig oppstilling 3-4-3:** Trafford; Silva, Justin, De Cuyper; Fernandes (C), Tavernier, Gibbs-White, Groß; Haaland (V), Barry, Evanilson. Benk: Tzolakis, Van Hecke, Thomas, Le Fée. Ingen bytter (frikjøp 2 → 3 inn i GW15). Ingen chip: ingen blank- eller dobbeltrunde, og Le Fée (0,00) står på benken.

**Kaptein Fernandes, vise Haaland** (endret 4.12. kveld fra Haaland). Vår modell 5,71 mot 5,34, FFH 6,5 mot 6,1 — to uavhengige modeller samme vei. Fernandes er første straffeskytter, hjemme mot Coventry; topp 10k eier Haaland 95 % (FFH), så kapteinen er rankflyttende. Byttet til Haaland tidligere samme dag bygde på haul-frekvens i GW1–13 — trend, ikke mekanisme (`03`). Kapteinsvalget er for én runde og endrer ikke salget i GW15.

**Rettet 4.12.:** Pochettino har ledet Man Utd i tre ligakamper, ikke to: 0–4 Liverpool (22.11.), 0–4 Brentford, 1–2 Newcastle.

**Kilder 4.12.:** FFH-nyhetsbrev (brukes). LazyFPL forkastet etter regel 6 — anbefaler å starte Mbeumo «mot Crystal Palace», som er Man Utds GW15-kamp.

## GW14 — fasit

66 poeng (snitt 48). OR 1 479 555 → 965 860. Totalt 832. Fernandes (C) 16 × 2 = 32 (1 mål, 2 assist, 3 bonus, 3–1 mot Coventry). Benkepoeng 14 (Tzolakis 11).

## GW15 — plan 11.12., deadline lørdag 12.12. kl. 14:30

**Utført 12.12. (frikjøp 3, ingen minuspoeng):** B.Fernandes → Barnes, Evanilson → Isak, E.Le Fée → Rudoni. Bank £0,2m → £3,0m. *Endret 12.12. kl. 13:40 fra Ødegaard til Barnes:* modellforskjellen 1,05 (20,99 mot 19,94) er støy; Barnes 90 min i seks av sju siste runder og første straffeskytter, Ødegaard 57/90/61 min og tredje. Med GW16 Van Hecke → Gabriel (+3,48): 293,28 mot 293,02 for Ødegaard + Hill (speil 12.12. 09:21 UTC). Frikjøp inn i GW16: 1.

`bytter.py` 11.12. (speil 01:54 UTC, ingen ❌), GW15–19, med byttene lagt inn via `--ekstra-bytter`:

| Plan | Sum | Robust |
|---|---|---|
| Spar | 289,95 | 273,24 |
| Beste plan med Fernandes (Le Fée → Rudoni, Justin → Jacquet, GW16 Van Hecke → Elvedi) | 294,69 | 278,49 |
| **Planen over + GW16 Van Hecke → Hill (+2,16)** | **292,71** | **278,08** |
| Fernandes → Barnes i stedet for Ødegaard, + GW16 Van Hecke → Gabriel (+3,50) | 292,97 | 278,78 |

Man Utd-regelen koster 1,98 (robust 0,41) mot modellens beste — og modellen overvurderer Man Utds angrep etter regelen. *Rettet 18.12.: feil, xG støtter modellen (se beslutningen 4.12.).* Utløseren for ny vurdering (scoring i minst fire av seks under Pochettino) er ikke nådd: 2 av 4 (0, 0, 1, 3). Den kan bare nås om Man Utd scorer både mot Palace (b) og Arsenal (b).

Anti-drift etter GW15: maks 2 per klubb (BHA, BOU, COV, LEE). Keeper/forsvar £34,7m, uendret. Bank £2,8m blokkerer ingenting; dekker GW16 Van Hecke → Hill (£2,2m igjen).

**Oppstilling 3-4-3 (modellen):** Tzolakis; De Cuyper, Thomas, Van Hecke; Groß, Gibbs-White, Barnes, Rudoni; Haaland (C), Barry, Isak (V). Benk: Trafford, Tavernier, Silva, Justin. Tavernier benkes: Bournemouth spilte Europa League torsdag, Rose 9.12.: «We have to rotate».

**Minimumskrav, ikke gjort fullt:** Ødegaard 57 og 61 min i to av siste tre runder (årsak ikke slått opp). Isak 63 min i GW14; Iraola 8.12. nevnte ham i en diskusjon om minuttstyring. Isaks GW6-fravær ført i `fravaer.csv` (skade, over). Med raden stiger Isak fra 23,17 til 23,98 (robust 22,99); tabellen over er regnet før raden, så planen er undervurdert med inntil 0,81.

**Gule kort:** Tavernier, Groß, Silva og De Cuyper har 4 (`live/gw1–14.csv`). Femte før GW19 gir én kamps utestengelse.

**Chips:** ingen i GW15. Benkens forventning per runde, troppen etter planen (Hill fra GW16): GW15 12,51 · GW16 13,38 · GW17 13,14 · GW18 13,36 · GW19 12,72 — forskjellene er støy. Bench Boost og Free Hit må brukes i GW16–19; brukes ikke Bench Boost, er den verdt 0. Kriterium 1 i memory («benkepoeng over 20 i to av tre foregående runder») er ikke nådd i noen runde og ville latt chipen utløpe.

## GW16 — besluttet 18.12., deadline lørdag 19.12. kl. 12:00

**Bytte (brukeren, 18.12. kveld): Van Hecke → Muharemović.** Frikjøp 1 brukes. Erstatter GW16-byttet i GW15-planen (Van Hecke → Hill/Gabriel).

- `bytter.py` (speil 18.12. 14:52 UTC, ingen ❌, med Van Heckes GW15-fravær ført i `fravaer.csv`): Van Hecke → Muharemović +5,53 over GW16–20 (robust +5,23), Hill +5,60, Jacquet +5,25 — støy.
- Hill valgt bort på minimumskrav 5: samme forventning til £0,5m mer, og tredje Bournemouth-spiller i elleveren mens Rose sier forsvaret lekker (17.12.).
- Muharemović foran Jacquet: DefCon 10/15 mot 8/15, mest robust (18,30; 69 poeng uten beste runde). Lagnytt: ikke på PLs skadeliste (15:20 GMT 18.12.), ikke nevnt av Farke.
- Anti-drift: LEE 3 (Trafford, Justin, Muharemović), BHA 2, BOU 2, øvrige 1. Keeper/forsvar £34,6m → £34,7m. Bank £3,0m → £2,8m. LEE fullt stenger Calvert-Lewin; han ligger under Barry og Isak i modellen (20,42 mot 23,17 og 23,13), og sperren løses ved å selge Justin.

**Satt i appen 18.12. kl. 21:18 (skjermbilde):** byttet gjort, Bench Boost aktiv, Haaland (C), Gibbs-White (V), oppstilling som anbefalt. Free Hit vises som «Unavailable» — trolig fordi Bench Boost er aktiv i runden (én chip per runde, `05`); sjekkes i GW17.

**Begrunnelse:** Bench Boost i GW16 (benk 12,71; senere runder 12,99–13,66 — støy; Free Hit +1,05 til +2,06 per runde, spares som skadeforsikring og brukes senest GW19). Kaptein Haaland (6,64), vise Gibbs-White (5,62). Risiko: Justin «d» 75 %, og Trafford, Justin og Muharemović står i samme kamp.

## GW16 — fasit

109 poeng (snitt 68). OR 1 414 466 → 809 713. Totalt 989. Bench Boost ga 18 (Trafford 6, Justin 6, Thomas 4, Rudoni 2). Haaland (C) 13 × 2 = 26.

## GW17 — besluttet 25.12., deadline lørdag 26.12. kl. 12:00

**Ingen bytter (brukeren, 25.12.).** Frikjøpet rulles: 1 → 2 inn i GW18. **Free Hit spilles i GW18**, deadline tirsdag 29.12. kl. 19:00. De 2 frikjøpene overlever chipen, uten +1 i chiprunden (`05`), og kan brukes tidligst i GW19.

**Oppstilling 3-4-3:** Tzolakis; De Cuyper, Silva, Thomas; Groß, Gibbs-White, Barnes, Tavernier; Haaland (C), Barry (V), Isak. Benk: Trafford, Muharemović, Rudoni, Justin. Ikke bekreftet satt i appen.

- **Rudoni på benken:** skulder, «d» 75 % (FPL 23.12.). Lampard 23.12.: «we're monitoring him». Modellen: Tavernier 3,88 mot Rudoni 3,24.
- **Haaland:** Maresca 23.12. sier han må hviles, men ikke når. Modellen 5,63 mot Barry 5,15, uten hvilen. Over omtrent 10 % ekstra sjanse for benk er Barry bedre (regnet for hånd, ikke av skriptet). Sjekkes før fristen, sammen med Rudoni.
- **Free Hit, `bytter.py` (speil 25.12. 02:44 UTC, ingen ❌), mot beste bytte i runden:** GW17 +3,28, GW18 +2,31, GW19 +1,24. GW18 velges likevel: Haaland-hvile mot Everton (72 timer etter Newcastle) og karantener etter GW17 er ikke priset i modellen, og chipen kan ikke angres. Dette er en vurdering, ikke et modellresultat. Vurderes på nytt før GW18-fristen.
- **Valgt bort: Rudoni → Mbeumo nå.** +1,03 i GW17, og 0,84 mer enn å spare over GW17–21 med Free Hit i GW18 — støy. Banken ville gått fra £2,8m til £0,4m og gjort Fernandes vanskeligere å få inn. Minimumskravene i `03` er ikke gjennomført for Mbeumo.

## GW17 — fasit (låst, speil 29.12. 02:52 UTC)

54 poeng (snitt 60). OR 809 713 → 1 074 059. Totalt 1043. Haaland (C) 12 × 2 = 24. Benkepoeng 4. Plass 99 921: 1120 poeng (−77; −63 etter GW16, mot plass 98 831).

- Modellen ventet 56,15. Elleveren hadde 6,82 xGI og fikk 1 mål og 2 assist. Isak 1,77, Gibbs-White 0,96, Barnes 0,72, Groß 0,70, Barry 0,66: ingen av dem ga mål eller assist. Avslutningsvarians, ikke mekanisme.
- Å spare byttet kostet ikke noe målbart: alternativet vi valgte bort, Mbeumo, ga 3 poeng.

## GW18 — besluttet 28.12. Deadline tirsdag 29.12. kl. 19:00

**Free Hit i GW18 står.** Regnet med `bytter.py`-modulene, GW1–17 i grunnlaget (GW17 satt som låst i en kopi) og Rudoni som 50 %. GW18–22:

| Strategi | Sum |
|---|---|
| Free Hit GW18, bytter GW19/20 | 296,75 |
| Bytter GW18/20, Free Hit GW19 | 295,81 |
| Ingen Free Hit | 294,81 |

Med GW1–16 (som CI): 294,19 / 293,89 / 291,96. Forskjellen mellom GW18 og GW19 er støy; Haaland-hvile i GW18 trekker mot GW18 (30 % ekstra hvile: 296,21 mot 295,46).

**Tropp satt i appen 29.12. kl. 11:10 (skjermbilde; 59,94 i modellen):** Trafford; Muharemović, De Cuyper, Silva; B.Fernandes (C), Gibbs-White, Barnes, Tavernier; Calvert-Lewin, Barry, Haaland (V). Benk: Tzolakis, Gomez, Thomas, Mfuni. Bank utregnet £0,1m.

- **Besluttet av brukeren 28.12.:** troppen over med Fernandes (C) og Haaland (V), med mindre det blir bekreftet at Haaland starter.
- **Free Hit er aktivert i appen (brukeren 28.12. kl. 22:35).** Den kan ikke angres. Bytter er fortsatt gratis fram til fristen.
- **Groß for Mbeumo (besluttet av brukeren 28.12. kl. 22:33):** modellen har Mbeumo 0,67 foran, men fortrinnet er borte ved omtrent 14 % lavere forventning. Mbeumo spilte 90 minutter i én av de fire siste og kom fra benken i GW11–13; Cunha er på vei tilbake. Groß: 90 minutter i alle GW9–17, xGI/90 0,65 i GW12–17.
- **Barnes for Groß (29.12.):** +0,19 i modellen. GW12–17: 49 poeng mot 29, xGI/90 0,75 mot 0,65. Forest hjemme mot Spurs borte.
- **Gomez første innbytter (29.12.):** likt med McGinn i modellen (−0,02), xGI/90 0,49 mot 0,33 i GW12–17.
- **Reserve hvis Haaland meldes ute (åpent):** Isak eller N.Jackson (AVL). GW12–17: Isak 0 målpoeng på 4,06 xGI, Jackson 5 på 3,95. Modellen GW18: 4,89 mot 4,35.
- **Haaland, terskel (regnet med Mbeumo-troppen; rettet 28.12., se `03`):** troppen med ham er best ned til omtrent 78 % sjanse for at han spiller (0,93: 60,29, 0,75: 59,67, uten ham 59,76). Uten ham: nå Isak (eller Jackson) og Gabriel inn for Haaland og Mfuni.
- **Kapteinsledd med visekaptein:** sikker Haaland (1,00): Fernandes 6,64, Haaland 6,37. Dagens 0,93: 6,61 mot 6,36. Forskjellen er støy. Full hvile taler ikke mot Haaland (C), for visekapteinen tar over; risikoen er et sent innhopp.
- **João Pedro:** kne, 75 %. Ikke med uten klarsignal.
- **Kveldssjekk 28.12. kl. 20:** Maresca sa at spillere må hviles, uten å nevne Haaland (sitat via FFS og BBC/Yahoo). Haaland ble ikke sett i opptak fra restitusjonsøkta søndag; ingen skade meldt. Status: uklart, altså Fernandes (C) og Haaland (V). 

## Åpne saker

- **B.Fernandes:** benket av Carrick i GW8 (`fravaer.csv`, telles som ikke-start-risiko; startandel 0,85). Carrick er sparket og Pochettino tatt over fra 18.11. (Man Utd, bekreftet 13.11.). Mekanismen bak raden er borte, men ingen årsakskategori i `fravaer.csv` passer, og å lage en er en modellendring. Står som kjent skjevhet: Fernandes er undervurdert med omtrent 0,15 i startsannsynlighet.
- **Tavernier undervurdert etter GW13:** benket for sykdom (Rose 3.12.), kom inn i 28 min. `forventning.py` teller enhver innbytteropptreden som ikke-start uansett årsak; `fravaer.csv` dekker bare runder med 0 minutter. Startandel 0,70 (siste tre 0,67) mot 1,0 før. Å rette det er en modellendring (tilbaketest). Inntil da: planer som selger Tavernier vurderes med dette i mente.
- **Gule kort:** De Cuyper, Silva, Groß og Tavernier har 4 (summert fra `live/gw1–16.json`). Ett til før GW19 gir én kamps utestengelse. Ikke prissatt i modellen.
- **Rank:** OR 3 024 051 etter GW10 (596 poeng). *(Rettet 21.11.: 2 068 776 var rundeplasseringen i GW10, ikke OR.)* Gapet til topp 100k lukkes ikke av en tropp som bare unngår tabber, og skal styre hvordan wildcardet bygges.
- **Modell, tilgjengelighet:** FPL-sjansen brukes for neste runde, full tilgjengelighet etter. For spillere som er borte (to+ runder uten minutter) stemmer det. For spillere som **spiller med flagg** (knock) er det for høyt: 0,64–0,71 av forventet i rundene etter, ikke 1,00 (n = 26–61). Ikke endret ennå: én sesong, sju runder, overlappende observasjoner, og tilbaketesten på to sesonger kan ikke teste tilgjengelighet (historikken har ingen flagg). Plan: tilpass på GW3–14, test på GW15–19, endre `tilgjengelighet()` bare hvis det holder.
- **`bytter.py` velger elleveren etter forventede poeng per spiller**, ikke etter lagverdi med innbyttere. Den starter derfor ikke en usikker spiller med en sikker dekning på benken, selv når det gir mer (Thomas/Diop i GW11: +0,45). Bør velge elleveren som maksimerer `runde()`.
- **Chipbruk** ligger allerede i speilet (`entry/history.json` → `chips`); `bytter.md` viser nå brukt, igjen og frist.
