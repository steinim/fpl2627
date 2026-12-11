# Spillets regler 2026/27 — statisk referanse

*Opprettet 22. august 2026. Erstatter et ufullstendig utkast som aldri ble committet.*

**Kilde: Fantasy Premier Leagues egen regelside (Help → Rules), lastet ned 22. august 2026. Nivå 0 i kildehierarkiet i `03`** — regelverket selv, ikke en omtale av det. Hele filen er hentet derfra. Der noe kommer fra en annen kilde, står det i raden.

> **Seksjon 1–8 endres ikke gjennom sesongen.** Endres de, er det fordi en verdi var feil skrevet av — ikke fordi reglene har endret seg. **Seksjon 9 er et unntak** — den sporer hva denne filen har rettet i `01`–`04`, og oppdateres når de filene endrer seg (sist: 22. august, etter at `02`s chip-overlapp ble løst).
>
> **Hvorfor filen finnes:** Claude regnet 21.–22. august tre ganger baklengs fra en poengsum til en konklusjon, uten tabellen foran seg. To av tre ble feil. Feilen var ikke manglende FPL-kunnskap, men at reglene ble hentet fra hukommelsen. **Ingen påstand om hvordan en poengsum er satt sammen uten at den er regnet mot tabellene under. Står ikke svaret her, skal det sies at det ikke står her.**

---

## 1. Tropp og lagoppstilling

| | |
|---|---|
| Troppsstørrelse | 15: **2 keepere, 5 forsvarere, 5 midtbane, 3 spisser** |
| Budsjett | £100,0m |
| Maks per klubb | 3 |
| Startellever | 11 av 15, satt før deadline |
| Formasjonskrav | Alltid 1 keeper, **minst 3 forsvarere, minst 1 spiss** |

**Kaptein og visekaptein.** Kapteinens poeng dobles. Spiller kapteinen **null minutter**, går bindet til visekapteinen. Spiller begge null minutter, dobles ingen.

**Automatiske innbytter.** Behandles etter at runden er ferdig, i benkerekkefølgen du har satt.

- Keeper byttes kun mot den andre keeperen, og kun hvis den spilte.
- En utespiller som ikke spilte byttes mot den høyest prioriterte innbytteren som spilte **og** ikke bryter formasjonskravet. Starter du med tre forsvarere, kan en forsvarer bare erstattes av en annen forsvarer.
- ⚠️ **«Å spille» defineres som å komme på banen *eller* å motta gult eller rødt kort.** En ubrukt innbytter som får kort fra benken teller som spilt, og utløser dermed ikke innbytte.

## 2. Bytter og priser

| | |
|---|---|
| Før første deadline | Ubegrenset og gratis |
| Etter første deadline | 1 gratis bytte per runde |
| Ekstra bytte | **−4 poeng**, trukket fra ved starten av neste runde |
| Sparing | Ubrukt bytte overføres. **Maks 5 lagret** |
| Tak per runde | **20 bytter.** Gjelder ikke under Wildcard eller Free Hit |

**Salgspris.** Priser endres ikke før sesongen starter. Stiger en spiller etter kjøp, beholder du **halve økningen**, rundet ned til nærmeste £0,1m. Regelsidens eget eksempel: kjøpt £7,5m, steget til £7,8m, salgspris **£7,6m**.

## 3. Chips

**Kun én chip per runde.**

| Chip | Effekt | Kan avbrytes? | Første sett |
|---|---|---|---|
| Bench Boost | Benkens poeng legges til totalen | **Ja**, før deadline | Fra sesongstart |
| Triple Captain | Kapteinen trippel i stedet for dobbel | **Ja**, før deadline | Fra sesongstart |
| Free Hit | Ubegrensede gratis bytter for én runde. Troppen tilbakestilles ved neste deadline | **Nei**, låst når byttene bekreftes | **Etter første runde** |
| Wildcard | Alle bytter i runden er gratis, også de som alt er gjort | **Nei**, låst når den spilles | **Etter første runde** |

**Frist for første sett: GW19-deadline, fredag 1. januar 19:30 norsk tid** (`2027-01-01T18:30:00Z`, `fpl-data/events.csv`; feilført som «lørdag 2. januar 14:30», rettet 11.12.). Andre sett åpner etter samme tidspunkt. Andre Wildcard er lagt der for januarvinduet.

⚠️ **Free Hit kan ikke spilles i to påfølgende runder.** Spilles den første i GW19, kan den andre tidligst aktiveres i GW21.

**Sparte bytter overlever chipen.** Spiller du Wildcard eller Free Hit med to bankede bytter, har du fortsatt to bankede bytter runden etter.

**Ingen +1 i chiprunden.** Runden Wildcard eller Free Hit spilles, gir ikke nytt frikjøp. Verifisert i appen 30.11.2026: 1 frikjøp inn i GW12 (Wildcard) → 1 frikjøp inn i GW13.

## 4. Deadliner — hele sesongen

⚠️ **Tabellen er i norsk tid.** Regelsiden viser deadliner i innlogget brukers lokale tid. Kryssjekket mot API-ets UTC-stempler på fem ankere (GW1, GW6, GW13, GW19, GW38) — alle stemmer. Britisk tid er én time tidligere.

Deadline er **90 minutter før avspark i rundens første kamp**, og **endres aldri innenfor 24 timer** av oppsatt tidspunkt.

| GW | Deadline | GW | Deadline |
|---|---|---|---|
| 1 | fre 21. aug 19:30 | 20 | ons 6. jan 19:30 |
| 2 | fre 28. aug 19:30 | 21 | lør 16. jan 14:30 |
| 3 | fre 4. sep 19:30 | 22 | lør 23. jan 14:30 |
| 4 | lør 12. sep 14:30 | 23 | lør 30. jan 14:30 |
| 5 | fre 18. sep 19:30 | 24 | lør 6. feb 14:30 |
| 6 | lør 10. okt 12:00 | 25 | ons 10. feb 19:30 |
| 7 | lør 17. okt 12:00 | 26 | lør 20. feb 14:30 |
| 8 | fre 23. okt 19:30 | 27 | lør 27. feb 14:30 |
| 9 | lør 31. okt 12:00 | 28 | ons 3. mar 19:30 |
| 10 | lør 7. nov 14:30 | 29 | lør 13. mar 14:30 |
| 11 | lør 21. nov 14:30 | 30 | lør 20. mar 14:30 |
| 12 | lør 28. nov 14:30 | 31 | lør 10. apr 14:30 |
| 13 | **ons 2. des 19:30** | 32 | lør 17. apr 14:30 |
| 14 | lør 5. des 14:30 | 33 | lør 24. apr 14:30 |
| 15 | lør 12. des 14:30 | 34 | lør 1. mai 14:30 |
| 16 | lør 19. des 14:30 | 35 | lør 8. mai 14:30 |
| 17 | lør 26. des 14:30 | 36 | lør 15. mai 14:30 |
| 18 | **ons 30. des 19:30** | 37 | søn 23. mai 14:30 |
| 19 | **lør 2. jan 14:30** | 38 | søn 30. mai 15:30 |

Midtukerunder i fet: GW13, GW18, GW20, GW25, GW28. Der er lagnytt-vinduet kortest.

## 5. Poeng

| Hendelse | GKP | DEF | MID | FWD |
|---|---:|---:|---:|---:|
| Spilt inntil 60 min | 1 | 1 | 1 | 1 |
| Spilt 60 min eller mer *(uten tilleggstid)* | 2 | 2 | 2 | 2 |
| Mål | **10** | 6 | 5 | 4 |
| Målgivende | 3 | 3 | 3 | 3 |
| Clean sheet | 4 | 4 | 1 | 0 |
| Defensive contribution | — | 2 | 2 | 2 |
| Strafferedning | 5 | — | — | — |
| Per **3** redninger | 1 | — | — | — |
| Per **2** baklengsmål | −1 | −1 | 0 | 0 |
| Bommet straffe | −2 | −2 | −2 | −2 |
| Gult kort | −1 | −1 | −1 | −1 |
| Rødt kort | −3 | −3 | −3 | −3 |
| Selvmål | −2 | −2 | −2 | −2 |
| Bonus | 1–3 | 1–3 | 1–3 | 1–3 |

**Clean sheet** krever at spilleren ikke slipper inn mål **mens han er på banen**, og at han har spilt minst 60 minutter uten tilleggstid. Blir han byttet ut før baklengsmålet, beholder han clean sheet.

**Rødt kort:** spilleren straffes videre for mål laget slipper inn etter utvisningen. Rødt kort (−3) inkluderer et eventuelt gult i samme kamp.

**Defensive contribution:** forsvarere trenger **10** klareringer, blokkeringer, interceptions og takler. Midtbanespillere **og spisser** trenger **12** av de samme pluss ballerobringer. **Stables ikke** — 20 aksjoner gir fortsatt 2 poeng.

**Låsing:** poeng kan justeres fram til **kl. 09:00 britisk tid dagen etter rundens siste kamp**. Deretter ingen endringer utenom ekstraordinære tilfeller.

## 6. Assistdefinisjonen

Assist gis til angripende spiller med **siste berøring før målet** — pasning, berøring (også utilsiktet) eller skudd. Gjelder også ved selvmål, der selvmålsscoreren behandles som målscorer.

**Pasning gir assist når** den går direkte til målscoreren; eller når målscoreren mottar den **inne i sekstenmeteren** etter høyst én forsvarsberøring; eller **utenfor** etter høyst én forsvarsberøring **hvis pasningen var ment for ham**.

**Pasning gir ikke assist når** det er to eller flere forsvarsberøringer; når ballen mottas utenfor boksen etter én forsvarsberøring uten at pasningen var ment for målscoreren; når forsvarsberøringen selv klassifiseres som en pasning; eller når målscoreren mister og gjenvinner ballen før scoringen.

**Skudd og retur gir assist** når målet følger direkte av en redning, en blokkering eller en retur fra stolpe eller tverrligger. Aksjonen må ikke framstå som et åpenbart innlegg eller pasningsforsøk. Skuddet trenger ikke være på mål. Ingen assist hvis en forsvarsberøring kommer mellom returen og målet, eller hvis skytteren scorer på egen retur.

**Straffe og direkte frispark:** assist til den som vant situasjonen, ved å bli felt eller ved siste berøring før en hands. **Ingen assist hvis han scorer selv.**

**Ingen assist** for vunnet corner eller innkast som fører direkte til mål.

Detaljer: en takling eller interception kan telle som pasning hvis berøringen var ment å finne en medspiller. Treff i stolpe eller tverrligger teller **ikke** som forsvarsberøring. Opta avgjør; endelig avgjørelse tas av FPL i samråd med Opta, og kan revideres underveis.

## 7. Bonus og BPS

De tre høyeste BPS-summene i hver kamp får **3, 2 og 1** poeng.

**Deling:** om førsteplass → 3 til begge, 1 til tredjemann. Om andreplass → 3, deretter 2 og 2. Om tredjeplass → 3, 2, og 1 til begge på delt tredje.

### Full BPS-tabell

| Handling | BPS |
|---|---:|
| Spilt 1–60 min | 3 |
| Spilt over 60 min | 6 |
| **Mål direkte fra straffe** | 12 |
| Mål, keeper eller forsvarer *(ikke straffe)* | 12 |
| Mål, midtbane *(ikke straffe)* | 18 |
| Mål, spiss *(ikke straffe)* | 24 |
| Målgivende | 9 |
| Clean sheet, keeper eller forsvarer | 12 |
| Redning | 2 |
| Redning av skudd i boksen *(kommer i tillegg)* | 1 |
| Redning av big chance *(kommer i tillegg)* | 1 |
| Strafferedning | 7 |
| Per **3** klareringer, blokkeringer og interceptions | 1 |
| Per **3** ballerobringer | 1 |
| Skapt sjanse | 1 |
| Skapt big chance | 3 |
| Vellykket innlegg i åpent spill | 1 |
| **Vellykket takling** | **2** |
| Vellykket dribling | 1 |
| Målet som avgjør kampen | 3 |
| Redning på strek | 9 |
| Vunnet frispark | 1 |
| Skudd på mål | 2 |
| 70–79 % pasningsprosent *(minst 30 forsøk)* | 2 |
| 80–89 % pasningsprosent *(minst 30 forsøk)* | 4 |
| 90 %+ pasningsprosent *(minst 30 forsøk)* | 6 |
| Baklengsmål, keeper eller forsvarer | −4 |
| Forårsaket straffe | −3 |
| Bommet straffe | −6 |
| Gult kort | −3 |
| Rødt kort | −9 |
| Selvmål | −6 |
| Brent big chance | −3 |
| Feil som fører til mål | −3 |
| Feil som fører til avslutning | −1 |
| Begått frispark | −1 |
| Offside | −1 |
| Skudd utenfor mål | −1 |

**Ingen kategori for «å bli taklet».** Den er fjernet i 2026/27, bekreftet av at den mangler her.

Opta leverer dataene. BPS endres ikke etter at runden er markert som ferdig.

## 8. Ligaer og cup

Klassisk poengsum rangerer på totale poeng. **Ved likt: færrest bytter rangerer høyest.** Bytter gjort på Wildcard eller Free Hit teller ikke med.

Faseinndeling: Overall GW1–38 · august GW1–2 · september GW3–5 · oktober GW6–9 · november GW10–12 · desember GW13–18 · januar GW19–23 · februar GW24–27 · mars GW28–30 · april GW31–33 · mai GW34–38. Byttestraff tatt i runden **før** en fase starter, trekkes ikke fra fasepoengsummen.

Maks 30 private ligaer, 5 offentlige. Automatisk påmelding til overall, land, favorittklubb, oppstartsrunde, Second Chance League (starter GW21) og Fantasy Cup. Overall Cup går fra GW15 til GW38.

---

## 9. Hva denne filen avgjør i `01`–`04`

| Punkt | Status før | Avklart |
|---|---|---|
| Baklengsmålsraten | Ukjent | **−1 per 2 mål** for keeper og forsvarer |
| Keepermål = 10 poeng | Uverifisert | **Bekreftet som gjeldende regel.** Om det er en endring sier kilden ikke noe om, og det har ingen beslutningskonsekvens |
| Full BPS-tabell | Manglet | Ført inn komplett |
| Redningsraten | Verifisert mot sekundærkilde | **Bekreftet nivå 1: 1 poeng per 3 redninger** |
| DefCon for spisser | Feilmeldt som ny i 2026/27 | Gjeldende regel, 12 CBIRT. **`02`s «uendret» var korrekt**; `02` utelater bare spisser i parentesen |
| Låsing 09:00 UK | Antatt | Bekreftet |
| Sparte bytter, maks 5 | Antatt | Bekreftet |

### Tre ting som ble ført inn i `02` 22. august

Alle tre er nå løst i `02`s chip-seksjon, ikke lenger åpne punkter:

1. **Free Hit kan ikke spilles i to påfølgende runder.** `02` fører Free Hit 1 som utløserbasert (kun ved kunngjort blankrunde), ikke lenger som et fast vindu i GW16–19.
2. **Wildcard og Free Hit kan ikke avbrytes; Bench Boost og Triple Captain kan.** `02` skiller nå eksplisitt mellom dem under «Merk om avbryting».
3. **Kun én chip per runde.** Overlappet mellom Wildcard (GW16–17) og Free Hit (GW16–19) er oppløst — kun Wildcard har et fast vindu nå, Free Hit er utløserbasert uten eget vindu.

### Én ting som fortsatt bør inn

4. **Kort fra benken teller som å ha spilt.** En ubrukt innbytter som får gult kort utløser ikke automatisk innbytte. Marginalt, men det er en regel som kan koste en runde. Ikke nevnt i `01`–`04`.

### Fortsatt ubesvart

**Ballerobringenes BPS-verdi i 2025/26.** Denne filen gir 2026/27-verdiene. Fire 2025/26-verdier er kryssjekket mot en brukerlevert kilde 22. august og er **uendret**: straffemål 12 flatt, mål etter posisjon 24/18/12, redning på strek 9, vellykket takling 2. Samme kilde oppgir strafferedning som «−8 BPS», som er feil fortegn — premierleague.com skriver at verdien var **+8** i 2025/26 og er 7 nå. Se kildekonflikten i `03`.

**Ballerobringer er den ene som fortsatt mangler.** 2026/27-verdien er 1 per 3 (over). Fjorårets verdi er ikke funnet. Uten den kan `03`s formulering «ballerobringer er urørt» ikke hevdes.
