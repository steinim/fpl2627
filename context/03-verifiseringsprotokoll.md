# Verifiseringsprotokoll

*Sist oppdatert: 28. desember 2026 — **ny feillogg: terskel for Haaland-hvile lest av to ulike lokalsøk.** Ingenting fjernet.*
*Forrige: 25. desember 2026 — **ny feillogg: bytteplan for GW18 anbefalt sammen med Free Hit i samme runde.** Ingenting fjernet.*
*Forrige: 17. desember 2026 — **sju feillogger ført inn: seks fra kampprogramsjekkene (PR #23 og #24) og én om en tilgangstest som ble en full kjøring.** Oppføringene fra november og desember er ikke listet her; de står datert under «Feillogg». Ingenting fjernet.*
*Forrige: 17. oktober 2026, sjette versjon — **ny feillogg: summekontrollen i `scripts/forventning.py` stoppet kjøringen så snart første kamp i GW7 startet.** Kontrollen antok at sesongtotalene bare inneholder ferdige runder. Rettet samme time; punkt 2 i regelen om skriptet beskriver nå hvordan en pågående runde kontrolleres. Ny regel: en kontroll testes mot hver tilstand datakilden kan være i. Ingenting fjernet.*
*Forrige: 17. oktober 2026, femte versjon — **ny feillogg: modellen ga faste startere P(start) = 1,00, og begrensningslista oppga en mekanisme som aldri var målt.** Start- og spillesannsynligheten er kalibrert mot to sesonger. Nye punkter 7 og 8 i regelen om `scripts/forventning.py`: hver sannsynlighet kalibreres i grupper før bruk, og byttepakker regnes med `scripts/bytter.py`. Valideringstabellen erstattet med tall utenfor utvalget også for minuttene. **Fjernet:** «Forskjeller under 2–3 poeng over fem runder er støy» (punkt 3) — påstanden hadde ingen utregning bak seg; de gamle valideringstallene 0,550 og 0,621 (fem runder) står i feilloggen.*
*Forrige: 17. oktober 2026, fjerde versjon — **`scripts/forventning.py` erstatter håndmodellen.** Ny regel: forventede poeng kommer fra skriptet, aldri fra hånd. To nye feillogger: «korreksjonen» av GW7-pakken (+0,84) var regnet med en modell der fire av seks feil sto (riktig: +1,73), og Fernandes ble anbefalt solgt på fem kamper uten at startprisen og forrige sesong ble veid. Minimumskrav 1, 2, 11 og 12 presisert, nr. 13 lagt til.*
*Forrige: 17. oktober 2026, tredje versjon — **ny feillogg: B.Fernandes beholdt på en sesongsum, og etterprøvingen leverte en gal mekanisme med forbehold der et oppslag var mulig. Ny seksjon: «Minimumskrav før en spillervurdering». Verktøyraden for `element-summary` rettet — WebFetch når den. Deretter: ny feillogg om at modellen talte João Pedros skadefravær som framtidig, og minimumskrav 11 (minutter) lagt til. Deretter: modellen revidert i sin helhet — fem feil til, én av dem en gjentakelse av Egan-feilen fra 12. september. Minimumskrav 12 lagt til.***
*Forrige: 17. oktober 2026, andre versjon — **fire feillogger fra GW7-økten: kontekstfilene sto stille i fem uker, et utdatert tall bærte en salgsbegrunnelse, sesongpoeng ble brukt som bevis for et bytte en tidligere økt hadde avvist på samme grunnlag, og anbefalingen vinglet fordi modellen ble byttet underveis. Ny regel: premierleague.com/injuries som første sjekkpunkt for lagnytt.***
*Forrige: 17. oktober 2026 — **fire feillogger fra kampprogramsjekkene 1.–15. oktober ført inn: to kunngjøringer om samme runde lest som én (GW9), en ukunngjort runde antatt uten å sjekke kunngjøringslista (GW17–20), en påstand om innholdet i `04` skrevet uten at fila var lest, og en PL-URL som serverer feil sesong. Ny regel: PLs rundskriv (Circular N) er primærkilde og diffgrunnlag for kampprogrammet.**
*Forrige: 12. september 2026, sjuende versjon — **tre nye feillogger fra samme økt, alle utløst av én opplastet ukespublikasjon: et strukturelt salg anbefalt på én rundes fikstur mot ligaens høyeste xGI, to bytter presentert som uavhengige der det ene finansierte det andre, og en rangering hentet fra mål der kilden også oppga xGA. Avledet regel om at en fersk sekundærkilde ikke får overstyre et tall som allerede står verifisert i kontekstfilene.**
*Forrige: 12. september 2026, sjette versjon — **datolinjeblokken var ødelagt av mine egne gjentatte programmatiske omskrivinger: fire «Forrige»-linjer var slått sammen til én og tre beskrivelser tapt. Rekonstruert. Ny feillogg med avledet regel om verifisering etter hver skriveoperasjon.**
*Forrige: 12. september 2026, femte versjon — **ny feillogg: en fordeling utledet av et gjennomsnitt.** Egans 41 DC ble ført som «treffer terskelen i alle tre runder»; fordelingen er 21/13/7, altså to av tre og fallende. Tallet lå i `live/gw{n}.csv` og ble aldri åpnet. Avledet regel om at en terskeltelling krever rundetallene, aldri summen.*
*Forrige: 12. september 2026, fjerde versjon — **ny feillogg: en sann egenskap ved en chip brukt som motargument i den ene situasjonen der den ikke virker.** «Chipen kan avbrytes» sto som trøst for at en søndagsoppstilling ikke kan verifiseres ved fredagsdeadline — men angrefristen er den samme deadlinen. Avledet regel om at en angremulighet må dateres mot informasjonen den skal brukes på. Blindvindu ført inn som ny variabel i `02`.*
*Forrige: 12. september 2026, tredje versjon — **ny feillogg: en regel om byttetaket ble regnet på én horisont og anvendt på en annen, og stengte i tre uker for bytter som var gratis.** Avledet regel om at en ressursberegning navngir horisonten sin. Ny seksjon om at lagverdi og salgsverdi er to ulike tall.*
*Forrige: 12. september 2026, andre versjon — **datolinjen var feilført som «10. september» mens filen allerede inneholdt hele xgstat-seksjonen og feilloggen fra 12. september.** Rettet. I tillegg: rundeporten kjørt uavhengig en andre gang før GW4-deadline (474 matchede, `bonus` 100 %, `pts` 99,79 %), og ny feillogg om at en konklusjon ble lagt på et £0,1m prisavvik i stedet for på det robuste argumentet.*
*Forrige: 12. september 2026 — xgstat.com ført inn i kildehierarkiet som nivå 4, rundeport på `pts`, minuttkolonnen avvist som FPL-nevner, `defcon` vist redundant, Vercel-utfordringen dokumentert og høsting begrenset til manuell kjøring fra egen maskin. Feillogg: to kilder erklært å stå på ulike runder på et felt begge måler selv.*
*Forrige: 10. september 2026 — ny feillogg med to avledede regler: en PL-fikstursak er en fullstendig rundeliste og ikke en diff, og når én klubbs side gir feil sesong prøves motpartens før punktet føres som uavklart. En påstand i `04` om at Leeds–Palace ikke sto i PLs 7.7.-artikkel var usann; kampen sto der. Punktet er lukket og feilen rettet i `04` samme økt.*
*Forrige: 8. september 2026, andre versjon — ny feillogg med to avledede regler: `04` åpnes før websøk i alle dato- og klokkeslettspørsmål, og en motsigelse mellom to kontekstfiler føres som inkonsistens, ikke som manglende oppslag. En nivå 1-bekreftet kampdato ble nedgradert til ubekreftet fordi `04` ikke ble lest.*
*Forrige: 8. september 2026 — ✅-blokken om appbekreftelsen 7. september feilrettet: OR 850 111 var også lest fra en ulåst runde, fasit er **638 377**. To nye feillogger med fire avledede regler: låsestatus er festepunktet for rankregelen (ikke filnavnet), premisstall verifiseres før omskriving, mekanismer utledet av ulåste tall merkes som hypotese, og verktøytilgjengelighet påstås ikke uten søk.*
*Forrige: 7. september 2026 — GW3-retrospektiv. Ny regel: `entry/history.csv` er ikke fasit for en runde som ikke er låst, og mirroren merker ikke stale filer. To nye feillogger: rundesnittet 36 brukt som sammenligningsgrunnlag i strid med aggregatregelen som allerede sto i denne filen, og `fixtures.csv`-kolonnen `finished` lest som informativ uten kontroll.*
*Forrige: 4. september 2026 — to nye feillogger fra ett og samme svar: O'Reillys banerolle påstått som avklart i strid med `02`s eksplisitte «uavklart», og Elanga ført som planlagt Tzolis-erstatter uten at navnet finnes i noen kontekstfil. Ny regel om at minutter og poeng i `players.csv` følger spilleren og ikke klubben etter et overgangsvindu.*
*Forrige: 3. september 2026 — ny feillogg: komprimert minnesammendrag brukt som kilde på troppssammensetning og anti-drift-tall. Tredje forekomst av samme feiltype. Snapshot-repoet `steinim/fpl-data` ført inn i kildehierarkiet som nivå 0 for egen tropp, og verktøybegrensningene oppdatert etter at 403-blokkeringen mot FPL-APIet ble omgått.*
*Forrige: 28. august 2026, sent — ny feillogg: en benkerekkefølge-reversering ble selv reversert. Overstyringsklausulen i Regel 7 ble anvendt bokstavelig på det navngitte flagget uten å sjekke om auto-sub-mekanismen fortsatt talte for konklusjonen uavhengig av flagget. Den gjorde det.*
*Forrige: 28. august 2026, kveld — ny feillogg: en Claude-økt hevdet en GW2-deadline-feil i `02` som ikke fantes, forårsaket av at et minnesammendrag hadde slettet skillet mellom BST og norsk tid. Samme feiltype som 27. august, nå utvidet til å gjelde minnesammendrag mot kildefil.*
*Forrige: 28. august 2026 — Gibbs-White-skadeflagget verifisert lukket (offisiell presser slo appens prosentflagg), ny feillogg om filredigering på tvers av chatter uten fersk synk-sjekk.*
*Forrige: 27. august 2026, verifiseringsrunde — to nye feillogger fra en full gjennomgang av alle seks filer før commit: anti-drift-tallet i `01` ikke oppdatert etter en prisendring nevnt i samme fil, og britisk/norsk tidssone blandet i et klokkeslettavsnitt.*
*Forrige: 27. august 2026 — ny feillogg: firukersregelen brutt på egen kontrollert kilde (Gordon/Newcastle), Chelseas europastatus lukket som historisk unntak fra firukersregelen.*
*Forrige: 25. august 2026, kveld — aggregatregelen presisert mot faktiske tall etter låsing, femte feillogg (kilde forkastet i sin helhet).*
*Forrige: 25. august 2026 — GW1-oppgjør. Ny regel om aggregatfelt i API-et, fire nye feillogger, GW1-referanseoppstillinger, keeper-BPS-datapunkt, ny verktøybegrensning.*
*Forrige: 22. august 2026, kveld — filnavnfeilloggen fra tidligere samme dag korrigert (prosjektfilen viste seg å mangle bindestrek likevel), fixtures2627.csv-referanser rettet i alle filer.*
*Forrige: 22. august 2026 — `05` innført som nivå 0, sjekkpunkt 9, keeper-BPS rettet med før/etter, tre nye feillogger.*
*Forrige: 22. august 2026, GW1-oppgjør — ARS–COV-oppstilling ført inn, to åpne punkter avgjort, feillogg om startplass utledet av poengsum.*
*Forrige: 22. august 2026 — to nye feillogger (tapt innhold i omskriving, filnavn lest fra opplastet kopi), Meslier lukket, filnavnsreferanse rettet.*
*Forrige: 21. august 2026, kveld — Bench Boost-feilen rettet (bench-mekanikk forvekslet med kampdeltakelse), ny regel om kildealder, Konsa-punktet lukket, seks nye feillogger fra deadline-døgnet, verktøybegrensninger dokumentert.*

Denne filen finnes fordi hver eneste feil under er faktisk begått i denne sesongforberedelsen. Sjekklistene er destillert av dem.

## Feillogg 12. september, sjuende versjon — en ukespublikasjon fikk overstyre verifiserte tall

**Situasjonen:** brukeren lastet opp LazyFPLs GW4-utgave 17 minutter før deadline og spurte hva jeg mente etter å ha lest den. Jeg leverte en pakke på tre bytter og et kapteinsskifte. Brukeren utfordret den; hele pakken ble trukket i neste svar. **De to byttene som faktisk ble gjennomført var de som allerede sto i `01`.**

### Feil 1 — strukturelt salg anbefalt på én rundes fikstur

**Hva som ble hevdet:** B.Fernandes £12,0m → Palmer £9,7m, begrunnet med at Chelsea hjemme mot Hull er rundens beste kamp (2,75 projisert xG) og at United-blokken snur i GW6.

**Hva som var galt:** Fernandes har **3,05 xGI, høyest i hele ligaen**. Palmer har 1,41. Tallet sto i samme PDF, i en tabell jeg selv leste og gjenga. Jeg brukte publikasjonens fikstursdel og hoppet over dens egen produksjonsdel.

**Rotårsak:** en fersk sekundærkilde med ett tydelig budskap ble lest som ny informasjon i stedet for som én input blant flere. `01` hadde allerede avvist samme bytte 27. august, på samme type argument.

**Avledet regel:** *når en ekstern publikasjon peker på et bytte kontekstfilene allerede har vurdert og avvist, er utgangspunktet at avvisningen står. Den kan bare velte av et nytt tall, ikke av et nytt fikstur — fiksturet var kjent da avvisningen ble skrevet.*

### Feil 2 — to bytter presentert som uavhengige der det ene finansierte det andre

**Hva som ble hevdet:** Shaw → De Cuyper £4,8m som selvstendig alternativ til Shaw → Egan £4,1m.

**Hva som var galt:** Shaws salgspris er £4,4m og banken £0,0m. De Cuyper var kun finansierbar av de £2,3m Fernandes-salget frigjorde. Da Fernandes-byttet falt, falt De Cuyper med det — uten at jeg hadde sagt at de hang sammen.

**Rotårsak:** anti-drift-blokken i `CLAUDE.md` krever bank og klubbfordeling per bytteforslag, men ikke per **pakke**. Jeg regnet pakken samlet og presenterte den stykkevis.

**Avledet regel:** *når flere bytter foreslås i samme runde, oppgi finansieringsrekkefølgen eksplisitt — hvilket bytte som frigjør pengene et annet bruker. Et bytte som ikke lar seg gjennomføre alene skal merkes som betinget.*

### Feil 3 — rangering hentet fra mål der kilden også oppga xGA

**Hva som ble hevdet:** at `01`s kapteinsbegrunnelse var feil fordi Man Utd er «sjette best på xGA» og ikke «tredje dårligste forsvar».

**Statusen:** **den delen var riktig og er rettet i `01`.** Man Utd har 6 innslupne mål og xGA 4,08. `01` rangerte på mål der xGA lå i samme tabell.

**Men konklusjonen jeg trakk av den var feil:** jeg brukte rettelsen til å flytte kapteinsbindet fra Haaland til João Pedro, på et grovt regnestykke der hver spillers andel av eget lags xG ble ganget med lagets projiserte xG. Haaland har **1,24 xGI per 90 mot Pedros 0,68**. En andelsberegning på tre runders lag-xG er for grov til å velte nesten dobbel produksjon per minutt.

**Avledet regel:** *en rettelse av ett ledd i en begrunnelse gir ikke automatisk en ny konklusjon. Regn konklusjonen på nytt med det rettede leddet inne — den holder ofte, og da skal den stå.*

### Fellesnevner

Alle tre feilene gikk samme vei: **bort fra tall som allerede sto verifisert i kontekstfilene, mot en fersk kilde med høy overbevisningskraft og kort tidshorisont.** En ukespublikasjon er per konstruksjon fikstursorientert — den må ha noe nytt å si hver uke. Kontekstfilene er per konstruksjon strukturelle. **Når de to er uenige, er det som regel fordi de svarer på ulike spørsmål, ikke fordi den ene er oppdatert og den andre utdatert.**

⚠️ **Tidspress er ikke formildende, det er forsterkende.** Pakken ble levert 28 minutter før deadline. Ved under en time til deadline skal forslag som endrer troppens **struktur** (premiumslott, klubbfordeling, anti-drift over 5 prosentpoeng) ikke fremmes på en kilde som ble lest samme time.

### Filintegritet — `01` og `02` beskrev en tilstand som ikke fantes

Begge filene sto skrevet i fortid om Shaw → Egan og Tzolis → Ødegaard mens byttene faktisk ikke var utført. Troppstabellen, klubbfordelingen, anti-drift-tallet 48,0 % og frikjøpstallet 3 → 1 beskrev alle et lag som ikke eksisterte. Brukeren måtte selv opplyse om det.

**Avledet regel:** *et bytte føres i fortid først når brukeren har bekreftet at det er lagt inn i appen. Før det skrives det som **innstilling**, med et eksplisitt «ikke bekreftet gjennomført»-merke. Ingen nedstrømsberegning — anti-drift, klubbfordeling, frikjøpstall — oppdateres på en innstilling.*

## Ny regel, 25. august: skill spillerdata fra aggregatdata i FPL-API-et

**Elementnivået i API-et er pålitelig under runden. Aggregatfeltene i `events` er det ikke.**

Verifisert 25. august: `bootstrap-static` ga samtidig **korrekte** poengsummer per spiller (Calafiori 9, Tzolis 6, Raya 6, White 11 — alle bekreftet mot faktisk lagpoengsum) og **gale** rundetall: `average_entry_score: 36` mot faktisk **48**, `highest_score: 114` mot faktisk **131**. Samme svar, samme henting.

**Det utelukker at svaret var hurtiglagret** — da ville spillerdataene vært like gale. Feilen ligger i feltet, ikke i hentingen. Aggregatene skrives tilsynelatende først når `data_checked` blir `true`; fram til da står en delverdi der uten at noe markerer den som ufullstendig.

**Presisert 25. august etter låsing.** Da `data_checked` snudde til `true`, ble hvert felt sammenlignet mot verdien før låsing. Bare tre av dem hadde flyttet seg:

| Felt | Før låsing | Etter låsing | Dom |
|---|---|---|---|
| `average_entry_score` | 36 | **50** | **Ubrukelig før låsing** |
| `highest_score` | 114 | **131** | **Ubrukelig før låsing** |
| `highest_scoring_entry` | 331434 | 120245 | **Ubrukelig før låsing** |
| `ranked_count` | 8 904 519 | 8 903 411 | Brukbar |
| `chip_plays` | 814 606 / 250 816 | identisk | Brukbar |
| `most_selected` · `most_captained` · `top_element` | 411 · 411 · 115 | identisk | Brukbar |

**Regelen, endelig:** de tre **poengaggregatene** — rundesnitt, høyeste lag og hvilken entry som eier det — er verdiløse før `data_checked: true`. Resten av `events`-blokken er brukbar. `elements`-blokken og `fixtures`-endepunktet er gyldige straks kampen er ferdigspilt.

**Appen er heller ikke fasit før låsing.** Appen viste snitt **48** kl. 08:45, altså femten minutter før låsing. Fasit ble **50**. Både API-et og appen bommet, i hver sin retning. Ingen kilde er pålitelig på rundesnitt før 09:00 britisk tid dagen etter siste kamp.

**Generalisering:** at ett felt i en kilde er verifisert riktig, sier ingenting om nabofeltet. Nivå på kilde gjelder per felt, ikke per endepunkt. **Men det gjelder også motsatt vei:** at ett felt er galt, gjør ikke hele blokken gal. Første utkast til denne regelen satte åtte felter i karantene. Sju av dem var riktige.

## Ny regel, 21. august: kilder eldre enn fire uker brukes ikke

**Grense: artikler, pressekonferanser og oppstillinger publisert før ca. 24. juli 2026 er utenfor.** Gjelder nyheter, lagnytt, projeksjoner og prisdata — ikke historisk sesongstatistikk (CBIT-tall, målprosent, fjorårets minuttall) brukt som referansegrunnlag, som per natur er eldre.

**Hvorfor regelen kom:** si.com-artikkelen brukt i Szoboszlai-vurderingen viste seg å omtale Arne Slot som Liverpool-manager. Det er feil sesong — Iraola er bekreftet manager for 2026/27. Artikkelen datostemplet «8-25-25» var fra august **2025**, ett år gammel, og ville vært luket ut av firukersregelen alene, uavhengig av at feil manager også avslørte den.

**Praktisk konsekvens:** sjekk publiseringsdato **før** innholdet brukes, ikke bare når noe virker inkonsistent. Dette er en skjerpelse av kildehierarkiet under, ikke en erstatning for det.

⚠️ **Gjentatt 27. august, med signalet observert og ignorert denne gangen** — se feilloggen. Regelen tåler ikke å bli anvendt delvis: å oppdage at en kilde er fra feil periode og likevel bruke én annen detalj fra den er samme feil som å aldri sjekke datoen i utgangspunktet.

**Unntak, presisert 27. august:** strukturelle, fastlåste fakta som avgjøres én gang per sesong (europeisk kvalifisering, sluttabell, opprykk/nedrykk) faller **ikke** inn under firukersregelen selv om kildene er eldre enn fire uker — de endrer seg ikke slik lagnytt, skader og priser gjør. Samme unntakskategori som «historisk sesongstatistikk» over. Brukt til å lukke Chelseas europastatus i `01` med kilder fra mai 2026.

## Spillets regler er også fakta som må slås opp

**Verifisert 19. august:**

| | |
|---|---|
| Deadline GW1 | **Fredag 21. august, 18:30 BST = 19:30 norsk tid** |
| Bytter før første deadline | **Ubegrenset, gratis** |
| Priser før første deadline | **Låst.** «All prices will be locked until the Gameweek 1 deadline» — premierleague.com |
| Bindinger før deadline | £100,0m-taket, £0,0m i banken, maks 3 per klubb |
| Frikjøp fra GW1 | 1 per runde, rullerende, maks 5 banket |
| Prisendringer fra GW1 | Daglig, 00:00 britisk tid |

Dette står her fordi det ble antatt feil i fire dager. Rammebetingelsene i spillet er like mye et faktum som en pris eller en oppstilling, og skal verifiseres på samme måte. **Antagelser om regelverket har lengre halveringstid enn antagelser om spillere**, fordi ingen ny kamp motsier dem — de blir bare stående til noen sier ifra.

### Salgsprisregelen og hva den gjør med sidebytter

**Verifisert 19. august, premierleague.com og FFScout:**

| Bevegelse | Din salgspris |
|---|---|
| Spilleren **stiger** | Du beholder 50 % av gevinsten, avrundet ned til £0,1m. PLs ordlyd: *«you only get £0,1m of profit for every £0,2m that the player rises in cost»* |
| Spilleren **faller** | Du får det eksakte lavere beløpet. **Hele tapet, ingen buffer.** |

**Konsekvensen er asymmetrisk, og den rammer sidebytter mellom to like dyre spillere.** Med £0,0m i banken:

| Scenario | Salgspris | Kjøpspris | Utfall |
|---|---|---|---|
| Begge står i ro på £8,0m | 8,0 | 8,0 | Går |
| Din faller til £7,9m | 7,9 | 8,0 | **Blokkert** |
| Hans stiger til £8,1m | 8,0 | 8,1 | **Blokkert** |
| **Begge stiger £0,2m** | **8,1** | **8,2** | **Blokkert** |

Siste rad er den viktigste. To spillere som beveger seg helt likt, glir fra hverandre i dine hender, fordi du bare får halve stigningen mens du betaler hele. **Å eie den som stiger beskytter deg ikke.** Kapasiteten til sidebytter eroderer av seg selv for hver spiller du holder over tid.

**Regel:** £0,0m i banken er ikke et nøytralt valg. Det er et valg om å ikke kunne gjennomføre sidebytter etter GW1. Kostnaden for et prisfall måles ikke i prosent av lagverdien, men i om et planlagt bytte lar seg gjøre.

## VM 2026 — engangsforvrengning i åpningsrundene

VM ble spilt sommeren 2026 og sesongstarten er skjøvet en uke. Dette forsvinner rundt GW5–6, men dominerer de første rundene.

- **Finalehelgen 18.–19. juli:** England, Frankrike, Spania og Argentina. Disse spillerne fikk obligatorisk hvile og returnerte til klubbene rundt **10.–12. august** — omtrent ti dagers oppkjøring før deadline.
- **Kvartfinaletap eller tidligere:** returnerte i månedsskiftet juli/august. Vesentlig bedre forberedt.
- **Ikke i VM:** full oppkjøring. Dette er et reelt fortrinn i GW1–5 og undervurderes av markedet.

**Regel:** før du anbefaler en spiller til GW1–5, slå opp nasjonen hans og hvor langt den kom. Nasjonaliteten alene er ikke nok — sjekk om han faktisk var i troppen.

### Verifiserte utfall relevante for troppen

| Nasjon | Utfall | Klubbkonsekvens |
|---|---|---|
| Spania | Vant VM | Zubimendi og Merino sist tilbake av alle |
| England | Semifinale/finalehelg | Saka, Rice sist tilbake til Arsenal |
| Norge | Kvartfinale mot England, Haaland 7 mål | Haaland: null oppkjøringskamper |
| Portugal | Åttedelsfinale mot Spania | B.Fernandes: tre oppkjøringskamper |
| Kamerun | Kvalifiserte seg ikke | Mbeumo: full oppkjøring |
| Ungarn | Kvalifiserte seg ikke | Szoboszlai: lengste ferie i karrieren |
| Brasil | Deltok, men **João Pedro ikke uttatt** | Full sommer og full oppkjøring |

**Utvidelse av regelen:** det holder ikke å sjekke om nasjonen deltok. João Pedro er brasiliansk og ble ikke uttatt i det hele tatt. Sjekk troppslisten, ikke nasjonaliteten.

## Faste sjekker før hvert bytte

0. **Hva koster byttet i bytter?** Før første deadline: null. Fra GW1: ett frikjøp. Ikke anvend in-season-økonomi på førsesongen.
1. Er spilleren tilgjengelig? VM-status, skade, karantene.
2. Har han spilt oppkjøringsminutter, og når?
3. **Startet han generalprøven — og hvorfor?** Se avsnittet under.
4. Hva sier kampprogrammet de neste fem rundene? Slå opp i `fixtures2627.csv`.
5. Hva blir klubbfordelingen etter byttet? Maks 3 per klubb.
6. Hvor mange millioner av keeper- og forsvarsbudsjettet ligger på topplag etter byttet? Går tallet ned uten at det er bestemt, stopp.
7. **Hva står igjen i banken etterpå, og hvilke planlagte sidebytter blokkeres av det?** Se salgsprisregelen.
8. **Er hver kilde brukt yngre enn fire uker?** Se regelen øverst i filen.
9. **Er poengregelen slått opp i `05`, eller husket?** Ingen påstand om hvordan en poengsum er satt sammen, og ingen påstand om hva en regel sier, uten at den er lest i `05-spillets-regler.md`. Står den ikke der, skal det sies at den ikke står der.

## Minimumskrav før en spillervurdering — ført inn 17. oktober

Gjelder enhver konklusjon om å kjøpe, selge eller beholde en spiller, og hver kandidat han sammenlignes med. Kommer i tillegg til «Faste sjekker før hvert bytte». Bakgrunn: brukeren 17.10., «Du gjør ikke en grundig nok jobb», etter Fernandes-feilen i feilloggen. Listen er det konkrete svaret. Et ledd som ikke er gjort, skal stå i svaret som ikke gjort.

1. **Rundedata, ikke sum.** `scripts/forventning.py` gjør dette for alle spillere fra speilets `live/gw{n}.json`, og kontrollerer at rundene summerer til sesongtotalene. Oppslag i `element-summary/{id}/` via WebFetch trengs bare for det skriptet ikke dekker.
2. **Robust per 90.** Oppgi xGI per 90 for sesongen *og* uten beste kamp, og poeng uten beste runde. Skiller tallene seg mye, er det én kamp som bærer konklusjonen. Det skal sies. ⚠️ **Presisert 17.10., fjerde versjon:** tallet uten beste kamp er en følsomhetssjekk, ikke et estimat. I tilbaketesten treffer det like godt som hovedtallet (r 0,434 mot 0,433). Estimatet er skriptets «Sum», som veier årets kamper mot posisjon og startpris.
3. **Rangering regnes, skrives ikke.** «Nr. X» regnes ut fra `players.csv` i samme økt, med minuttgrensen oppgitt.
4. **Mekanisme før trend.** Tallene forklares med motstand (motstanderens xGC), rolle (siste oppstilling eller predikerte ellever, yngre enn fire uker), straffer (antall tatt, ikke «tar straffer») og lagets angrep. En trend påstås bare når alle enkeltrundene er sett. Å dele sesongen i to halvdeler er ikke en trendanalyse.
5. **Billigste likeverdige.** Sammenlign mot den billigste spilleren med samme underliggende nivå. Lagkamerater og egen tropp skal være med. Samme mål og samme snapshot for alle.
6. **Pris og marked.** Kjøpspris, salgspris (salgsprisregelen) og nettooverganger i runden.
7. **Kjedevirkning.** Hvilke rader i `02` påvirkes de to neste rundene, i frikjøp og bank.
8. **Lagnytt.** premierleague.com/injuries først, deretter klubbens side. Yngre enn fire uker.
9. **Alt som kan slås opp i økten, slås opp.** Et forbehold er bare lovlig når alle veier er prøvd og navngitt i svaret: `curl`, WebFetch, nettleser. Ett mislykket verktøy er ikke «blokkert».
10. **Konklusjonen merkes.** Oppgi hvilke ledd som er verifisert, hvilke som er utledet og hvilke som ikke er funnet.
11. **Minutter: rate og tilgjengelighet skilles.** Forventning = rate per 90 × forventede minutter framover. Hvert fravær i dataene får en årsak slått opp før forventede minutter settes. Skade som er over gir fulle minutter. Rotasjon eller innbytterrolle gir observert andel. Skadet nå gir 0. Skalering med minutter/540 brukes ikke — den teller et lukket fravær som framtidig. I skriptet: årsaken føres i `context/fravaer.csv`; uten rad flagges fraværet UAVKLART og telles som ikke-start.
12. **Terskelledd regnes fra rundetallene.** DC-poeng = 2 × andelen kamper over terskelen, talt i `live/gw{n}.csv`. Aldri fra snitt per 90. Regelen sto allerede (Egan, 12. september) og ble brutt i GW7-modellen. I skriptet krympes andelen mot posisjonssnittet (4 kamper); rapporten viser rå treff, f.eks. «4/6».
13. **Forventede poeng kommer fra `scripts/forventning.py`.** Aldri regnet for hånd i en økt. Se regelen under. **Byttepakker** — salg, kjøp, bank og frikjøp over to runder — regnes med `scripts/bytter.py` (punkt 8 i regelen under).

## Ny regel, 17. oktober: forventede poeng kommer fra `scripts/forventning.py`

Håndmodellen fra GW7-økten hadde seks feil, og to korreksjoner samme dag var også feil (feilloggen). Fra nå:

1. **Ingen forventede poeng regnes for hånd i en økt.** Les `analyse/forventning.md` (generert av CI fire ganger i døgnet, en halvtime etter speilet) eller kjør `python3 scripts/forventning.py` fra reporoten. `--spillere id,id` tar med kandidater, `--runder 6` endrer horisonten.
2. **Kontrollblokka øverst i rapporten skal være uten ❌**, og speilet yngre enn 26 timer, før tallene brukes. Feiler en kontroll — poengregler i API-et, rundedata mot sesongtotaler, en ugyldig rad i `fravaer.csv` — stopper skriptet og skriver ingenting. **Mens en runde pågår** inneholder sesongtotalene kamper som ikke er i grunnlaget. Spillere på lag som ikke har spilt i runden, kontrolleres strengt mot grunnlaget. Spillere på lag som har spilt (eller kan ha startet mens speilet ble hentet), kontrolleres mot grunnlaget pluss rundens live-fil, og avvik for dem er ⚠️, ikke ❌: tallene endres underveis, og bootstrap og live-fila hentes hver for seg (17.10. kl. 11:44 UTC: 7 mot 11 minutter for samme kamp).
3. **«Sum» og «Robust» oppgis begge.** Sum er estimatet. Robust er en følsomhetssjekk. Over fem runder bommer modellen i snitt med 5,1–5,8 poeng per spiller (MAE i tilbaketesten). En forskjell på noen få poeng mellom to spillere eller to planer er en svak preferanse, ikke en dom.
4. **Uavklart fravær** i troppen eller blant kandidatene slås opp og føres i `context/fravaer.csv` (id, navn, runder, årsak, kilde) før tallene brukes. Feil navn eller id stopper kjøringen.
5. **Modellen endres bare med tilbaketest på begge sesongene:** `python3 scripts/historikk.py tilbaketest --minutter-fra 2024-25` (2025/26) og `python3 scripts/historikk.py tilbaketest --sesong 2024-25 --faktorer-fra 2025-26 --minutter-fra 2025-26` (utenfor utvalget). Endres minuttkalibreringen, kjøres også `python3 scripts/historikk.py minutter`. Endringen beholdes bare hvis r ikke blir dårligere i noen av dem. Tallene føres i docstringen, og testene skal passere: `python3 -m unittest discover -s scripts -p "test_*.py"`.
6. **Modellen er ikke en beslutning.** Den rangerer spillere på forventning. Klubbfordeling, bank, salgspris og frikjøp vurderes fortsatt etter anti-drift-reglene.
7. **Hver sannsynlighet modellen bruker, kalibreres i grupper mot utfall, utenfor utvalget, før den brukes til beslutninger.** Et snitt som treffer, er ikke kalibrering: det skjulte at faste startere fikk P(start) = 1,00 (feilloggen). Status 17.10.:

   | Sannsynlighet | Status | Grunnlag |
   |---|---|---|
   | Start og spille | ✅ Kalibrert per runde fram (`START_KAL`, `SPILL_KAL`) | Fast starter: 0,91–0,92 spådd mot 0,89–0,90 faktisk rett etter grunnlaget, 0,82 mot 0,79–0,80 sju runder fram. Reserver fortsatt for lavt |
   | Clean sheet per lagkamp | ✅ Innenfor støy | Grupper 0,1–0,4: avvik −0,05 til +0,05, uten fast retning mellom sesongene (~700 lagkamper per sesong) |
   | DC-treff per start | ⚠️ Innenfor 5 prosentpoeng, unntatt øverst | Spådd 0,65, faktisk 0,57 i øverste gruppe (81 starter, 2025/26). Bare én sesong har DC |
   | Tilgjengelighet ved FPL-flagg «d» (19.11.) | ⚠️ Delvis | `scripts/sjanse.py`, 2026/27 GW3–10. Neste runde: modell = FPL-sjansen; faktisk 0,43/0,55/0,54 av forventet for 25/50/75 %. Rundene etter: modell 1,00; faktisk 0,87–1,08 for spillere som var borte to+ runder, men 0,64–0,71 for spillere som spilte med flagget. Ikke endret: én sesong, overlappende observasjoner, ingen historikk å teste utenfor utvalget |

8. **Byttepakker regnes med `scripts/bytter.py`, aldri for hånd.** Skriptet leser tropp, bank, innkjøpspriser og frikjøp fra speilet, kontrollerer bankkjeden og frikjøpene mot historikken, og søker gjennom bytter i de to neste rundene med salgspris, bank, klubbgrense og minuspoeng. Lagets poeng regnes med elleveren, kapteinen og innbytterne etter `05`. Bytter gjort etter siste speiling føres inn med `--ekstra-bytter`. Rapporten (`analyse/bytter.md`) gir beste plan totalt, beste plan som selger hver spiller, og anti-drift for de tre beste. Den er et verktøy, ikke en beslutning: minimumskravene gjelder for spillerne som kommer inn.

**Validering, 17.10., femte versjon:** forventet mot faktisk poeng, målrunde GW4–38, alle spillere med minst én start. Minuttkalibreringen er tilpasset på den andre sesongen.

| Sesong | Horisont | r modellen | r poeng per kamp | r gammel håndmodell | MAE modellen |
|---|---|---|---|---|---|
| 2025/26 (delvis i utvalget) | 1 runde | **0,433** | 0,345 | 0,353 | 1,74 |
| 2025/26 | 5 runder | **0,560** | 0,486 | 0,502 | 5,77 |
| 2024/25 (utenfor utvalget) | 1 runde | **0,469** | 0,392 | 0,401 | 1,58 |
| 2024/25 | 5 runder | **0,629** | 0,562 | 0,579 | 5,13 |

Modellen har også lavest MAE i alle fire. Den forklarer om lag 20 % av variansen i én runde og 30–40 % over fem — FPL-poeng er støyete, og modellen er et rangeringsverktøy, ikke en fasit. Snittet ligger 4–6 % under fasit; avviket sitter hos spillere med lav startandel.

**Testet og forkastet:** forrige sesongs xG/xA per spiller som utgangspunkt i stedet for startprisen. Ingen gevinst i noen vekting (r endret seg under 0,005 i begge sesonger). Startprisen fanger historikken.

## Generalprøven er det sterkeste signalet — men les årsaken

Den siste oppkjøringskampen før seriestart er der trenere stiller opp med det de faktisk planlegger å bruke.

**Hierarki for oppstillingsbevis, sterkest først:**

1. **Community Shield 16. august** — konkurransekamp om et trofé. Gjelder kun Arsenal og Man City, men rangerer over alt annet for de to.
2. Generalprøven (siste oppkjøringskamp før seriestart)
3. Nest siste kamp, hvis generalprøven mangler
4. Trenerens uttalte planer i pressekonferanse
5. Prediksjonsartikler og projeksjoner fra tredjepart

**Årsaksregelen — gjelder begge veier.** En oppstilling er bare bevis hvis du vet hvorfor den ser slik ut.

- **Benket ≠ degradert.** En sen VM-returnerende som benkes bygger minutter. Se hvem som kom inn for ham.
- **Startet ≠ etablert.** En spiller som starter fordi erstatteren signerte for tre dager siden, holder drakten — han eier den ikke. Sjekk signeringsdatoene til konkurrentene før du leser en start som bekreftelse.
- **Regelen gjelder begge spillerne i et bytte.** Hvis du sjekker årsaken for den du vurderer å selge, må du sjekke den for den du vurderer å kjøpe. Mbeumo-feilen 19. august oppsto fordi årsaken ble undersøkt for Egan og ikke for Cunha.

**Underregel, ny 19. august: les referatets forklaring, ikke bare oppstillingen.**
Oppstillingen er nivå 2-bevis. Men når oppstillingen hentes fra et kampreferat, står forklaringen på oppstillingen som regel i samme tekst — hvem som trengte minutter, hvem som gjorde sin første start, hvem som nettopp var syk. **Å plukke XI-en ut av et referat og ignorere avsnittet under den, er å velge bort det sterkeste tilgjengelige årsaksbeviset.** Dette skjedde med Milan-kampen 15. august.

**Underregel, ny 19. august: hedget ordlyd i sekundærkilde er ikke et åpent punkt.**
Når en sekundærkilde skriver at noe *kan* skje, er det ikke et bevis for usikkerhet — det er fravær av bevis. Slå opp primærkilden før du fører det som åpen risiko. Vicario-punktet sto som «betinget, ikke bekreftet» i `01` i to døgn på grunnlag av ordet *could* i en Scout-artikkel, mens Dúbravka var signert som Kinskys toer i juni og Vicario var på vei til Juventus.

## Kildehierarki

0. **`05-spillets-regler.md` for alt som gjelder spillets regler.** Bygget på FPLs egen regelside (Help → Rules), lastet ned 22. august 2026. Den slår enhver artikkel, også premierleague.coms egne nyhetssaker, fordi den er regelverket og ikke en omtale av det.
1. Klubbens egen nettside for kamper og signeringer
2. `fixtures2627.csv` i prosjektet — validert mot åtte uavhengige ankere, **men kun på rundenivå**, ikke kampdato
3. Premier Leagues egne sider for regler og priser
4. Fantasy Football Hub eller tilsvarende for projeksjoner — bra på tilgjengelighet, ikke bruk dem som fasit på sesonglang verdi
5. Sekundærkilder som FFScout og RotoWire — gode på analyse, men gjenta aldri en fikstursvurdering derfra uten å se kampene selv

### xgstat.com — ført inn 12. september 2026

`xgstat.com` er bygget på Wyscout-event-data (spillerbildene serveres fra `cdn5.wyscout.com`). FPLs egne `expected_goals` og `expected_assists` kommer fra Opta. **Dette er to uavhengige målinger av det samme fenomenet, og de gir to forskjellige tall.** Et avvik er ikke en feil i noen av dem, og er aldri i seg selv et signal.

Høstes av `scripts/fetch_xgstat.py` i `fpl-data` til `data/xgstat_fpl.csv` og `data/xgstat_players.csv`, tilgjengelig via `raw.githubusercontent.com` som resten av mirroren. Nettstedet har ikke noe API — sidene er ISR-prerendret HTML som parses direkte.

**Rangering: nivå 4. xgstat er aldri fasit på noe som gir poeng.**

| Felt | Rangering | Hvorfor |
|---|---|---|
| `pts`, `bonus`, `price`, `owned_pct`, `mins`, `cs`, `goals`, `assists` | **Ikke bruk.** `fpl-data` er nivå 0 | FPL definerer disse. En avvikende verdi hos xgstat er en avvikende avlesning, ikke en korreksjon |
| `defcon` | **Redundant.** Bruk `players.csv` (nivå 0) | Verifisert 12. september: identisk med FPLs `defensive_contribution` i 482 av 482 tilfeller |
| `xg`, `xa`, `xgi`, `xgi_l5`, `def_actions`, `rating` | Nivå 4 — andre mening, ikke fasit | Uavhengig av Opta. Brukes til å teste om et FPL-xG-tall er et blaff, aldri til å overstyre det |
| `pens`, `corners`, `fk` | Nivå 4 | Setpiece-roller endrer seg raskere enn tabellen. Verifiser mot klubbkilde (nivå 1) før et bytte hviler på det |
| `next1_date`–`next3_date` | Nivå 2 | Kampdato lest ut av fikstur-lenkene. `fpl-data/fixtures.csv` slår den |

**Taket er 500 spillere.** Begge tabellene stopper på rang 500 uavhengig av minutter — rang 500 er en spiller med 0 spilte minutter. `players.csv` har 652. **Fravær fra xgstat er ikke et signal.** En spiller kan mangle fordi han er nummer 501, ikke fordi han er uinteressant.

**Sidegrensene overlapper.** Rang 250 og 251 er samme spiller, likeså 450 og 451. Skriptet dedupliserer på `row_id`. Første fulle kjøring 12. september 2026 ga **498 unike i `xgstat_fpl.csv` og 499 i `xgstat_players.csv`** — FPL-tabellen har to overlapp, spillertabellen ett. Får du 500 i noen av dem, er dedupliseringen brutt og spillere telles dobbelt.

**De to tabellene dekker ikke de samme spillerne.** De sorteres ulikt og kappes hver for seg på 500, så utvalgene spriker. Målt 12. september: **416 `row_id` finnes i begge**, 82 bare i FPL-tabellen, 83 bare i spillertabellen — 581 distinkte spillere til sammen, mot 652 i `players.csv`. **En join mellom de to gir 416 rader, ikke 498.** Mangler en spiller xG i det sammenstilte settet, er det utvalgsgrensen og ikke et datahull.

**Ingen FPL element-id noe sted.** Join går på `slug` eller `row_id`, som er xgstats egne nøkler. Førstegangsmapping mot `players.csv` må gjøres på navn + lag, og `name` er kortnavnet fra nettsiden, ikke `web_name`.

**To kolonnegrupper finnes ikke som tall.** «Form»-sparklinen og over/underprestasjon (Goals vs xG, Assists vs xA, G+A vs xGI) er ren SVG uten tekst. Regn dem selv fra `goals - xg`. Ikke oppgi dem som hentet fra xgstat.

#### Avstemmingsregel: rundeporten går på `pts`, ikke på minutter

**Sammenlign aldri et tall fra xgstat med et tall fra `players.csv` uten først å ha bekreftet at filene står på samme runde — og bruk et felt FPL *definerer* som anker, ikke et felt begge kilder måler selv.**

Ankeret er `pts` mot `total_points`. Kontroll 12. september 2026, 483 matchede spillere:

| Felt | Enige | Hvorfor |
|---|---|---|
| `bonus` | 483/483 (100 %) | FPL definerer det, xgstat gjengir |
| `pts` | 482/483 (99,8 %) | FPL definerer det, xgstat gjengir |
| `goals` | 482/483 (99,8 %) | Samme hendelse, samme telling |
| `assists` | 459/483 (95,0 %) | **Ulik definisjon.** FPL har egne assist-regler (retur, vunnet straffe) |
| `mins` | 105/483 (21,7 %) | **Ulik definisjon.** Se under |

`scripts/reconcile_xgstat.py` i `fpl-data` kjører porten og nekter å sammenligne videre når den er stengt.

#### Minutter er to forskjellige størrelser, ikke to avlesninger av samme

xgstat teller **faktisk spilletid inkludert tilleggstid**. FPL kapper på **90 per kamp**. De blir aldri like, uansett hvor ferske begge filene er. Forholdet er stramt: for 185 spillere med minst 180 FPL-minutter ligger `xgstat/FPL` mellom **1,043 og 1,122**, median **1,078**.

Mekanismen er bevist per klubb. Alle spillere med nøyaktig 270 FPL-minutter har samme xgstat-verdi innen samme klubb — summen av klubbens tre kampvarigheter:

LEE 286 · TOT 287 · FUL 289 · HUL 289 · MCI 289 · COV 290 · BHA 292–293 · NFO 292 · BOU 293 · CHE 294 · IPS 294 · NEW 294–295 · AVL 295 · CRY 295 · BRE 296 · EVE 296–298 · SUN 297 · ARS 298 · LIV 298 · MUN 298

De seks klubbene med to verdier spriker med ett til to minutter — avrunding rundt byttetidspunkt.

**Konsekvens:** bruk aldri xgstats `mins` i en FPL-sammenheng. Til per-90-beregninger er de to nevnerne ikke utbyttbare.

#### Verifisert 12. september: xgstats `defcon` **er** FPLs `defensive_contribution`

482 av 482 identiske. Snittdifferanse 0,00, spenn 0 til 0 — ikke et nært treff, et eksakt treff. **Kolonnen er redundant.** Bruk `players.csv`. Det åpne punktet er lukket.

#### To kjente defekter i xgstats minuttkolonne

To spillere har 0 minutter hos xgstat mens FPL har minutter, samtidig som `pts` stemmer:

| Spiller | FPL minutter | FPL mål | xgstat `mins` |
|---|---|---|---|
| Clarke (IPS) | 43 | 1 | 0 |
| Fofana (CHE) | 157 | 0 | 0 |

Clarke mangler også målet hos xgstat. **Alle per-90-rater hos xgstat er verdiløse for disse to.** Skriptet flagger dem ved hver kjøring, så listen holder seg oppdatert av seg selv.

#### Kilden kan bare høstes fra egen maskin — verifisert 12. september 2026

xgstat ligger bak **Vercel Attack Challenge Mode**. Fra en GitHub-runner (pdx1) ble *første* kall besvart med `HTTP 429`, `X-Vercel-Mitigated: challenge`, `X-Vercel-Challenge-Token` og en «Vercel Security Checkpoint»-side. Fra Steins egen maskin går samme kall gjennom med `200` og `x-vercel-cache: HIT`.

**Dette er ikke en kø og ikke en volumgrense.** Utfordringen løses ikke opp av seg selv, så gjentatte forsøk er bare støy mot en side som allerede har sagt nei. Første versjon av skriptet brukte 11 minutter og 31 sekunder på å treffe samme URL ti ganger før den ga opp. Skriptet avbryter nå umiddelbart når `X-Vercel-Mitigated` er satt.

**Konsekvens for arbeidsflyten:** høstingen kan ikke ligge i `fpl-snapshot`-mønsteret. Den kjøres av `scripts/xgstat-local.sh` via launchd på egen maskin, som committer og pusher til mirroren. Faller den ut, er `xgstat_*.csv` i repoet stale mens resten av `data/` er fersk — sjekk `git log -1 -- data/xgstat_fpl.csv` før du bruker dem.

**Senere samme dag: også egen maskin ble utfordret.** Etter dagens høsting svarte xgstat `429` på både curl-UA og browser-UA fra Haugesund-IP-en, mot `200` få timer før. Utløsende trafikk var vår egen — nærmere hundre sideforespørsler på halvannen time, inkludert en retry-storm på ti kall mot samme URL.

**Regelen som følger av det:** xgstat er en liten uavhengig side uten API. Automatisert høsting derfra er ikke en rettighet robots.txt gir oss, uansett hva den tillater. Ingen planlagt jobb mot xgstat før vi har spurt dem. Manuell kjøring, sjelden, når en runde faktisk krever det.

Å omgå utfordringen — hodeløs nettleser, UA-rotasjon, proxy — er ikke et alternativ og skal ikke foreslås. Vil vi ha stabil tilgang, spør vi xgstat.

### Snapshot-repoet — ført inn 3. september 2026

`github.com/steinim/fpl-data` speiler FPL-APIet på timeplan og er tilgjengelig fra `bash_tool` via `raw.githubusercontent.com`. **Innholdet er APIets egne felt, ikke en omtale av dem** — for din egen tropp, egne poeng og egen plassering rangerer det på **nivå 0**, på linje med `05`. For spillerdata gjelder fortsatt skillet i «Ny regel, 25. august»: spillerfelt er fasit etter låsing, aggregatfelt er det ikke.

| Sti under `data/` | Innhold | Rangering |
|---|---|---|
| `entry/history.csv` | Per runde: `points`, `gw_rank`, `overall_rank`, `total_points`, `value`, `bank`, `transfers`, `hit`, **`bench_points`** | Nivå 0 for egen tropp **etter låsing**. ⚠️ Ikke fasit for inneværende runde — se regelen 7. september |
| `entry/picks/gw{n}.csv` | Ditt laguttak per runde med `multiplier`, `captain`, `vice`, `minutes`, `raw_points`, `effective_points`, `bps`, `bonus` | Nivå 0 for egen tropp |
| `live/gw{n}.csv` | Alle spilleres rundefasit: minutter, mål, assist, clean sheet, redninger, `defensive_contribution`, bonus, BPS, `total_points` | Nivå 0 **etter** låsing 09:00 UK |
| `players.csv` | 652 spillere: pris, eierandel, form, `ep_next`, `status`, `news`, overganger inn/ut denne runden | Nivå 0 på spillerfelt, **ikke** på aggregat |
| `events.csv` | Rundesnitt, høyeste score, mest kapteinet, **antall spilte chips per type** | Delt: `chip_plays`, `most_captained` og `most_selected` er nivå 0 straks runden er spilt. **`average_entry_score` og `highest_score` er verdiløse før `data_checked: true`** — se «Ny regel, 25. august» |
| `fixtures.csv`, `fixtures.json` | APIets eget kampprogram med kampdato | **Slår `fixtures2627.csv` på kampdato**, som kun er validert på rundenivå |

**`bench_points` spores hver runde.** Den er utløseren for Bench Boost i `02` og er den eneste direkte målingen av om benken faktisk er verdt en chip.

#### Ny regel, 7. september: rundesummen i `entry/history.csv` verifiseres mot summen av `picks/gw{n}.csv`

**Oppdaget i GW3-retrospektivet.** `entry/history.csv` ga **31 poeng** og **OR 1 246 660** for GW3. Summen av `effective_points` i `entry/picks/gw3.csv` ga **54**, og hver enkelt spillerpoengsum ble kontrollert mot `05` og stemte på detaljnivå. Begge kilder var internt konsistente: 31 poeng forklarer rankfallet fra 669 925.

**Metoden ble validert mot en låst runde før dommen falt.** `picks/gw2.csv` summerer til **120** startellever og **10** på benken — identisk med `entry/history.csv` for GW2. Summeringen er altså riktig.

**Avviket var 23 poeng og lot seg forklare eksakt:** søndagskampene Everton–United (Shaw 4, B.Fernandes 2, Mbeumo 8) og Arsenal–Chelsea (Calafiori 2, Tzolis 5, João Pedro 1) = 22, pluss ett bonuspoeng til N.Williams som ennå ikke var tildelt. `bench_points` sto derimot riktig på 13, fordi alle fire benkespillere spilte fredag og lørdag. **En stale fil kan ha riktige felter.**

**Rotårsak i mirroren:** `snapshot.json` har **én** `fetched_at` for hele kjøringen. Slår hentingen av et enkeltendepunkt feil, blir den gamle filen stående, og fellesstempelet får den til å se fersk ut. Ingenting i utdataene markerer forskjellen.

**Regelen:** rundesummen i `entry/history.csv` er ikke fasit for en runde der `events.csv` har `finished: false`. Den verifiseres mot summen av `effective_points` i `entry/picks/gw{n}.csv`, som igjen hviler på `live/gw{n}.csv`. Ved konflikt vinner spillernivået — samme skille som «Ny regel, 25. august» trekker mellom `elements` og `events`, nå utvidet til entry-endepunktene.

❌ **Feilrettet 8. september. Appavlesningen 7. september var også ulåst.** Det ble ført at faktisk GW3 var «54 poeng, OR 850 111, bekreftet fra appen», og at `overall_rank` i fila var stale med 396 549 plasser. **Poengsummen holdt. Ranken gjorde det ikke.** Etter låsing (`events.csv`: `finished: true`, `data_checked: true`) gir `entry/history.csv` **54 poeng og OR 638 377**, med `gw_rank` 4 127 256 og total 220 — internt konsistent og konsistent med `picks/gw3.csv`. GW3 var en forbedring på 31 548 plasser, ikke et fall på 180 186. Regelen **«`overall_rank` og `gw_rank` fra en ulåst runde skal aldri siteres» står ved lag** — den ble brutt i samme økt som den ble skrevet, se feilloggen rett under.

**Foreslått endring i `fpl-data`, ikke gjennomført:** `fetched_at` per fil i `snapshot.json`, og at skriptet nekter å overskrive raden for en runde der `finished: false` uten å merke den `provisional`.

#### Feillogg 8. september: regelen ble skrevet og brutt i samme økt

**Hva skjedde.** 7. september ble regelen «`overall_rank` og `gw_rank` fra en ulåst runde skal aldri siteres» ført inn i denne fila. I samme økt ble OR 850 111 lest fra appen for den samme ulåste runden, ført som bekreftet fasit i `01`, og brukt til å bygge en ny mekanismeforklaring — chip-asymmetri — som deretter ble skrevet inn i `02` tre steder. Fasiten etter låsing er 638 377. Hele forklaringen hvilte på et tall som var feil med 211 734 plasser og med **motsatt fortegn**.

**Rotårsak.** Regelen ble formulert med `entry/history.csv` som utløser i stedet for rundens låsestatus som mekanisme. Da appen ble konsultert, framsto den som en annen kilde og dermed utenfor regelen. Den er ikke det: appen leser samme API mens feltet føres inn. **Dette er et brudd på Regel 8 — riktig regel, feil festepunkt.**

**Forsterkende faktor.** Poengsummen ble verifisert i tre ledd (`picks` × `live` × `05`). Ranken ble lest én gang, fra én kilde, uten motkontroll — og det var ranken hele omskrivingen hvilte på. **Verifiseringsinnsatsen gikk til tallet som allerede var i tvil, ikke til tallet som bar konklusjonen.**

**Avledet regel 1:** ingen rankverdi for en runde føres i noen fil før `events.csv` har `data_checked: true` for runden. **Dette gjelder alle kilder, inkludert appen og skjermbilder derfra.** Er runden ulåst, føres feltet som «ikke tilgjengelig», ikke som «foreløpig».

**Avledet regel 2:** når ett enkelt tall er premisset for en omskriving av flere seksjoner eller filer, skal det tallet verifiseres mot minst to uavhengige ledd **før** omskrivingen starter. Størrelsen på verifiseringen følger hva konklusjonen hviler på, ikke hvor mistenkelig tallet ser ut.

**Avledet regel 3:** en mekanismeforklaring som utledes av étt observert tall i samme økt som tallet leses, merkes som hypotese til tallet er låst. «Chip-asymmetri koster rank» ble skrevet som konstatert mekanisme i to filer på grunnlag av étt ulåst datapunkt, og det datapunktet peker nå motsatt vei.

#### Feillogg 8. september: verktøytilgjengelighet påstått uten kontroll

**Hva skjedde.** Det ble ført i et svar at «Filesystem-verktøyet er ikke tilgjengelig i denne økta», og patchen ble levert som tekst på det grunnlaget. Verktøyet var tilgjengelig; det kreves bare et verktøysøk for å laste det.

**Rotårsak.** Fravær i den umiddelbart synlige verktøylista ble lest som fravær i økta. **«Fant ingen» ført som «finnes ingen»** — nøyaktig det verifiseringsregel 1 forbyr, anvendt på verktøy i stedet for på data.

**Avledet regel 4:** før det påstås at et verktøy eller en datakilde mangler, skal det søkes etter. Verifiseringsregel 1 gjelder også egne kapabiliteter.

#### Feillogg 8. september: websøk brukt der svaret allerede sto i `04` — og svaret ble dårligere

**Hva skjedde.** En Maresca-uttalelse om at Haaland må hvile ble lagt fram. Claude verifiserte sitatet, oppdaget via websøk at City spiller ligacup i uka før GW5, og presenterte det som et nytt funn som falsifiserte GW5-premisset i `02`. `04` hadde kampen fra før — **Man City–Norwich torsdag 17. september 19:30, nivå 1, mancity.com 28. august** — sammen med flyttingen av ligakampen og snuoperasjonstabellen på 66,5 timer.

**Følgefeil.** Fordi `04` ikke ble lest, ble kampdatoen levert som «uke fra 14. september, dag ikke bekreftet», med torsdagsdatoen tilskrevet en nivå 5-kilde (CityXtra) og eksplisitt merket usikker. **En nivå 1-bekreftet dato ble nedgradert til ubekreftet fordi kilden som allerede hadde bekreftet den ikke ble åpnet.** Rotdiagnosen ble også feil: det ble ført som at cupkalenderen aldri ble kontrollert 3. september, mens den faktisk var kontrollert og skrevet ned — i feil fil i forhold til konklusjonen som ble trukket.

**Rotårsak.** Spørsmålet ble lest som et nyhetsspørsmål (uttalelse → søk) i stedet for et kalenderspørsmål (dato → `04`). CLAUDE.md sier eksplisitt at `fixtures2627.csv` er rundenivå og at `04` er kilden for dato og klokkeslett.

**Avledet regel 5:** berører et svar en kampdato, et klokkeslett eller en deadline, åpnes `04` **før** det søkes på nettet. Websøk brukes til å finne det `04` ikke har, ikke til å gjenoppdage det `04` har.

**Avledet regel 6:** før en motsigelse i en kontekstfil føres som et manglende oppslag, skal de øvrige filene søkes for samme faktum. Motsier to filer hverandre, er feilen en inkonsistens mellom dem — og feilloggen skal beskrive den som det, ikke som et hull i verifiseringen.

**Hva feilen faktisk var i `02`:** TC-raden ble skrevet 3. september med premisset «full uke uten midtukekamp foran seg» samme døgn som `04` inneholdt torsdagskampen. Konklusjonen (GW5) står, premisset er skrevet om 8. september, og kontrollposten har fått et trinn 2 etter cupkampen.

⚠️ **Kolonnen `finished` i `fixtures.csv` er per 7. september `False` for alle ti GW3-kamper, også de som har sluttresultat.** Kolonnen er dermed ikke brukbar som ferdigsignal. Bruk `events.csv`-feltene `finished` og `data_checked` for runden, og tilstedeværelsen av `home_score`/`away_score` for enkeltkampen.

#### Ny regel, 4. september: etter et overgangsvindu følger minuttene spilleren, ikke klubben

I `players.csv` er `team` og `team_short` oppdatert til **ny** klubb i samme øyeblikk overgangen registreres, mens `minutes`, `starts`, `total_points`, `bps` og `form` er **sesongsummer opptjent hos den gamle**. Feltene står side om side i samme rad uten at noe markerer skillet.

Verifisert 4. september, dagen etter at vinduet stengte:

| Spiller | Rad i `players.csv` | Hvor tallene faktisk er opptjent |
|---|---|---|
| Ndiaye | MCI, MID, £6,0m, **180 min, 2 starter, 13 p** | Everton, GW1–2 |
| Enzo | MCI, MID, £6,9m, **25 min, 0 starter** | Chelsea, GW1–2 |
| Iroegbunam | HUL, MID, £5,0m, 4 min | Forrige klubb |

**Regelen:** for en spiller som har byttet klubb i vinduet er minuttall i `players.csv` **historikk**, aldri rolle- eller startbevis i den nye klubben. En rad som viser 180 minutter og to starter under ny klubb er ikke to starter for den klubben. Rollebevis krever oppstilling etter overgangen — samme krav som ellers i denne filen. **Prisen, klubben og posisjonen i samme rad er derimot gyldige straks** (nivå 0 på spillerfelt), og var korrekte for alle 22 navn kontrollert 4. september.

**Praktisk:** `live/gw{n}.csv` er den eneste veien til hva en spiller gjorde i en bestemt runde. `players.csv` kan ikke splitte sesongsummen på klubb.

**Regel ved konflikt mellom projeksjon og oppstilling:** oppstillingen vinner. En projeksjon er en gjetning skrevet før kampen; en oppstilling er trenerens observerte valg.

**Regel ved konflikt mellom to samtidige projeksjoner:** flertall blant uavhengige kilder vinner over en enkeltstående avviker, men flertallet skal navngis, ikke bare telles. To kilder som uavhengig lander på samme svar med dager mellom seg veier tyngre enn én kilde samme dag som avviker.

| Tilfelle | Projeksjonen sa | Oppstillingen viste | Vi fulgte |
|---|---|---|---|
| Slater, 13.–15. aug | Scout: startplassen er «diskutabel» | Startet i pivot mot Nice 15. aug | Oppstillingen |
| Mbeumo, 15.–17. aug | Scout: ventes å spille spiss, bedre valg enn Cunha | Cunha startet på nieren mot Milan 15. aug, Mbeumo inn for ham | Oppstillingen — punktet står åpent |
| Egan, 15.–19. aug | Clarke: ikke i Hulls XI | Startet mot Nice 15. aug | **Ingen av dem — årsaksregelen avgjorde.** Mendy signerte 12. aug og satt på benken. |
| Szoboszlais rolle, 18.–21. aug | Yahoo (18.8.) og Sportsmole (21.8.): sentral midtbane med Gravenberch. 3addedminutes (21.8.): høyrekant | — | **Topartskonsensusen** (Yahoo + Sportsmole, uavhengige, fire dager mellom seg) foran enkeltkilden samme dag |

**Merk om premierleague.com:** nettstedet motsier seg selv. 17. august skrev Scout at Mbeumo ventes å spille spiss i Seskos fravær; samme dag førte Adrian Clarke Sesko i Uniteds XI. Samme artikkel fører Saliba og Timber i Arsenals XI og skriver i notatet under at begge er skadet. **Clarkes XI-artikkel er en fullt-skadefri-projeksjon merket som GW1-verktøy.** Behandle den som nivå 5, og bare på signeringer og roller.

**Scout Selection er en eierandelsprediktor, ikke en anbefaling.** Alt som står der blir høyt eid. Å avvike er ikke gratis, men å konvergere koster hele separasjonskilden. Se `01`.

## Verifisert 19. august: BPS-endringene 2026/27

Tesen i `02` var delvis feil og ble etterprøvd mot fire uavhengige kilder.

| Endring | Innhold | Konsekvens |
|---|---|---|
| CBI | 1 BPS per **tre**, mot 1 per to | Rammer stillestående midtstoppere |
| Takler | **Urørt — 2 BPS, verifisert begge sesonger** | Holdende midtbanespillere rammes lite |
| Ballerobringer | 1 per 3 i 2026/27. **2025/26-verdien er ikke verifisert** | «Urørt» kan ikke hevdes |
| Å bli taklet | **−1-straffen fjernet** | Ballbærere og offensive backer vinner |
| Keeperredning | **Netto per skudd er uendret.** 2025/26: 3 i boksen, 2 utenfor. 2026/27: 2 for enhver redning + 1 for skudd i boksen = 3 i boksen, 2 utenfor | Gevinsten ligger *ikke* i skuddredninger |
| Keeper, reell gevinst | Redninger som **ikke** kommer av et skudd (f.eks. innlegg via medspiller) gir nå 2 BPS der de før ga null, pluss big chance-kategorien | Favoriserer travle keepere — men av en annen grunn enn tidligere ført |
| Keeper, ny kategori | **+1 for big chance-redning** | Samme retning |
| DefCon | **Uendret** (10 CBIT / 12 CBIRT → 2 poeng) | Der forsvarsverdien fortsatt ligger |

**Størrelsesorden:** BPS avgjør kun bonus, maks 3 poeng per kamp, i konkurranse. En midtstopper taper anslagsvis 5–10 bonuspoeng over en sesong. **Tesen er nedgradert fra «viktigste enkeltendring» til andreordens rebalansering.**

## Rundeporten kjørt en andre gang, 12. september før GW4-deadline

Uavhengig kjøring på samme filpar, matchet på lag + normalisert navn i stedet for `row_id`-mappingen i `reconcile_xgstat.py`:

| | Denne kjøringen | Kjøringen ført inn over |
|---|---|---|
| Matchede spillere | 474 av 498 | 483 |
| `bonus` enige | **474/474 (100 %)** | 483/483 (100 %) |
| `pts` enige | **473/474 (99,79 %)** | 482/483 (99,8 %) |
| Unike `row_id` | 498 / 499 | 498 / 499 |

24 rader var tvetydige på navnematch og ble **utelatt, ikke tvangsmatchet**. Samme treffrate fra en uavhengig matchemetode er en reell bekreftelse av porten, ikke en gjentakelse av den. **Porten var åpen ved GW4-deadline.**

## Lagverdi er ikke salgsverdi — ført inn 12. september 2026

Appens **«Squad value»** er summen av spillernes *dagens priser*. **Salgsverdien** — det du faktisk kan bruke i et bytte — er summen av *salgsprisene*, som er lavere for hver spiller som har steget siden kjøp.

Målt 12. september før GW4:

| | Beløp |
|---|---|
| Sum dagens priser (det appen viser) | **£100,1m** |
| **Sum salgspriser (det du kan bruke)** | **£99,8m** |
| Differanse | **£0,3m** |

Differansen er halvparten av Calafioris (+£0,3m) og João Pedros (+£0,2m) stigninger, avrundet ned per spiller. Netto siden GW1, inkludert fire prisfall i troppen: **−£0,2m kjøpekraft uten et eneste bytte.**

**Regel:** planlegg aldri et bytte mot «Squad value». Den overvurderer hva du har råd til, og feilen vokser med hver spiller som stiger. Til planlegging brukes salgsprisen per spiller, regnet etter tabellen i salgsprisregelen over.

**Dette er salgsprisregelens spådom fra august, realisert.** Filen skrev 19. august at «£0,0m i banken er et valg om å ikke kunne gjennomføre sidebytter etter GW1». 12. september sto troppen **£0,3m** unna den eneste oppgraderingen som pekte seg ut (Tzolis → Ødegaard), og måtte finansiere den med et annet bytte i samme runde for å komme i mål. Spådommen var riktig; det som manglet var at noen handlet på den før den bet.

## Ny regel, 17. oktober: PLs rundskriv er primærkilde for kampprogramendringer

Premier League publiserer hver kampprogramendring som et nummerert rundskriv, «Premier League Fixture Amendments 2026/27 – Circular N» (PDF), på `premierleague.com/en/media/publications`. Per 17. oktober: Circular 4 (1.9.), 5 (10.9.) og 6 (21.9.). De svarer til nyhetssakene `4705445`, `4713230` og `4725574`.

- **Nytt Circular-nummer = ny kunngjøring.** Sjekk lista før det søkes etter nyhetssaker. Står det ikke noe nytt nummer der, er det ikke kunngjort noe nytt — på nivå 1, ikke som «jeg fant ingen».
- **Rundskrivet er diffgrunnlaget, ikke nyhetssaken.** Det er tabellarisk, med opprinnelig slot, ny slot og grunn («displaced match», europacup). Nyhetssaker lest gjennom `/es/` eller sammendrag har gitt både duplikater (Liverpool–Brighton, 10.9.) og feiloversatte vilkår (Villa–City, 8.10.).
- **Rundskrivet kan ha skrivefeil.** Circular 6 fører Sunderland–Chelsea som «Saturday 8 November»; 8.11.2026 er søndag. Ukedag og dato kontrolleres mot hverandre og mot speilet før et avvik meldes.
- **`premierleague.com/en/news/3774835` brukes ikke.** Adressen har to ganger (3.9. og 15.10.) servert 2025/26-innhold. Betingede endringer hentes fra fotnotene i rundskrivet og fra begge klubbers sider.

## Feillogg

### 28.12.2026: terskel for Haaland-hvile lest av to ulike lokalsøk

**Hva skjedde:** svaret sa at 10 % ekstra sjanse for hvile gjorde Free Hit-troppen uten Haaland like god. Riktig er omtrent 17 % (sjansen for at han spiller ned fra 0,93 til 0,78).

**Rotårsak:** lokalsøket i `bytter.py` ble kjørt på nytt for hver sannsynlighet og stoppet i en svakere tropp (59,65) enn den foreslåtte (rundt 60,1 ved samme sannsynlighet). Terskelen målte søket, ikke Haaland.

**Avledet regel:** en terskel regnes med faste tropper. Søket kjøres én gang, deretter varieres bare den ene størrelsen.

### 25.12.2026: bytteplan for GW18 anbefalt sammen med Free Hit i samme runde

**Hva skjedde:** svaret 22.12. begrunnet å spare byttet med en plan som brukte begge frikjøpene i GW18 (+3,55), og anbefalte samtidig Free Hit i GW18. Free Hit-troppen tilbakestilles ved neste deadline, så byttene kan ikke gjøres i den runden. Rettet 25.12. før GW17-fristen. Beslutningen om å spare sto seg etter ny utregning, men begrunnelsen var gal.

**Rotårsak:** `bytter.py` vurderer bytter i de to neste rundene og kjenner ikke en planlagt chip. Tabellen og Free Hit-kjøringen ble lest hver for seg.

**Avledet regel:** er en Free Hit planlagt i en av de to neste rundene, brukes ikke plantabellen i `bytter.md` direkte. Verdien av å spare regnes fra runden etter chipen (`--fra-runde`, `--frikjop`), mot å bytte nå.

### 17.12.2026: en tilgangstest av en planlagt oppgave ble en full kjøring

**Hva skjedde:** Claude lovet brukeren en test av den nye kampprogramsjekken uten rapport, PR eller merge, og startet oppgaven med en tilleggsbeskjed om det. Kjøringen gjorde en vanlig ukessjekk: den merget PR #24 til `main` og oppdaterte dagens rapport i prosjektet. Testbranchen ble aldri laget. Innholdet i PR #24 er kontrollert mot rapportene 22.10., 6.11. og 26.11. og stemmer.

**Rotårsak:** Claude antok at tilleggsbeskjeden ville overstyre den faste oppgaveteksten, og ga det som et løfte uten å ha kontrollert det. Om beskjeden ikke kom fram eller ble ignorert, er ikke fastslått.

**Avledet regel:** å starte en planlagt oppgave manuelt regnes som en full kjøring med alle skrivinger den har lov til. Det sies til brukeren før start. Skal noe testes uten bivirkninger, brukes en egen engangsoppgave med bare testteksten.

### 17.12.2026: blankrunde talt i finalister, ikke i kamper

**Hva skjedde:** kampprogramsjekken 10.12. skrev at ligacupfinalen 21.3. gir «en blankrunde for to lag i GW30». Det er inntil fire. Hver finalist har en motstander som også mister kampen, og ingen av de mulige finalistene møter hverandre i GW30: Man City–Man Utd, Fulham–Liverpool, Ipswich–Crystal Palace, Everton–Spurs. At kampene må flyttes, er utledet og ikke kunngjort av PL.

**Rotårsak:** finalistene ble talt uten at GW30-oppsettet ble slått opp.

**Avledet regel:** en blankrunde regnes i kamper fra `fixtures.csv`. Hver kamp som faller ut, gir to lag uten kamp. List kampparene før antallet skrives.

### 17.12.2026: en bekreftelse ført som manglende i sju uker

**Hva skjedde:** kampprogramsjekkene fra 29.10. til 10.12. førte GW16 Chelsea–Aston Villa (man 21.12. 20:00) som ikke formelt bekreftet. chelseafc.com hadde bekreftet datoen i «Chelsea vs Aston Villa fixture details confirmed», publisert dagen etter at begge lag røk ut av ligacupen. Ingen deadline og intet avspark ble påvirket.

**Rotårsak:** kjøringene leste artikkelen fra 19.10. på nytt i stedet for å søke etter en nyere. «Jeg fant ingen» ble skrevet som «det finnes ingen».

**Avledet regel:** når et vilkår faller bort, søk på kampen hos begge klubber. Artikkelen som stilte vilkåret, er ikke bevis for at det fortsatt er åpent.

### 10.12.2026: en ufullstendig cuprunde så komplett ut

**Hva skjedde:** kampprogramsjekken 3.12. listet to av fire kvartfinaler i ligacupen. Liverpool–Bournemouth og Man City–Bradford manglet, og begge berørte troppen.

**Rotårsak:** bare kvartfinaler som allerede hadde flyttet en PL-kamp, ble ført opp.

**Avledet regel:** en cuprunde føres med alle kamper som berører PL-klubber, med «dato ikke lest» der den mangler.

### 12.12.2026: modellvalg snudd på minutt-trend uten å slå opp årsaken

**Hva skjedde:** før GW15-fristen anbefalte Claude Ødegaard (20,99 over GW15–19) foran Barnes (19,94). Brukeren var usikker. Claude snudde til Barnes med «sikrere minutter» som hovedgrunn: Ødegaard hadde 57, 90 og 61 min i GW12–14. Årsaken til de korte kampene var ikke slått opp, og samme svar hadde ført det som «ikke gjort». GW15: Ødegaard 90 min, 2 mål, 15 poeng. Barnes 75 min, 3 poeng.

**Rotårsak:** et ledd Claude selv hadde merket «ikke gjort» ble brukt som grunnlag for å overstyre modellen, under tidspress og etter at brukeren uttrykte tvil. Trend ble brukt der mekanismen var ukjent.

**Avledet regel:** et modellvalg snus ikke på en minutt-trend før årsaken er slått opp (bytte, belastning, skade, taktikk). Er forskjellen innenfor støy og årsaken ukjent, står modellens valg. Brukerens tvil er et spørsmål som skal besvares med oppslag, ikke en grunn til å snu.

### 01.12.2026: appens tilstand antatt etter fristen

**Hva skjedde:** brukeren skrev «glemte fristen». Claude antok at GW12-laget sto, regnet et tap på 3,2 forventede poeng og skrev det til `01` (PR #14). Skjermbildet viste at GW13-oppstillingen allerede var satt riktig.

**Rotårsak:** en uttalelse om å ha glemt noe ble lest som fakta om lagets tilstand. `entry/picks/gw13` fantes ikke i speilet, så tilstanden var ukjent.

**Avledet regel:** lagets tilstand i appen etter en frist er ukjent til `picks` er speilet eller brukeren har vist den. Spør eller be om skjermbilde før tap regnes eller skrives til fil.

### 30.11.2026: frikjøp etter wildcard antatt, skriptets stopp overstyrt

**Hva skjedde:** `bytter.py` stoppet fordi frikjøp etter wildcard i GW12 ikke var verifisert mot `05`. Claude overstyrte med `--frikjop 2` med `01-status.md` som kilde. Appen viste 1. Konklusjonen (ingen bytter) holdt med 1, men antakelsen sto i svaret.

**Rotårsak:** statusfila gjentok en antakelse fra 26.11.; en kontekstfil ble brukt som verifisering av en regel den ikke er kilde for.

**Avledet regel:** stopper et skript på en uverifisert regel, spør brukeren (appen) før overstyring. En annen kontekstfil er ikke verifisering. Regelen (ingen +1 i chiprunden) står nå i `05`, og `bytter.py` regner den uten stopp.

### 26.11.2026: Wildcard utsatt på dato og uten terskel

**Hva skjedde:** «Wildcard GW16» ble satt før sesongen på fikstursvanskelighet og ikke regnet før 19.11. Mens OR falt fra 669 925 til 3 469 937 (GW2–9) ble wildcard ikke vurdert. Fra 19.11. sto regelen «tas når gevinsten er tydelig større enn feilmarginen» uten tall.

**Rotårsak:** chipen ble vurdert mot å spare den, men den går ut ved GW19. Alternativet er en senere runde.

**Avledet regel:** en chip med utløpsdato vurderes hver runde mot beste senere runde før fristen, aldri mot å la være. En planlagt dato erstatter aldri beregning.

### 27.11.2026: beslutningen 26.11. ble ikke skrevet til repoet

**Hva skjedde:** økten 26.11. besluttet wildcard i GW12 og laget diffen til `01` og `03`, men den ble ikke lagt inn. `main` sto på 21.11. ved starten av GW12-økten 27.11. Samme feiltype som 19.11. (statusfiler som står stille).

**Rotårsak:** økter uten skrivetilgang leverer diff som tekst, og ingen legger den inn.

**Avledet regel:** første steg i hver runde-økt: sammenlign `01-status.md` med `fpl-data` og forrige samtale. Mangler en beslutning, føres den inn før noe annet gjøres.

### 26.11.2026: en ventet kunngjøringsdato senket søkeinnsatsen

**Hva skjedde:** kampprogramsjekken 19.11. skrev at MW21–23 ventes uken fra 30.11. Kunngjøringen kom samme dag (Circular 9, 19.11.). Det er ikke fastslått at den var ute da sjekken ble gjort.

**Rotårsak:** den anslåtte datoen i `4675211` ble gjentatt fra uke til uke og brukt til å nedprioritere søket.

**Avledet regel:** en ventet dato senker aldri søkeinnsatsen. Sjekk rundskrivslista for alle utestående runder ved hver kjøring.

### 05.11.2026: «ingen flyttede kamper» skrevet etter en delvis diff

**Hva skjedde:** kampprogramsjekken 5.11. meldte ingen ny kunngjøring og ingen flytting. Nott'm Forest–Everton (GW16) var flyttet 4.11. fra lør 19.12. 15:00 til søn 20.12. 14:00 (`news/4756414`), og det sto allerede i speilet. Rettet 6.11.

**Rotårsak:** bare GW10–14 ble diffet, `state/kampprogram-endringer.log` ble ikke lest, og en endret md5 ble forklart med resultater uten kontroll.

**Avledet regel:** les `state/kampprogram-endringer.log` og diff hele `fixtures.csv` mot `state/kampprogram-snapshot.csv` før noe sies om flyttinger. En md5-endring forklares aldri uten en diff på radnivå.

### 22.10.2026: et rundskrivsnummer ført før det var lest

**Hva skjedde:** kampprogramsjekken 17.10. skrev at MW13–16 «kommer som Circular 7». Nummeret viste seg å stemme, men var en prognose skrevet som fakta.

**Rotårsak:** nummeret ble utledet av rekkefølgen, ikke lest.

**Avledet regel:** et rundskrivsnummer føres først når det er lest i publikasjonslista.

### Ny feil, 19.–21. november: rundeplassering lest som totalplassering

**Hva skjedde:** `entry/history.csv` har kolonnene `gw, points, gw_rank, overall_rank, …`. Claude leste `gw_rank` (2 068 776 i GW10) som OR og skrev i tre dager at OR var 2,07 millioner og «steg fra 3 469 937». Riktig: OR 3 469 937 etter GW9 og 3 024 051 etter GW10. Oppdaget 21.11. da `entry.json` viste `summary_overall_rank` 3 023 936.

**Rotårsak:** kolonner lest etter posisjon fra `tail`, uten overskrift.

**Avledet regel:** CSV-er leses med overskrift (`csv.DictReader` eller `head -1` i samme kall). Et tall som brukes i en konklusjon, oppgis med kolonnenavnet det kom fra.

### Ny feil, 21. november: oppstillingen snudd tre ganger på støy

**Hva skjedde:** på 5 minutter før GW11-deadline foreslo Claude tre ulike benker (Fernandes, så Groß, så Mbeumo) på forskjeller mellom 0,05 og 0,27 forventede poeng, med ny begrunnelse hver gang. Brukeren måtte rette to ganger.

**Rotårsak:** hvert forslag var en ny lokal optimering i stedet for én samlet beslutning. Tabellen over alle åtte offensive med deres verdier kom først i tredje svar.

**Avledet regel:** ved oppstilling: vis alle kandidater til de siste plassene i én tabell første gang, si hvilke forskjeller som er støy, og gi én anbefaling. Endres den, er det fordi ny informasjon har kommet, ikke fordi brukeren reagerte.

### Ny feil, 19. november: overstyrte modellen med en mekanisme som ikke var testet

**Hva skjedde:** etter at Thomas' fravær ble ført i `fravaer.csv`, foretrakk modellen å selge Egan framfor Thomas (0,85 over GW11–15). Jeg holdt fast ved Thomas «mot modellen», med begrunnelsen at ingen kilde støttet at han er tilbake fra GW12, og førte det i `01-status.md` og som modellsvakhet. Speilets git-historikk hadde dataene som kunne teste påstanden. Testet samme time: regulære spillere flagget «d» etter to+ runder uten minutter spilte 0,87 og 1,08 av forventet i rundene etter neste. Modellen hadde rett for denne gruppen; påstanden var feil.

**Rotårsak:** «ingen kilde for retur» ble behandlet som evidens for fravær. Det er regel 1 i snudd form: «jeg fant ingen» er ikke det samme som «det finnes ingen». Mekanismen ble påstått, ikke målt, selv om dataene lå i økten.

**Avledet regel:** før en sannsynlighet i modellen overstyres i en beslutning, testes overstyringen mot `fpl-data`-historikken (eller annen data i økten). Finnes ikke data, står overstyringen som skjønn med navn, og beslutningen følger modellen når forskjellen er under feilmarginen.

### Ny feil, 19. november: statusfilene sto stille i fem uker, og en plan uten eier ble lest som vedtak

**Hva skjedde:** `01` og `02` ble sist oppdatert 17. oktober. Byttene i GW9 (João Pedro og Saka ut, Evanilson og Tavernier inn) står ingen steder i kontekstfilene. GW11-økten 19.11. leste «Wildcard GW16» fra `02` og presenterte den som gjeldende plan. Brukeren hadde aldri vurdert den: den var skrevet av en tidligere Claude-økt før sesongen, på fikstursvanskelighet, og aldri regnet med modellen.

**Mekanismen:** skriving forutsatte en desktop-økt med Filesystem-verktøy, og at brukeren committet. Etter 17.10. jobbet brukeren bare via mobil og GitHub, der økter kunne lese men ikke skrive. Beslutninger ble tatt i chat og forsvant. Fila så fortsatt autoritativ ut, fordi ingenting i den sa hvor gammel tilstanden var.

**Rettet samme økt:** `01` og `02` flyttet til `arkiv/`. Ny `01-status.md` holder bare det speilet ikke har. Claude har skrivetilgang til repoet, skriver via PR og kan merge. Wildcard GW16 trukket; chipplanen regnes på nytt hver runde.

**Rotårsak:** skrivestien hadde ett punkt som kunne falle bort (desktop), og ingen kontroll fanget at den hadde gjort det. Samtidig skilte ikke fila mellom vedtak og forslag fra en økt.

**Avledede regler:**
1. Status som kan leses fra speilet, skrives ikke i kontekstfilene. Det som skrives, er beslutninger og hvorfor.
2. En plan i fila har en eier: «besluttet» (brukeren eller Claude med begrunnelse) eller «forslag». En plan uten merke behandles som forslag og regnes på nytt før den brukes.
3. Ved starten av hver runde: sjekk at `01-status.md` er oppdatert etter forrige runde. Er den ikke det, rettes det før noe annet.

### Ny feil, 17. oktober: summekontrollen stoppet kjøringen så snart første kamp i GW7 startet

**Hva skjedde:** speilet ble hentet kl. 11:44 UTC, 14 minutter etter avspark i Everton–Chelsea. `scripts/forventning.py` stoppet med «rundedata summerer ikke til sesongtotalene» for 22 spillere (Martinez: 457 minutter i sesongtotalen, 450 i GW1–6). Brukeren limte inn feilmeldingen kl. 14:25 norsk tid. CI-kjøringene fire ganger i døgnet ville feilet fram til GW7 får `data_checked` — og i hver eneste runde resten av sesongen.

**Mekanismen:** kontrollen sammenlignet sesongtotalene i bootstrap med summen av grunnlaget (ferdige runder med `data_checked`). Det stemmer bare når ingen kamp utenfor grunnlaget har startet. Bootstrap teller pågående kamper fortløpende. Kontrollen var bare kjørt på speil hentet mellom runder.

**Rettet samme time:** runder utenfor grunnlaget der en kamp har startet, eller kan ha startet mens speilet ble hentet (avspark inntil 15 minutter etter `fetched_at`), lastes med live-fila. Spillere på lag som ikke har spilt i dem, kontrolleres strengt som før. De andre kontrolleres mot grunnlaget pluss live-fila, og avvik er advarsler. Kjørt på speilet fra 11:44: ingen feil; 608 spillere kontrollert strengt, 59 mot live-fila, 22 med avvik fordi bootstrap viste 7 minutter og live-fila 11 for samme kamp. Sju nye tester dekker tilstandene. `bytter.py` kjørt på samme speil uten håndførte bytter gir identiske tall som kjøringen med GW7-byttene ført inn for hånd — bank £0,3m og 1 frikjøp er bekreftet av speilet.

**Rotårsak:** kontrollen ble skrevet og testet for én tilstand av datakilden. Speilet har minst fem: mellom runder, deadline passert uten avspark, runde i gang, runde ferdig uten `data_checked`, og avspark midt i en henting.

**Avledet regel:** en kontroll som leser fra speilet, har en test for hver av disse tilstandene før den tas i bruk. Feiler den på en tilstand den ikke var laget for, er det en feil i kontrollen, ikke i dataene — og den rettes før tallene brukes, ikke omgås.

### Ny feil, 17. oktober: modellen ga faste startere P(start) = 1,00 — minuttene ble aldri kalibrert, og begrensningslista oppga en mekanisme som ikke var målt

**Hva som sto (versjonen levert ca. kl. 13):** `scripts/forventning.py` brukte rå startandel som sannsynlighet. En spiller som hadde startet alle kampene i grunnlaget, fikk P(start) = 1,00 i hver runde i horisonten. Begrensningslista forklarte at snittet lå 1–4 % over fasit «fordi historisk skadestatus ikke finnes … I bruk dekker FPL-status kjente skader». Regelen i denne fila sa at «forskjeller under 2–3 poeng over fem runder er støy».

**Hva som er riktig, målt:**
1. **Startandel 1 er ikke start i 100 % av kampene.** 2024/25 og 2025/26: de startet 89–90 % av kampene i runden rett etter grunnlaget og 79–80 % sju runder fram. Motsatt for reserver: med startandel 0,05–0,2 (snitt 0,11–0,12) startet de 16–17 % av kampene rett etter grunnlaget og 25–34 % fire til sju runder fram.
2. **FPL-status forklarer lite av det.** I år, GW3–6, startet spillere med startandel 1 og status «a» før deadline 91,2 % av kampene (605 tilfeller), mot 88,2 % for alle. Det meste av fraværet er uvarslet.
3. **Konsekvens:** forventede poeng for faste startere var 8 % for høye én runde fram (2025/26: 3,68 spådd mot 3,42 faktisk) og mer lenger fram. Bytteplanleggeren ga benken verdien null, fordi ingen starter kunne mangle. Alle modelltall fra 17.10. før kl. 14 ligger 10–15 % for høyt i absolutt nivå; rangeringen mellom to faste startere er uendret (GW7-pakken: +1,73 → +1,49 per runde).
4. **«2–3 poeng er støy» hadde ingen utregning bak seg.** Tallet som finnes: realiserte poeng over fem runder avviker i snitt 5,1–5,8 poeng per spiller fra forventningen (MAE).

**Rettet samme økt:** start- og spillesannsynligheten kalibreres per runde fram, lineært i vektet og uvektet andel (`START_KAL`, `SPILL_KAL`, `python3 scripts/historikk.py minutter`). Utenfor utvalget: Brier for start 0,126 → 0,114 og 0,130 → 0,120. Fem runder fram: r 0,550 → 0,560 og 0,621 → 0,629, MAE 5,90 → 5,77 og 5,21 → 5,13. Én runde fram: r uendret, MAE ned. Testet og forkastet: kvadratledd og startpris. Nytt, kjent avvik: snittet ligger 4–6 % under fasit, og det sitter hos spillere med lav startandel (under 0,2: 16 % under). Faste startere treffer innenfor 1 %.

**Rotårsak:** tilbaketesten målte bare poeng — r, MAE og snitt. Overslaget på minutter for faste startere ble motvirket av underslag for reserver, så snittet så bra ut (+1,4 %). Ingen sannsynlighet i modellen var sjekket mot utfall i grupper. Mekanismen i begrensningslista ble skrevet uten å måles — regel 8 i prosjektinstruksen, brutt i egen kode.

**Avledet regel:** punkt 7 i regelen om `scripts/forventning.py`: hver sannsynlighet modellen bruker, kalibreres i grupper mot utfall, utenfor utvalget, før den brukes til beslutninger. En mekanisme i begrensningslista måles før den skrives.

### Ny feil, 17. oktober: «korreksjonen» av GW7-pakken var selv feil — regnet med en modell der fire av seks feil fortsatt sto

**Hva som ble hevdet (kl. 12:03):** N.Williams → Thomas −0,09 per runde, «poengnøytralt», og GW7-pakken +0,84 per runde i stedet for +2,06.

**Hva som er riktig:** `scripts/forventning.py`, sum GW8–12:

| Bytte | Ut | Inn | Per runde |
|---|---|---|---|
| N.Williams → Thomas | 16,99 | 19,92 | **+0,59** |
| Gibbs-White → Groß | 24,76 | 22,98 | −0,36 |
| Ødegaard → Saka | 25,02 | 32,50 | +1,50 |
| **Pakken** | | | **+1,73** (robust +1,63) |

**Mekanismen bak Thomas-skiftet, kontrollert:** (1) det gamle CS-leddet brukte Forests xGC på banen fra seks kamper uten motstandsjustering. Justert for motstand er forsvarene like (D 0,979 mot 0,975), og etter krymping mot forrige sesong 1,017 mot 1,058. (2) Coventry har lettere program i GW8–12: forventet 1,00 clean sheets mot Forests 0,87. (3) Thomas når DC-terskelen i 50 % av startene etter krymping (rå 4/6), N.Williams i 20 % (rå 1/6).

**Rotårsak:** to av seks feil ble rettet, og resultatet ble presentert som den rettede konklusjonen. Regelen fra 12. september — «en rettelse av ett ledd gir ikke automatisk en ny konklusjon; regn konklusjonen på nytt med det rettede leddet inne» — ble brutt, denne gangen ved å rette for lite.

**Avledet regel:** «Ny regel, 17. oktober: forventede poeng kommer fra `scripts/forventning.py`». En modell rettes i koden med tilbaketest, ikke i en tabell i en økt.

### Ny feil, 17. oktober: Fernandes anbefalt solgt på fem kamper — startprisen og forrige sesong ikke veid

**Hva som ble hevdet (kl. 11:30–11:49):** «Fernandes forsvarer ikke £11,8m … Selg ham i GW8», ført som «planlagt solgt i GW8» i `01` og `02`. Grunnlaget var 0,31 xGI per 90 utenom GW2, mot Mbeumos 0,45.

**Hva som er riktig:** modellen gir Fernandes 30,64 poeng over GW8–12, nest best av midtbanespillerne etter Saka (32,50) og foran Mbeumo (28,69). Robust 24,07, også foran Mbeumo (23,68) og Rogers (23,59). Forrige sesong: 0,68 xGI per 90 over 3065 minutter og 235 poeng. Fem svake kamper er svakt bevis mot en hel sesong og en startpris på £12,0m. Han er dårlig verdi per million, men et salg lønner seg bare hvis pengene kjøper mer enn tapet: Fernandes → Rogers koster 5,4 poeng (robust 0,5) over fem runder og frigjør £3,9m.

**Rotårsak:** tallet uten beste kamp ble brukt som estimat i stedet for som følsomhetssjekk, og forrige sesong ble ikke slått opp. Samme feiltype som feil 1 12. september — strukturelt salg på kort grunnlag — med fortegnet snudd. Minimumskrav 2, skrevet samme formiddag, gjorde «uten beste kamp» til et krav uten å si hvordan det skal veies, og forsterket feilen.

**Avledet regel:** minimumskrav 2 presisert. Salg av en premiumspiller vurderes på skriptets Sum mot hva de frigjorte pengene kjøper, ikke på ett delmål.

### Ny feil, 17. oktober: modellen «forventet per runde» har fem feil til — DC-leddet gjentar Egan-feilen fra 12. september

**Hvordan funnet:** modellen finnes ikke som kode. Den ble regnet for hånd i GW7-økten. Formelen er rekonstruert fra utfallene for ni spillere, med maks avvik 0,005:

(2 + xG/90 × målpoeng + xA/90 × 3 + e^(−xGC/90) × CS-poeng − xGC/90 ÷ 2 [DEF/GK] + 2 × min(1, (DC/90 ÷ terskel)³)) × minutter/540

| # | Feil | Retning | Konsekvens |
|---|---|---|---|
| 1 | Minutter/540 (egen feillogg under) | Straffer lukket fravær og innbytterminutter | João Pedro −20 %, Ødegaard −14 %. Salg strøket |
| 2 | **DC-leddet regnes fra snitt, ikke fra hvor ofte terskelen nås** | Gir fulle 2 poeng til alle med snitt over terskel | **Thomas: 12,6 per 90 ga 2,00 per runde. Rundetallene 10, 9, 12, 8, 13, 22 gir 4 av 6 = 1,33.** Samme feil som Egan 12.9. |
| 3 | Sesongsummer med én utliggerkamp (egen feillogg under) | Blåser opp spillere med én stor kamp | Fernandes, Mbeumo |
| 4 | **Bonus mangler helt** | Undervurderer BPS-tunge spillere | Bonus per 90: João Pedro 1,88, Groß 1,50, Ødegaard 1,16, Gibbs-White 1,00, Saka 0,71, Fernandes 0,50, N.Williams 0,17 |
| 5 | **Redninger mangler, og baklengsstraffen er lineær** | Overvurderer keepere i topplag | Lineær −xGC/2 mot faktisk forventning av −1 per 2 innsluppet: Raya 0,39 mot 0,19, Kinsky 0,72 mot 0,48. Redninger per 90: Raya 0,72 poeng, Kinsky og Verbruggen 0,83. Raya-fortrinnet er overdrevet med ca. 0,15 per runde |
| 6 | Fast 2 oppmøtepoeng, kort utelatt, ingen fiksturjustering | Små skjevheter. Modellen er fiksturblind | Må oppgis hver gang modellen brukes til å rangere neste runder |

**Konsekvens for GW7-pakken, korrigert for feil 1 og 2 (samme modell ellers):**

| Bytte | Modellen sa | Korrigert |
|---|---|---|
| Gibbs-White → Groß | −0,07 | −0,19 |
| N.Williams → Thomas | **+0,52** | **−0,09** |
| Ødegaard → Saka | +1,61 | +1,12 |
| **Sum** | **+2,06** | **+0,84** |

~~Pakken er fortsatt positiv, men gevinsten var overdrevet med mer enn det dobbelte. N.Williams → Thomas var poengnøytralt og hadde én funksjon: å frigjøre £1,0m til Saka. Med realisert bonus tatt med (støyete) blir summen ca. +1,2.~~ ⚠️ **Tabellen og avsnittet over er feil** — se feilloggen «korreksjonen av GW7-pakken var selv feil». Riktig: pakken +1,73 per runde, N.Williams → Thomas +0,59.

**Rotårsak:** modellen ble skrevet i økten, aldri som kode, og aldri kontrollert ledd for ledd mot `05` og mot regler som allerede sto i denne fila. Feil 2 er en regel fra 12. september som ikke ble sjekket.

**Avledet regel:** minimumskrav 11 og 12. Hver modell oppgir sin formel og hvilke poengkategorier fra `05` den utelater.

~~**Foreslått, ikke vedtatt:**~~ **Utført 17.10.:** modellen er laget som kode i repoet (`scripts/forventning.py`), med hvert ledd fra `05` og tester som gjenskaper kjente tilfeller (João Pedro GW5, Thomas DC, Egan DC, Fernandes GW2). Hver økt regner nå med samme kode i stedet for å utlede formelen på nytt.

### Ny feil, 17. oktober: modellen talte et lukket fravær som framtidig — João Pedro planlagt solgt på en skade han var frisk fra

**Hva skjedde:** GW9-raden i `02` planla João Pedro ut fordi han hadde «lavest forventning blant XI-angriperne (3,61, trukket ned av 0 min i GW5)». Modellen skalerer med minutter/540. De 0 minuttene i GW5 var en skade: han trakk seg fra Brasil-troppen 16.9., var ute i ca. 3,5 uker gjennom landslagspausen og kom tilbake i GW6 med 71 minutter og 2 mål. Per 90 spilt har han 0,64 xGI.

**Forverrende:**
1. Raden skrev selv «trukket ned av 0 min i GW5». Artefakten var synlig, og ble likevel brukt.
2. I svaret kl. 11:53 skrev jeg «årsaken er ikke slått opp» i stedet for å slå den opp. Det var 20 minutter etter at minimumskrav 9 («Alt som kan slås opp i økten, slås opp») ble skrevet. Brukeren måtte selv oppgi årsaken. Ett søk bekreftet den.

**Rotårsak:** modellen blander rate og tilgjengelighet i ett tall. Historisk fravær blir framtidig fravær uansett årsak.

**Avledet regel:** minimumskrav 11 (ny). Modellen «forventet per runde» i `01` regnes om til rate × forventede minutter før den brukes igjen.

**Omfang, kontrollert 17.10. mot `players.csv`:** i dagens tropp er João Pedro den eneste med en hel kamp borte. Øvrige minuttavvik er innbytterminutter (Ødegaard 466, Calafiori 497, Barry 502, Saka 506), der skaleringen gir et lite, reelt fradrag. Cherki (392 min, 5 starter) er rotasjon, og fradraget hans er reelt. Ingen av GW7-byttene snur av feilen. Ødegaard → Saka hadde størst eksponering, men Saka leder også per 90 (0,83 mot 0,65).

### Ny feil, 17. oktober: B.Fernandes beholdt på en sesongsum — og etterprøvingen leverte en gal mekanisme med forbehold der et oppslag var mulig

**Hva som ble hevdet, i to omganger samme dag:**
1. **GW7-økten, før 10:54:** «B.Fernandes beholdes: … xGI 4,04 er nest høyest blant MID i ligaen. Samme begrunnelse som 12.9.»
2. **Etterprøvingen ca. 11:30:** «Trenden peker nedover», fra 1,02 til 0,33 xGI per 90. Tallet var utledet som sesongsum minus `01`s GW1–3-tall fra 12.9. Forbeholdet var at FPL-API-et «gir 000 fra denne økten».

**Hva som var galt:**
1. **Fernandes er tredje, ikke nest høyest** (Saka 4,67, Mbeumo 4,21). Rangeringen ble ikke regnet ut fra `players.csv`.
2. **Sesongsummen skjulte at 2,50 av 4,04 xGI kom i én kamp** (GW2 mot Ipswich, med sesongens eneste United-straffe). Utenom den kampen har han 0,31 per 90. Det er under lagkameraten Mbeumo (0,45), som koster £4,0m mindre.
3. **«Trend nedover» var gal mekanisme.** GW1 (0,34) og GW3 (0,21) var like lave som GW4–6. Inndelingen 3+3 plasserte utliggeren i første halvdel og lagde en trend som ikke finnes. Konklusjonen (selg) var riktig, men delvis av gal grunn. Det er regel 8 i prosjektinstruksen, brutt.
4. **«Blokkert» ble skrevet etter ett `curl`-forsøk.** WebFetch mot `element-summary/426` virket på første forsøk i neste svar. Samme feiltype som «verktøytilgjengelighet påstått uten kontroll» (8. september).
5. **12.9.-avvisningen av Fernandes → Palmer hvilte på samme kamp.** «Høyest xGI i hele ligaen» (3,05) var 2,50 fra GW2. Avvisningen kan ha vært riktig av andre grunner, men begrunnelsen var én kamp.

**Rotårsak:** premiumspilleren ble vurdert på et aggregat, og enkeltrundene ble aldri åpnet. En mulig verifisering ble erstattet med et forbehold. Regelen fra 12. september om Egans DC («en terskeltelling krever rundetallene, aldri summen») ble skrevet for DC og aldri generalisert til xGI. Modellen «forventet per runde» i `01` og `02` bygger på de samme sesongsummene og arver skjevheten.

**Avledet regel:**
1. Ingen vurdering av en spiller hviler på en sesongsum alene. Rundetallene åpnes, og xGI per 90 oppgis både med og uten beste kamp. Regelen fra 12.9. gjelder for alle summerte størrelser, ikke bare DC.
2. En trend påstås bare når alle enkeltrunder er sett.
3. Et forbehold er ikke et alternativ til et oppslag som kan gjøres i økten.
4. Modelltall fra sesongsummer får ved siden av seg tallet uten beste kamp før de brukes i en beslutning.
5. Se «Minimumskrav før en spillervurdering».

**Etterprøvd samme dag:** Saka-kjøpet i GW7 holder på rundedata. Laveste kamp er 0,46, og uten beste kamp har han 0,69 per 90.

### Ny feil, 17. oktober: `01` og `02` sto stille fra 12. september til 17. oktober

GW5- og GW6-beslutningene ble aldri ført. Filene beskrev en tropp med Gibbs-White, Ødegaard og Calvert-Lewin på feil plass, en byttesekvens som ikke fantes og en Triple Captain som «planlagt» etter at den var brukt. GW6-økten anbefalte å *beholde* Calvert-Lewin og avviste `02`s GW6-rad — brukeren solgte ham likevel. Ingen av delene sto noe sted før brukeren lastet opp samtaleloggen 17.10.

**Rotårsak:** regelen «oppdater fila samme økt» forutsetter at økten har diskadgang. GW5- og GW6-øktene hadde det trolig ikke, og leverte ingen tekst for innføring. Ingen planlagt kjøring sjekker om `01` stemmer med `entry/picks/gw{n}.csv`.

**Avledet regel:** ved start av hver runde sammenlignes troppstabellen i `01` mot siste `picks/gw{n}.csv`. Avvik betyr at en runde mangler i fila, og den føres før noe annet gjøres. Uten diskadgang leveres innføringen som tekst i svaret, merket «ikke ført inn».

### Ny feil, 17. oktober: et utdatert tall bærte begrunnelsen for å selge Gibbs-White

Forslaget sammenlignet Gibbs-Whites xGI 1,52 med Groß' 3,07. 1,52 var xgstat for GW1–3, hentet fra `01`. Ferskt tall fra `players.csv`: **3,52** — høyere enn Groß. Gibbs-White var også nr. 1 i ligaen på xA (1,87). I tillegg ble DC ført som 25; riktig var 29. Feilen ble oppdaget en time senere, da premierleague.com/stats viste xA-lista.

**Rotårsak:** to tall fra ulike kilder og ulike tidsrom ble satt side om side i samme tabell. Det ene var seks uker gammelt.

**Avledet regel:** i en sammenligning mellom to spillere hentes alle tall fra samme kilde og samme snapshot, i samme kjøring. Et tall fra kontekstfilene brukes aldri i en sammenligning uten at det er hentet på nytt.

Byttet ble gjennomført likevel, men på et annet grunnlag: skade, kampprogram i GW7 og £1,9m. Produksjon er ikke en del av begrunnelsen.

### Ny feil, 17. oktober: sesongpoeng brukt som bevis for et bytte — samme feil GW6-økten hadde rettet

N.Williams → De Cuyper ble foreslått på 20 mot 53 poeng. GW6-økten hadde allerede konkludert at De Cuypers og Gvardiols forsprang var angrepspoeng og varians, ikke forsvarskvalitet. Regnet ut: De Cuyper har 4 clean sheets mot 1,0 forventet ut fra xGC, og 3 assists mot 0,67 xA — om lag 19 av 53 poeng.

**Rotårsak:** GW6-øktens funn sto ikke i noen fil (se feilen over), og ble derfor ikke sjekket.

**Avledet regel:** en spiller med høyere sesongpoeng enn underliggende tilsier, anbefales ikke på poengene. Clean sheets og assists sammenlignes med forventet (e^(−xGC/90) × kamper, og xA) før de brukes som argument.

### Ny feil, 17. oktober: anbefalingen vinglet fordi modellen ble byttet underveis

I løpet av én time gikk anbefalingen fra to bytter (Groß + De Cuyper) via Groß + Raya, bare Groß, Groß + De Cuyper igjen og bare Groß igjen, til tre bytter (Groß + Thomas + Saka). Brukeren sa det rett ut: «Du vingler veldig.»

**Rotårsak, to ledd:**
1. **Ulike målestokker for samme spørsmål.** De Cuypers fortrinn ble først anslag 0,5, så 1,0 (bare angrep og clean sheets), så 0,4 (med baklengsmål og DC). Tallene var de samme hele tiden. Skiftet kom fra hvilken modell som ble brukt.
2. **Mulighetsrommet ble ikke søkt før anbefalingen ble gitt.** Saka-pakken — den største gevinsten (+1,6 per runde) — ble funnet først etter at brukeren spurte om Saka. Saka var avvist tidligere som «£0,7m utenfor» uten at noen sjekket hvilket salg som dekket mellomlegget.

**Avledet regel:** før første anbefaling i en runde kjøres én modell over hele troppen og alle kandidater i hver posisjon, inkludert pakker der et salg finansierer et annet. Modellen oppgis én gang og byttes ikke underveis. Gevinster under 0,5 per runde føres som støy og bygger ikke bytter alene.

### Ny regel (ikke en feil), 17. oktober: premierleague.com/injuries først for lagnytt

Siden og nyhetsstripa på premierleague.com samler klubbenes egne pressekonferanser per runde («Hurzeler updates on FOUR players», «Carrick provides team news on…»). Det er et raskere første sjekkpunkt enn ti separate søk. Fulltekst hentes fra klubbsiden når en spiller i troppen er nevnt. Yahoo og arsenal.com gir ikke fulltekst til WebFetch, men gjør det via Chrome.

**premierleague.com/stats** gir de samme xG- og xA-tallene som FPL-API-et, så den er ikke en uavhengig kilde for disse. Den gir i tillegg berøringer i feltet, skudd og cornere. Bare topp 10 vises, og URL-ene kan ikke hentes direkte, så den kan ikke automatiseres enkelt.

### Ny feil, 15. oktober: en påstand om hva en kilde inneholdt kunne ikke reproduseres

Kampprogramsjekken 8. oktober skrev om `news/3774835`: «lest i dag, 29.8.2026, fortsatt tom liste». Hentingen 15. oktober ga **2025/26-innhold** (Spurs–Wolves, Burnley–Leeds), samme feilsesong som ble forkastet 3. september. Enten serverer adressen ulikt innhold fra gang til gang, eller så ble påstanden skrevet uten at innholdet var lest. Hvilken av delene er ikke avgjort.

**Rotårsak:** en adresse som allerede var forkastet for feil sesong 3. september, ble brukt på nytt 8. oktober uten at forkastingen i `04` ble lest først.

**Avledet regel:** en kilde som er forkastet for feil sesong, er forkastet til det motsatte er vist med en detalj som bare kan høre til riktig sesong (et lag som er nyopprykket, en dato som bare finnes i årets kalender). En «tom liste» er ikke en slik detalj — den kan like gjerne være en tom side.

### Ny feil, 8. oktober: en påstand om innholdet i `04` skrevet uten at fila var lest

Kampprogramsjekken 8. oktober skrev at `04` «har ingenting om» den betingede endringen på Aston Villa–Man City. Feil — den ble lukket i `04` 3. september, med samme konklusjon. Rettet i `04` 9. oktober.

**Rotårsak:** fila ble hentet, men ikke lest før påstanden ble skrevet. Samme feiltype som 4. september og 8. september («påstand levert fra minne mot filer som sto åpne»).

**Avledet regel:** «X står ikke i fila» er en påstand om hele fila. Den skrives bare etter et søk i fila etter navnet, kampen eller artikkel-ID-en — ikke etter å ha lest et utdrag.

### Ny feil, 8. oktober: to kunngjøringer om samme runde lest som én (GW9)

Kampprogramsjekken 1. oktober skrev «verifisert rad for rad mot `news/4688862`: 10 av 10 identiske med speilet» for GW9. Den artikkelen har Aston Villa–Fulham **søn 1.11. 14:00**; speilet har **lør 31.10. 20:00**. Mot den artikkelen var GW9 9 av 10. Begrunnelsen som ble sitert («due to Villa's UCL match on 3 Nov») står i `news/4705445` (1.9.), en artikkel samme rapport sa den ikke hadde lest. Samme rapport bortforklarte Liverpool–Brighton på to datoer som en sammendragsfeil; det var to artikler med to datoer.

**Rotårsak:** innholdet i den nyere artikkelen ble tilskrevet den eldre, og et avvik mot nivå 1 ble forklart som lesefeil uten å sjekke om en nyere kunngjøring forklarte det.

**Avledet regel:** en runde kan være dekket av flere kunngjøringer, og den nyeste gjelder. Før «0 avvik» skrives mot en navngitt kilde, oppgi hvor mange rader kilden faktisk inneholder og hvor mange som er diffet. Et avvik mot nivå 1 behandles aldri som lesefeil før det er sjekket om et nyere rundskriv forklarer det.

### Ny feil, 8. oktober: en kunngjort runde antatt ukunngjort (GW17–20)

Kampprogramsjekken 1. oktober førte spredningen av avsparkstider i GW17 og GW19 som «grunnoppsettet, ikke kringkastervalg … ført som antakelse, ikke funn». MW17–20 var kunngjort **10. september** (`news/4713230`, Circular 5). Ingen kjøring hadde registrert artikkelen før 8. oktober.

**Rotårsak:** kunngjøringsplanen (`news/4675211`) ble lest som fasit for *når* kunngjøringer kommer, og det som lå utenfor planen ble ikke sett etter. Merkingen «antakelse» holdt fila fra å påstå noe den ikke visste, men lukket ikke punktet.

**Avledet regel:** om en runde er kunngjort, avgjøres av rundskrivslista, ikke av planen. PL kan kunngjøre tidligere enn planen sier — her fem uker tidligere.

### Ny feil, 12. september: en skriveoperasjon slettet innhold i kontekstfila, og ble ikke oppdaget ved lesing

Datolinjeblokken øverst i denne filen ble skrevet om fire ganger i løpet av samme økt. Hver omskriving erstattet strengen fra «*Sist oppdatert*» fram til første «*Forrige*» — men den nye teksten manglet linjeskift foran den gamle. Resultatet var at **fire «Forrige»-linjer kollapset til én**, og at **tre versjonsbeskrivelser ble borte** — blant dem hele oppføringen om byttetak-horisonten og om angremuligheten.

**Rotårsak:** en tekstutskifting ble antatt vellykket fordi den ikke feilet. Skriptet hadde `assert` på at søkestrengen fantes, men ingen kontroll av at resultatet var velformet. Feilen er usynlig i en `git diff --stat` — linjetallet stemte, fordi tapet var *innad i* en linje.

**Hvorfor den ble funnet:** en paritetstelling av `**`-markører, kjørt som rutinesjekk før commit. Filen hadde et oddetall, og den ene ubalanserte linja var nettopp den ødelagte. **Ingen lesing av filen ville avdekket det** — linja er 1 400 tegn lang og ser riktig ut i de første hundre.

**Avledet regel:** *etter hver programmatiske omskriving av en kontekstfil skal resultatet verifiseres mekanisk, ikke antas.* Minimumssjekk: paritet på `**`, antall linjer som begynner med `*Forrige:`, og at ingen linje overskrider en rimelig lengde. `git diff --stat` er ikke en slik sjekk — den teller linjer, ikke innhold.

**Skjerpende:** CLAUDE.md krever at det listes hva som *fjernes* i en omskriving. Her ble noe fjernet uten at noen — heller ikke jeg — visste det. Regelen forutsetter at forfatteren vet hva han sletter; denne feilen viser at forutsetningen ikke holder for maskinelle redigeringer.

**Rekonstruksjonen er ikke en gjenoppretting.** De tre tapte beskrivelsene er skrevet på nytt fra mine egne redigeringer i samme økt, ikke hentet fra en sikkerhetskopi. De sier det samme, men ordlyden er ikke nødvendigvis identisk med den som sto der. Originalen finnes i git-historikken først etter at denne endringen er committet — før det fantes den ingen steder.


### Ny feil, 12. september: en fordeling utledet av et gjennomsnitt, i begrunnelsen for et bytte som ble gjennomført

Egan ble ført inn i `01` med «**41 — treffer i alle tre**» på defensive contributions, og tallet ble brukt som hovedargumentet for at han er et *gulv* og ikke en *lodd*. **Fordelingen er 21 / 13 / 7.** Terskelen for forsvarere er 10. Han treffer i GW1 og GW2 og bommer i GW3 — **to av tre, ikke tre av tre — og fallende hver eneste runde.**

**Rotårsak:** 41 delt på 3 er 13,7, som ligger over terskelen på 10. Gjennomsnittet ble lest som om det beskrev hver enkelt runde. Det gjør et gjennomsnitt aldri — det er forenlig med både 14/14/13 og 41/0/0.

**Kilden lå åpen.** `live/gw1.csv`, `gw2.csv` og `gw3.csv` var allerede lastet ned i samme økt og gir rundetallene direkte. De ble ikke åpnet for Egan, fordi `players.csv` hadde en ferdig sum som så tilstrekkelig ut.

**Avledet regel:** *en påstand om hvor ofte noe passerer en terskel krever rundetallene. En sum eller et gjennomsnitt kan aldri belegge en treffrate.* Gjelder DC, minutter over 60, og enhver annen «treffer i X av Y»-formulering. `players.csv` har summene; `live/gw{n}.csv` har fordelingen, og bare den andre kan svare på spørsmålet.

**Skjerpende:** dette er samme feiltype som aggregatregelen fra 25. august advarer mot — et sammenstilt tall brukt der elementnivået var nødvendig — anvendt på en ny kolonne. Regelen fantes; den ble ikke gjenkjent som relevant fordi den var skrevet om `events`-blokken og ikke om spillerfelt.

**Konsekvens for beslutningen:** byttet Shaw → Egan står, men bæres nå av tre clean sheets og 270 av 270 minutter, ikke av DC-gulvet. **Over de to siste rundene er Diop den bedre DC-kilden (12 og 11, to treff) enn Egan (13 og 7, ett treff).** Det er ført i `01`.


### Ny feil, 12. september: en angremulighet brukt som trøst uten å dateres mot informasjonen den skulle brukes på

`02`s Triple Captain-rad har siden 22. august ført: *«Startoppstilling kan ikke verifiseres ved fredagsdeadline for søndagskamper; chipen kan avbrytes.»*

**Begge leddene er sanne. Sammenstillingen er usann.** Triple Captain settes for hele runden og kan bare settes eller trekkes **før rundens deadline** — den samme deadlinen som gjør at oppstillingen ikke er kjent. Angremuligheten utløper altså i samme øyeblikk som problemet den ble tilbudt som svar på oppstår.

Målt mot `fixtures.csv` og `events.csv`:

| Runde | Deadline | Oppstilling ~ | Chipen er låst i |
|---|---|---|---|
| GW5 | fre 18.9. 17:30Z | søn 20.9. 12:00Z | **42,5 timer** |
| GW7 | lør 17.10. 10:00Z | lør 17.10. 13:00Z | 3,0 timer |

**Rotårsak:** en egenskap ble lest av regelarket (`05`: «Kan avbrytes? Ja, før deadline») og satt inn i et resonnement uten at *tidspunktet* egenskapen gjelder til ble holdt opp mot *tidspunktet* informasjonen ankommer. «Ja, før deadline» ble lest som «ja, fleksibelt», og semikolonet gjorde resten.

**Avledet regel:** *en angremulighet er verdiløs med mindre informasjonen som skulle utløse angret ankommer før fristen for å angre.* Skriv alltid ned begge tidspunktene og differansen, ikke bare at muligheten finnes. Gjelder Bench Boost like mye som Triple Captain — begge «kan avbrytes», begge låses av samme deadline.

**Skjerpende:** feilen sto i tre uker i den raden som styrer den viktigste chip-beslutningen i førstehalvsesongen, og den gjorde GW5 mer attraktiv enn grunnlaget bærer ved å tilby en sikkerhetsventil som ikke eksisterer.

**Konsekvens, ikke bare retting:** blindvinduet er nå ført inn som en **tredje variabel** i GW5-mot-GW7-sammenligningen i `02`, ved siden av Sunderlands innslupne og Haalands cupminutter. GW7s 3,0 timer mot GW5s 42,5 er en fordel for GW7 som aldri har vært talt. Den opphever ikke GW7s dokumenterte kostnad (klemt mellom MD2 og MD3), men den hører hjemme i regnestykket.

**Funnet av brukeren, ikke av en kontroll i denne filen.** Sjekkpunkt 9 krever at en poengregel slås opp i `05` før den brukes — regelen *var* slått opp og korrekt gjengitt. Det som manglet var et sjekkpunkt for at en regel også må dateres når den brukes i et tidsresonnement. Det er den avledede regelen over.


### Ny feil, 12. september: en ressursberegning gjort på én horisont og anvendt på en annen

`02` har siden 25. august ført at byttetaket «ikke binder», og brukt det til å begrunne at bytter spares gjennom GW1–5. Merknaden var **riktig regnet for horisonten GW6**, som var alt som lå på bordet den dagen. Den ble deretter stående som en generell påstand om planen.

**Regnet på planens faktiske horisont — til wildcardet i GW16 — kastes fire frikjøp** mellom GW8 og GW13, fordi beholdningen står på taket 5 i runder der planen ikke har jobb til den. Taket binder altså fra GW8, og «sparing er gratis» er feil fra og med GW6.

**Rotårsak:** en beregning med en implisitt horisont ble skrevet ned uten at horisonten ble navngitt. Neste leser — inkludert filen selv — leste den som ubetinget. Ingen enkeltpåstand i merknaden var gal; det var rekkevidden som manglet.

**Avledet regel:** *en beregning om en ressurs som akkumuleres og har tak, skal oppgi horisonten den er regnet på, og regnes om når horisonten flyttes.* Gjelder frikjøp, bank, chips og klubbslott — alle fire har tak, og alle fire brukes i argumenter om timing.

**Kostnad:** tre uker der bytter ble avvist med at de var dyre. De var gratis. To av dem ble tatt 12. september (Shaw → Egan, Tzolis → Ødegaard), og det andre lot seg bare finansiere fordi det første frigjorde nøyaktig £0,3m — en margin som ikke hadde eksistert hvis Tzolis hadde falt ett hakk til mens vi ventet.

**Formildende:** merknaden fra 25. august inneholdt også det metodiske argumentet — at den reelle kostnaden ved tidlig handling er å handle på ett kampdatapunkt. **Det argumentet er uberørt og står.** Det var det økonomiske leddet som var feil, ikke det metodiske, og det er verdt å merke seg at det metodiske alene ville gitt samme svar i august og motsatt svar i september, fordi datagrunnlaget har vokst fra én runde til tre.


### Ny feil, 12. september: en konklusjon lagt på et £0,1m prisavvik i stedet for på det argumentet som faktisk bar den

I GW4-gjennomgangen ble Shaw → Konsa avvist med formuleringen **«byttet er ikke bare uklokt, det er blokkert»**, begrunnet med at Shaws salgspris er £4,4m mens `players.csv` fører Konsa i £4,5m. Brukeren oppga £4,4m. **Prisspørsmålet står uavklart** (se det åpne punktet under), men feilen er uavhengig av hvem som har rett på tallet.

**Rotårsak:** det robuste argumentet lå allerede på bordet og ble degradert til støtteargument. Byttet trekker topplagsandelen fra **61,2 % til 47,5 %** — 13,7 prosentpoeng ned, uten at noe er besluttet, altså nøyaktig det anti-drift-regelen i `CLAUDE.md` sier skal stoppe et forslag. Det tallet endrer seg ikke av en prisendring på £0,1m. I stedet ble konklusjonen festet til **det mest volatile feltet i hele datasettet**, som per definisjon kan snu over natten.

**Avledet regel:** *når et bytte kan avvises både på struktur og på pris, skal strukturargumentet bære konklusjonen og prisen stå som merknad.* En pris er et øyeblikksbilde med daglig kjøring; en anti-drift-andel er en egenskap ved troppen. Å la den flyktige størrelsen bære gjør at konklusjonen må tas opp igjen hver natt kl. 00:00 britisk tid, og det er ikke det regelen er til for.

**Skjerpende:** konklusjonen — ikke gjennomfør byttet — var riktig. Det er Regel 8 i arbeidsordren: riktig svar av gal grunn er en feil. Her ville den gale grunnen gjort reell skade, fordi en prisendring i Konsas favør ville lest som at avvisningen falt bort, mens det egentlige argumentet sto uendret.

**Åpent punkt — Konsas pris, uavklart per 12. september:**

| Kilde | Verdi | Grunnlag |
|---|---|---|
| `players.csv`, snapshot `2026-09-12T06:30:00+00:00` | **£4,5m** | `price 4.5`, `cost_change_event +0.1`, `cost_change_start 0.0` — internt konsistent med sesongstart £4,5m → fall til £4,4m (ført i `01` 4. september) → stigning tilbake i GW4-vinduet |
| Bruker, 12. september | **£4,4m** | Oppgitt uten kilde |

`cost_change_start 0.0` er det avgjørende: det betyr at dagens pris **er** sesongstartprisen, og den var £4,5m. Det gjør speilets tall internt sammenhengende, ikke bare påstått. **Sjekk mot appen og lukk punktet** — prisendringer kjøres 23:00 UTC, så ingen av tallene kan ha endret seg mellom hentingen og nå.

### Ny feil, 12. september: to kilder erklært å stå på ulike runder, på et felt begge måler selv

**Da xgstat ble ført inn ble det skrevet en avstemmingsregel med minutter som anker — «`mins` er kanarifuglen». Regelen var feil, og den sperret nettopp det spørsmålet den skulle avgjøre.** `players.csv` og xgstat-filene ble erklært å ligge på hver sin runde fordi Haaland sto med 180 minutter i den ene og 289 i den andre. Konklusjonen ble gjentatt etter at `players.csv` var oppdatert til GW3 — da sto det 270 mot 289, og porten ble fortsatt lest som «ulike runder».

**Filene sto på samme runde hele tiden.** `bonus` stemte for 483 av 483 spillere. Det tallet lå i begge filene mens regelen ble skrevet.

**Rotårsak:** ankeret ble valgt på tilgjengelighet, ikke på definisjon. Minutter finnes i begge kilder, men *måles* av begge — xgstat teller tilleggstid, FPL kapper på 90. To uavhengige målinger av samme fenomen kan aldri avgjøre om kildene er samstemte, for de er per konstruksjon uenige.

**Avledet regel:** *et anker må være et felt den ene kilden eier og den andre bare gjengir.* `pts`, `bonus` og `goals` er FPLs egne tall, xgstat viser dem videre. `mins`, `assists`, `xG` og `xA` regner hver kilde ut selv. Bare den første gruppen kan brukes til avstemming. Samme skille som «Ny regel, 25. august» trekker mellom spillerfelt og aggregatfelt, nå anvendt på tvers av kilder i stedet for innad i én.

**Kostnad:** ett svar forsinket, og en gal regel ført inn i denne fila og stående der til den ble oppdaget. Regelen er erstattet, ikke korrigert.

### Ny feil, 10. september: PLs amendment-artikkel lest som en diff, ikke som en rundeliste

`04` har siden 3. september påstått at Leeds–Crystal Palace «var **ikke** i PLs amendment-liste fra 7. juli, som betyr at den er flyttet fra standardslottet lørdag 15:00 på et eller annet tidspunkt».

**Kampen sto i artikkelen.** Hentingen 10. september gir «Leeds v Crystal Palace (15:00 BST)», lørdag 19. september. Artikkelen lister **hele runden** — også 15:00-kampene, som står uten kringkaster fordi de ikke er TV-valgt. Den er ikke en liste over endringer, tross ordet «amendments» i tittelen.

**Rotårsak:** tittelen ble lest som en definisjon av innholdet. «Fixture amendments for …» ble antatt å bety «kun de kampene som er endret», og fraværet av en kamp ble dermed behandlet som et signal. Ingen kontroll av om artikkelen faktisk var avgrenset slik — artikkelen sto åpen i samme økt og ville avslørt det umiddelbart.

**Skjerpende:** konklusjonen som ble trukket var riktig. Kampen *var* flyttet fra lørdag 15:00. Det er nettopp regel 8 i arbeidsordren — riktig svar av gal grunn er en feil — og her gjorde den gale grunnen faktisk skade: den plasserte flyttingen på et ukjent tidspunkt og fikk punktet ført som «lav prioritet» i stedet for å utløse et oppslag mot Palaces side, som lå ute fra 1. september.

**Formildende:** passasjen var eksplisitt merket «Ikke verifisert», og merkingen holdt filen fra å påstå noe den ikke visste. Det er merkingen som gjorde feilen billig, ikke resonnementet.

**Regel 1 som følger:** **en fikstursak fra premierleague.com er en fullstendig rundeliste, ikke en diff.** At en kamp ikke er nevnt beviser ingenting; det som teller er klokkeslettet raden faktisk oppgir. Skal fravær brukes som argument, må artikkelens egen avgrensning leses først.

**Regel 2 som følger:** **en flytting kunngjøres av begge klubber.** Gir klubb A's side feil sesong eller ikke laster, prøv klubb B før punktet føres som uavklart. 3. september ble leedsunited.com korrekt forkastet på firukersregelen, og punktet lagt dødt — cpfc.co.uk ble aldri prøvd. Forkastingen var riktig; det som manglet var neste kilde.

### Ny feil, 7. september: rundesnittet 36 brukt som sammenligningsgrunnlag i strid med en regel som står i denne filen

I GW3-retrospektivet ble troppens 54 poeng stilt opp mot **36** fra `events.csv` og differansen ført som **+18**. Tallet ble merket som «foreløpig» med en egen begrunnelse utledet i øyeblikket — at søndagskampene kanskje ikke var med.

**Regelen sto allerede i filen.** «Ny regel, 25. august» sier at `average_entry_score` er **verdiløst** før `data_checked: true`, ikke usikkert. Regelen bruker attpåtil **36** som sitt eget eksempel: det var GW1s tall før låsing, og fasit ble **50**. Samme tall, samme felt, samme feilmodus, ett tiendeår inn i sesongen.

**Rotårsak:** forbeholdet ble konstruert fra første prinsipper i stedet for slått opp. Det ga tilfeldigvis riktig retning — tallet er ubrukelig — men på gal begrunnelse og med feil styrke: «kan bli høyere» i stedet for «skal ikke brukes». Regel 8 i arbeidsordren: riktig svar av gal grunn er en feil. At det samme svaret var *strengere* i filen enn i hodet er nettopp poenget med at filen finnes.

**Skjerpende:** `events.csv`-raden i kildehierarkiet over var ført som «Nivå 0» uten forbehold, mens regelen tjue linjer høyere sa det motsatte. Filen motsa seg selv, og oppslaget som ville avslørt det ble ikke gjort. Raden er rettet i dag.

**Regelen som fulgte:** **et forbehold skal hentes, ikke formuleres.** Er Claude i ferd med å skrive «dette tallet kan være usikkert fordi …» om et felt fra en datakilde, er det signalet om å `grep`-e `03` for feltnavnet først. Et selvformulert forbehold er en gjetning med høflig ordlyd.

**Konsekvens for GW3-fasiten:** differansen mot snittet er ikke tallfestet. Den føres når `data_checked` snur, ikke før.

### Ny feil, 7. september: `finished`-kolonnen i `fixtures.csv` lest uten kontroll

I samme gjennomgang ble `fixtures.csv` hentet for å avgjøre om GW3 var ferdigspilt. Alle ti kamper hadde `finished: False` **og** sluttresultat. Observasjonen ble notert som et kuriøsum og lagt til side, og konklusjonen ble trukket fra resultatkolonnene i stedet — riktig, men uten at kolonnen som faktisk skulle svare på spørsmålet ble underkjent eksplisitt.

**Rotårsak:** et felt som oppfører seg umulig ble behandlet som støy i stedet for som funn. Hadde det stått `True` på en kamp som ikke var spilt, ville samme lesemåte gitt gal konklusjon i stedet for riktig.

**Regelen som fulgte:** **et felt som motsier seg selv skal underkjennes skriftlig, ikke omgås stille.** Er kolonnen ubrukelig, føres den som ubrukelig i kildehierarkiet samme økt — ellers blir den lest på nytt av neste økt som ikke så selvmotsigelsen. Ført inn i snapshot-seksjonen over.

### Ny feil, 4. september: to påstander levert fra minne mot filer som sto åpne — fjerde forekomst

I gjennomgangen av overgangsvinduets siste døgn skrev Claude to ting ingen kontekstfil støtter, i samme svar, uten å ha åpnet `01` eller `02`.

**1. O'Reillys banerolle påstått som avklart.** En artikkel hevdet at Enzo Fernández' ankomst truer O'Reilly. Claude avviste det med at «Enzo er sentral midtbane, O'Reilly er venstreback». `02` sier eksplisitt det motsatte: rollen er **uavklart** — mancity.com lister elleveren uten posisjoner, FotMob fører ham i midtbanen (nivå 5), og Sportradars «defender» er FPL-klassifisering. Står O'Reilly i midtbanen, er Enzo nøyaktig den konkurransen artikkelen påstår, og avvisningen er gal på sitt eget premiss. **Samme feil som Guehi-raden 25. august**: FPL-posisjon brukt som bevis på banerolle, mot en regel som allerede står i denne filen.

**2. Elanga ført som planlagt Tzolis-erstatter.** Claude skrev at Newcastles kjøp av Fernandez-Pardo (£51m) truer «Elanga-planen». **Navnet Elanga finnes ikke i noen av de seks kontekstfilene** — kontrollert med `grep` etterpå. `01` navngir **Gakpo £7,0m** som førstevalg hvis Tzolis mister plassen, to steder. En Newcastle-signering er dermed irrelevant for en plan som ikke eksisterer, og et forslag ble vurdert mot feil alternativ.

**Rotårsak, felles:** brukerens melding var en oversikt uten spørsmål, og Claude leste det som at filoppslag var unødvendig. Priser og klubber ble derimot verifisert grundig mot `players.csv` — verifiseringen gikk til den kilden som var lettest tilgjengelig, ikke til den som eide svaret. **Fjerde forekomst av «komprimert minnesammendrag brukt som kilde» på under to uker** (27. og 28. august, 3. september).

**Regelen som fulgte:** regelen fra 3. september utvides fra tall til **planer og roller**. Et minnesammendrag er heller ikke kilde på hva planen er, hvem som er navngitt kandidat, eller hva som er avklart kontra åpent. **Terskelen for å åpne filene er ikke at brukeren stiller et spørsmål — den er at svaret berører tropp, plan, rolle eller regel.** Skal Claude motsi en påstand utenfra, leses filen som eier temaet først: en motsigelse krever minst like godt grunnlag som påstanden den skal velte.

### Ny feil, 3. september, sent: sekundærkilde avvist på en antakelse i stedet for et oppslag

Claude forkastet en merknad fra starting11.com om at City hadde Champions League-kamp tre dager etter Coventry-kampen, med begrunnelsen at «det stemmer ikke med et normalt UCL-oppsett i september». Merknaden var korrekt: ligafasen 2026/27 starter tirsdag 8. september, og City spiller Porto borte den kvelden (UEFA.com, nivå 1 for egen turnering). Kampen mot Coventry er lørdag 5. september.

Avvisningen hvilte på et mønster fra tidligere sesonger, der ligafasen har startet midt i september. Kalenderen ble aldri slått opp. Feilen forplantet seg: Triple Captain ble låst til GW7 uten at europakalenderen var kontrollert, og GW7 viste seg å ligge mellom MD2 og MD3 — den verste av kandidatrundene, ikke den beste.

**Rotårsak:** en antakelse om hva som er normalt ble brukt som grunnlag for å forkaste en kilde. Det er samme handling som regel 1 forbyr, utført i motsatt retning — ikke å gjette et svar, men å gjette at et svar er galt. «Jeg fant ingen» dekker begge retninger: fravær av bekreftelse er ikke motbevis.

**Regelen som fulgte:** **en sekundærkilde forkastes kun mot et oppslag, aldri mot en antakelse om hva som er sannsynlig.** Kan påstanden ikke kontrolleres i øyeblikket, merkes den som ubekreftet og tas med videre — den forsvinner ikke.

**Avledet regel for chip-planlegging:** **europakalenderen (UCL, EL, Conference) og landslagsvinduer skal kontrolleres før en runde settes for Triple Captain eller Bench Boost.** Fikstursvanskelighet alene er utilstrekkelig når spilleren tilhører en klubb i Europa. Datoene ligger på UEFA.com; kampdato for Premier League i `fpl-data/fixtures.csv`.

### Ny feil, 3. september: komprimert minnesammendrag brukt som kilde på troppssammensetning

Claude listet benken som «Dúbravka, Davis, Diop, Slater» i sitt første svar i økten. **Dúbravka ble solgt 21. august** (→ Verbruggen), noe `01` sier eksplisitt i både troppstabellen og endringsloggen. Feilen ble oppdaget først da benkens faktiske poeng ble hentet fra `entry/picks/gw2.csv`, der Verbruggen står på benken.

Samme feil lå uavhengig i prosjektets minnesammendrag, som daterte seg til GW2 (28. august) men bar en troppssammensetning fra før 21. august. Sammendraget hadde også anti-drift-nevneren på **£31,5m** — tallet fra før Dúbravka→Verbruggen. `01` linje 115 sier «Nå £32,0m etter Verbruggen-byttet (var £31,5m)», og tallet er £32,1m i dag etter Calafioris prisstigning. To feil, én årsak.

**Rotårsak:** et komprimert sammendrag er en gjengivelse av filene på et tidspunkt, ikke filene. Det bærer ingen mekanisme for å oppdatere avledede tall når input endrer seg, og det oppgir sin egen dato uten å garantere at alt innholdet er fra den datoen. Å lese det som fasit er samme feiltype som er loggført 27. august («et tall i `01` fulgte ikke med da input endret seg») og 28. august («tidssoneforveksling mellom minnesammendrag og prosjektfil») — tredje gang på under to uker.

**Regelen som fulgte:** **et komprimert minnesammendrag er aldri kilde på troppssammensetning, priser, eierandeler eller andre tall som endrer seg. Det er en peker til hvor svaret står, ikke svaret.** Skal et slikt tall nevnes, hentes det først fra `01`, fra `context/`-filene eller fra `fpl-data`. Gjelder også når sammendraget virker ferskt og internt konsistent — begge disse gjorde det.

**Avledet sidekonsekvens:** samme regel gjelder Claudes egne tidligere svar i økten. Filen leses fra disk før hver redigering, ikke fra det Claude selv skrev lenger opp.

### Ny feil, 28. august, sent: overstyringsklausul anvendt bokstavelig, uten å sjekke om mekanismen bak den fortsatt gjaldt

Claude reverserte GW2-benkerekkefølgen fra Slater/Davis/Diop til Davis/Diop/Slater med begrunnelsen at Regel 7-overstyringens navngitte vilkår («et konkret, tallfestet skadeflagg») ikke lenger var oppfylt etter at både Gibbs-White- og N.Williams-flaggene ble lukket. Brukeren spurte hvorfor ikke den opprinnelige rekkefølgen sto ved lag, og ved gjennomgang viste reverseringen seg å være feil.

**Hva som ble oversett:** selve mekanismen bak Regel 7 (motoren hopper over en ugyldig erstatning) gjør konsekvensen av rekkefølgen asymmetrisk. En benket forsvarer er ugyldig ved en forsvarerblank uansett hvor lavt han står — rekkefølgen er irrelevant der. Men en benket forsvarer *er* gyldig ved en midtbane- eller spissblank (3-4-3 → 4-3-3 er lovlig), og konkurrerer da reelt med en benket midtbanespiller om plassen. I det reelle valget avgjør ren benkerekkefølge hvem som spilles inn. Fiksturforskjellen mellom Slater (Coventry hjemme) og Davis/Diop (Man Utd borte) eksisterer helt uavhengig av om noen har et navngitt flagg. Flagget var aldri den bærende begrunnelsen for å sette Slater først — det var bare den letteste måten å utløse riktig konklusjon på, og da det forsvant, ble hele konklusjonen feilaktig behandlet som om grunnlaget var borte.

**Regelen som fulgte:** når en klausul er skrevet med et konkret utløsende vilkår (her: et navngitt flagg), og vilkåret forsvinner, skal den **underliggende mekanismen** — ikke bare vilkårets bokstav — sjekkes på nytt før en konklusjon reverseres. Et utløsende vilkår er ofte bare én vei til en konklusjon, ikke den eneste. Regel 7s overstyringsklausul er foreslått omformulert i `01` til å gjelde forventet avkastning direkte, ikke et navngitt flagg — ikke besluttet, kun foreslått.

**Ikke verifisert:** resonnementet om auto-sub-motorens skip-mekanikk ved to eller flere samtidige blank er ikke sjekket mot `05-spillets-regler.md` denne økten. Énblank-tilfellet (det klart vanligste) er robust; flerblank-tilfellet hviler på alminnelig forståelse av hvordan motoren virker, ikke på et fersk oppslag.

### Ny feil, 28. august, kveld: samme tidssoneforveksling gjentatt — denne gangen mellom minnesammendrag og prosjektfil

I en vurdering av et GW2-nyhetsbrev hevdet Claude at deadline var oppgitt til «19:30» i egne notater, at nyhetsbrevets «18:30 BST» dermed avvek fra det, og tilbød å rette en «feil» i `02`. Etter at brukeren lastet opp den faktiske filen, viste `02` seg å ha vært riktig hele tiden: **18:30 BST / 19:30 norsk** — samme klokkeslett i to tidssoner, ikke to ulike klokkeslett. Ingen feil fantes i prosjektet.

Feilen lå i det komprimerte minnesammendraget Claude hadde tilgang til før filene ble lastet opp. Sammendraget skrev «GW2 Friday 19:30 lock» uten å bevare skillet mellom BST og norsk tid som `02` selv holder konsekvent i hver eneste rad. Claude sammenlignet dette upresise tallet direkte mot nyhetsbrevets BST-oppgitte klokkeslett, uten å åpne kildefilen først.

**Dette er nøyaktig samme feiltype som ble loggført 27. august** («Klokkeslett i to tidssoner» — 20:00 minus 19:30 norsk ga feilaktig 30 minutter i stedet for riktig 90). Forskjellen er hvor de to tallene kom fra: den 27. august sto begge i samme fil; denne gangen kom det ene fra et minnesammendrag og det andre fra en ekstern kilde. Regelen fra 27. august dekket ikke dette tilfellet eksplisitt, og ble derfor ikke anvendt.

**Regelen som fulgte:** utvid 27.-august-regelen. Før et tidsavvik påstås — uansett om begge tallene står i én fil, én står i et minnesammendrag, eller én kommer fra en ekstern kilde — konverter til én tidssone **og** åpne kildefilen for å lese den fulle originalteksten, ikke et sammendrag av den. Et komprimert minne kan slette et skille (som BST/norsk) uten at det er synlig at noe mangler. «Jeg har notert X» er aldri sterkere bevis enn kildefilen X angivelig kommer fra.

### Ny feil, 28. august: prosjektfiler redigert på tvers av chat uten fersk sjekk

Claude kopierte `01` og `03` fra `/mnt/project` i én chat og redigerte dem direkte, uten å spørre om en parallell chat kunne ha endret dem siden siste synk. Brukerens dokumenterte arbeidsflyt går på tvers av flere chatter og enheter (Mac og mobil). Resultatet var filer som, hvis lastet opp direkte, ville slettet GW2-beslutningen, GW2-laguttaket, prisstatusoppdateringen 27. august, anti-drift-korrigeringen, Chelsea-europastatusen, Rogers-revurderingen og tidssonerettelsen — alt utført i den andre chatten i mellomtiden. Brukeren fanget det selv, ved å diffe før opplasting.

**Regelen som fulgte:** samme prinsipp som filnavnregelen («stol aldri på en tidligere økts konklusjon uten fersk `ls`»), utvidet til å gjelde på tvers av chatter — spør eksplisitt om en fil kan være endret et annet sted før redigering når arbeidsflyten er kjent å gå på tvers av økter, og lever endringer som isolerte patcher mot brukerens egen innlimte/opplastede tekst når det er noen tvil om hvilken versjon som er gjeldende, ikke som fulle filerstatninger fra en antatt kanonisk kopi.

### Ny feil, 27. august, verifiseringsrunde: et tall i `01` fulgte ikke med da input endret seg

Under en full gjennomgang av alle seks filer før commit ble to interne motsigelser funnet i `01`, begge fra samme økt tidligere samme dag.

**1. Anti-drift-tallet.** Seksjonen «Anti-drift-metrikken» (fastsatt 19. august, definert som løpende, ikke historisk) ga £19,5m av £32,0m = 60,9 % — beregnet fra Calafioris kjøpspris £5,5m. Samme fil førte senere samme økt inn at Calafiori hadde steget til £5,6m natt til 27. august. **De to tallene sto side om side uten at det ene ble oppdatert etter det andre.** Chelsea-seksjonen gjentok i tillegg eksplisitt «Topplagsandelen står uendret på £19,5m» — en påstand skrevet før prisøkningen ble kjent, men aldri korrigert etter at den var det.

**2. Klokkeslett i to tidssoner.** GW2-laguttaket skrev at Man City–Crystal Palace («20:00 britisk tid») sparkes i gang «30 minutter etter GW2-fristen». Fristen er 18:30 BST — 19:30 er den **norske** tiden for samme frist. 20:00 minus 19:30 (norsk) ga 30; riktig avstand i én tidssone er 90 minutter, som også er nøyaktig det `05` fastsetter som standardavstanden mellom frist og første avspark.

Begge feilene ble funnet ved å kryssjekke `01` mot seg selv (mellom to seksjoner) og mot `04`/`05` (nivå 0-kilder for henholdsvis kamptid og regelverk) — ikke ved at brukeren pekte på dem.

**Regelen som fulgte:** når et tall skrives inn ett sted i en fil, søk gjennom **resten av samme fil** etter avledede tall som bygger på det, i samme økt. Og: **konverter alltid til én tidssone før to klokkeslett trekkes fra hverandre** — spesielt når filen selv veksler mellom britisk og norsk tid slik denne gjør konsekvent ellers.

### Ny feil, 27. august: firukersregelen brutt på egen kontrollert kilde

I en vurdering av Newcastles laguttak til GW2 ble Anthony Gordon oppgitt som tvilsom, hentet fra en Spurs Web-artikkel. **Samme artikkel var i samme svar allerede identifisert som å inneholde en feil manager** (Thomas Frank i stedet for bekreftet De Zerbi) — nøyaktig det signalet firukersregelen (21. august) ble skrevet for å fange. Artikkelen viste seg datert **9. februar 2026**, over seks måneder gammel. I stedet for å forkaste hele kilden idet manager-feilen ble oppdaget, ble én annen detalj fra samme artikkel (Gordon) likevel brukt, uten kryssjekk mot en gyldig kilde.

Brukeren fanget feilen. Oppslag viste at Gordon ble solgt til Barcelona, overgang fullført **30. mai 2026** (tre uavhengige kilder samstemte på beløp: ca. £69,3m / €80m). Han har ikke vært Newcastle-spiller siden.

**Dette er nøyaktig samme mønster som Arne Slot-eksemplet regelen selv ble skrevet på grunnlag av** (se firukersregelen under): feil manager avslører feil sesong. Forskjellen er at denne gangen ble signalet faktisk observert — og likevel ikke fulgt til sin konklusjon.

**Regelen som fulgte:** når én detalj i en kilde avslører feil sesong eller periode (feil manager, feil resultat, et datostempel som ikke stemmer), forkastes **hele** kilden i samme øyeblikk — ikke bare den detaljen som utløste mistanken. Dette gjelder også når en annen del av samme kilde virker plausibel eller ikke direkte er motsagt av noe annet. Dette er samme presisering som kildekonflikten 22. august («én gal rad diskvalifiserer ikke kilden»), men med motsatt fortegn: der gjaldt det én gal rad i en ellers pålitelig kilde, her gjelder det én rad som beviser at hele kilden er fra feil periode.

### Ny feil, 25. august: aggregatfelt fra API-et ført som verifisert rundefasit

Claude rapporterte «Snitt 36» og «Høyeste enkeltlag 114» i en tabell merket som API-verifisert. Faktisk: **48 og 131**. Brukeren måtte korrigere.

Feilen har to lag. Det ytre er tallene. Det indre er at hele `events`-blokken ble behandlet som én kilde med én pålitelighet, fordi *andre* felter fra samme henting stemte. Claude skrev riktignok at runden ikke var låst, men lot så tallene stå i en tabell uten forbehold — **et generelt forbehold øverst opphever ikke en presis påstand lenger nede.**

Samme henting ble brukt til chipbruk, rangerte lag, «mest kaptein: Haaland» og «rundens beste spiller: De Cuyper 17». **Alle disse viste seg riktige etter låsing** — se tabellen i regelen øverst. Bare de tre poengaggregatene var gale.

**Det gir en andre feil i samme sak:** karantenen ble satt for bredt. Åtte felter ble erklært uverifiserte fordi to var gale, uten at de øvrige seks ble sjekket. Det er samme overkorreksjon i motsatt retning av den opprinnelige feilen — først for tillitsfull mot hele blokken, så for mistroisk mot hele blokken. **Ingen av delene er en sjekk.**

**Regelen som fulgte:** se regelen om aggregatfelt øverst i filen. Og: når ett tall fra en kilde viser seg galt, karanteneres hele feltgruppen fra samme kilde til hver enkelt er etterprøvd — den skal ikke reddes felt for felt med «men dette virker riktig».

### Ny feil, 25. august kveld: to påstander om marked og priser

**1. `price_change_projections` lest feil.** Claude skrev at Calafiori «passerer 100 % i neste kjøring — stiger etter alt å dømme i natt», basert på `offset 0: 92,3 %` og `offset 1: 127,0 %`. **`offset 0` er progresjonen ved kveldens frist, ikke et varsel om at den passeres.** 92,3 % utløser ingenting. Riktig lesning: stigning natt til torsdag, ikke i natt. Bekreftet mot LiveFPL, som lander på samme døgn.

**Regelen som fulgte:** `offset n` er en tilstand ved frist *n*, ikke en hendelse. En stigning inntreffer først i den første offseten der verdien er **over 100**.

**2. «Alternativet ingen hadde lagt på bordet».** Claude presenterte B.Fernandes → Palmer som et upåaktet trekk. Det er det **tiende hyppigste byttet i spillet**, gjort av 4 899 lag. Påstanden var en retorisk figur uten datagrunnlag, i en fil hvor separasjon fra template er hele formålet.

**Regelen som fulgte:** påstander om at et trekk er upåaktet krever byttetall. Uten dem skrives forslaget som forslag, uten adjektiv.

### Ny feil, 25. august: en kilde forkastet i sin helhet fordi én kolonne var ubrukelig

Claude skrev at Sportradars oppstilling for Fulham–Chelsea var «ubrukelig på banerolle» og begrunnet det med at den førte **seks forsvarere** i elleveren. Konklusjonen om posisjonsetikettene var riktig. Slutningen om at elleveren dermed ikke kunne brukes, var det ikke — **seks forsvarere er nøyaktig hva en treer bak med to wingbacker gir**, og alle elleve navnene stemte mot lagoppstillingsgrafikken brukeren la fram etterpå.

Kilden inneholdt altså svaret Claude etterlyste, og Claude kastet den fordi én kolonne var feil.

**Regelen som fulgte:** forkast felt, ikke kilder. Når noe i et datasett er åpenbart galt, skal det navngis **hvilken kolonne** som er gal og hva resten fortsatt kan brukes til. Dette er samme feiltype som karantenen av `events`-blokken over, begått i samme økt.

### Ny feil, 25. august: projisert ellever brukt som avgjørende bevis (Egan → Diop)

`01` skrev 19. august: «Hulls projiserte GW1-ellever fører **Mendy i midtstopperparet og Egan ute**. Ipswich' projiserte XI fører Diop og Davis i bakre firer. **Byttet er ikke lenger valgfritt.**»

Hulls faktiske ellever mot Man Utd: Tzolakis; **Mendy, Egan**, Ajayi, Coyle, Stroud; Crooks, Slater, Giles; Belloumi, McBurnie. **Begge startet.** Egan: 21 DefCon, clean sheet, 27 BPS — 8 poeng (regnet mot `05`). Diop: 2 poeng.

Konklusjonen om å eie en startende £4,0m-forsvarer var ikke gal i seg selv. Formuleringen **«ikke lenger valgfritt»** var det: den ga nivå 5-bevis vetorett over et valg, i direkte strid med kildehierarkiet i denne filen. Merk at årsaksregelen ble anvendt riktig (Mendy signerte 12. august), men på feil spørsmål — den svarte på «eier Egan drakta?» og ikke på «starter han i GW1?».

**Regelen som fulgte:** en projisert ellever kan aldri gjøre et bytte obligatorisk. Den kan bare flytte et bytte fra «avvist» til «vurderes». Ord som «ikke lenger valgfritt», «tvunget» og «må» krever nivå 1–2-bevis.

### Ny feil, 25. august: to avvisninger hvilte på premisser GW1 motbeviste

| Spiller | Skrevet i `01-vurderte-spillere.md` | Hva som faktisk skjedde |
|---|---|---|
| **Guehi £6,0m** | «han er **midtstopper** — den ene profilen den verifiserte BPS-endringen faktisk rammer» | Spilte sentral midtbane i Citys 4-2-3-1, scoret utligningen, 31 BPS, 2 bonus. **10 poeng** (regnet mot `05`). Rollen er fra ESPNs kampreferat — sekundærkilde, ikke bekreftet fra mancity.com |
| **Semenyo £8,5m** | «**Ikke i FFScouts predikerte GW1-ellever** mot Bournemouth» | Startet på venstrekanten i Dokus fravær. Bekreftet fra **mancity.com** sin egen elleverliste, nivå 1 |

Semenyo-raden er samme feil som Egan-raden: en predikert ellever brukt som bevis for det motsatte av det som skjedde. Guehi-raden er en annen feiltype — **posisjon antatt fra fjorårets rolle og deretter brukt som tesegrunnlag.**

**Regelen som fulgte:** en avvisning som hviler på posisjon skal oppgi *hvor* posisjonen er verifisert. FPLs posisjonsklassifisering er ikke bevis på hvor en spiller står på banen; den er bevis på hvordan poengene beregnes.

### Ny feil, 22. august: regelendring utledet av at noe manglet i egen fil

Claude meldte to ganger at «spisser får DefCon-poeng i 2026/27» som et nytt funn fra API-et, og skrev at det motsier `02`s «DefCon uendret». Begge deler var feil. Spisser har hatt DefCon siden 2025/26, og `02`s «uendret» var korrekt hele veien. Det eneste som manglet i `02` var at spisser ikke sto nevnt i en parentes.

Grunnlaget for påstanden var at API-et viser `FWD: 2` mens `02` bare nevner forsvarere og midtbane. **Fraværet av en linje i vår egen fil ble lest som bevis på en endring i spillets regler.** Påstanden ble dessuten gjentatt som «den som faktisk kan flytte en beslutning» før den var slått opp.

**Regelen som fulgte:** en fil kan være ufullstendig uten at verden har endret seg. Et avvik mellom en datakilde og en kontekstfil er først og fremst en hypotese om **filen**, ikke om regelverket. Regelendringer slås opp i regelverket — se sjekkpunkt 9 og nivå 0 i kildehierarkiet.

### Ny feil, 22. august: reparert fil overskrevet med den ureparerte originalen

Under arbeidet med regelfunnene kopierte Claude `02` fra opplastingsmappen inn i arbeidsmappen for å ha en «ren» fil. Opplastingen er **prosjektversjonen fra før reparasjonen**, så kopien slettet stirettingen `claude/04-…` → `04-…` og begge oppdaterte headerlinjer. Feilen ble oppdaget fordi et skript stoppet av en helt annen grunn og filen ble inspisert.

**Regelen som fulgte:** opplastingsmappen er et **arkiv av det som ble sendt**, ikke en kilde til gjeldende versjon. Etter første redigering er arbeidsmappen fasit. Kopier aldri «tilbake til original» uten å sjekke hvilke endringer originalen mangler — det er samme feiltype som «opplastet kopi lest som kanonisk», bare i motsatt retning.

### Kildekonflikt, 22. august: strafferedning oppgitt som −8 BPS

En brukerlevert oppsummering av 2025/26-endringene (fpl.page) skriver at «a penalty save deduction was adjusted to -8 BPS». Det er feil fortegn. premierleague.com skriver 20. juli 2026 at en keeper **tjente** 8 BPS for en strafferedning i 2025/26, og at tallet faller til 7 i 2026/27. `05` bekrefter 7 for inneværende sesong.

**Vi stoler på premierleague.com og `05`.** De øvrige påstandene i samme oppsummering — straffemål 12 flatt, mål 24/18/12 etter posisjon, redning på strek 9, takling 2 — stemmer alle mot `05`, og er derfor brukt som bekreftelse på at de kategoriene er uendret fra 2025/26. **Én gal rad diskvalifiserer ikke kilden, men den avgjør at ingen rad derfra brukes uten kryssjekk mot `05`.**

### Ny feil, 22. august: startplass utledet av en poengsum

Claude skrev «Tzolis startet og fikk 6» på grunnlag av miniligafilens poengtabell. Poengsummen alene beviser ikke start. Seks poeng for en midtbanespiller går opp på minst tre måter, og **1 (innbytt under 60 min) + 5 (mål) = 6** er én av dem. Påstanden om start kom altså før beviset for den.

Konklusjonen viste seg riktig da kamptroppen ble slått opp — Tzolis sto i elleveren. Men det er femte gang mønsteret **riktig konklusjon, gal begrunnelse** er loggført i denne filen, og det er mønsteret som er problemet, ikke utfallet.

**Regelen som fulgte:** en poengsum er et *resultat*, ikke en *oppstilling*. Den kan bekrefte at en spiller deltok, aldri at han startet. Skal startplass hevdes, skal den hentes fra kamptroppen. Dette er en utvidelse av «oppstillingen vinner over projeksjonen» til også å gjelde bakover: **oppstillingen vinner også over poengsummen.**

### Ny feil, 22. august: innhold slettet i en omskriving uten at slettingen ble flagget

Ved omskrivingen av `01` 21. august kveld forsvant linjen om at **Arteta selv navnga Illan Meslier** som ny Arsenal-signering. Femten linjer ble fjernet i den økten. Fjorten var erstatninger — en linje byttet mot en som inneholdt den. Én var et rent tap. Ingen så det før `git diff` viste det dagen etter.

Faktumet overlevde i `03`s «mangler»-rad, men kilden gjorde det ikke. En nivå 1-observasjon ble redusert til en huskelapp om at noe manglet i en prisliste.

**Regelen som fulgte:** når en seksjon skrives om, list hva som **fjernes**, ikke bare hva som legges til. Fra nå gjør git dette automatisk. Det er hovedgrunnen til at filene skal ligge i repo og ikke bare i prosjektet — prosjektet viser siste versjon, git viser hva siste versjon kostet.

### Ny feil, 22. august: opplastet kopi lest som kanonisk filnavn

Claude hevdet at fem referanser til `fixtures-2627.csv` (med bindestrek) i `02` og `03` var brutte, og at filen skulle hete `fixtures2627.csv` (uten). Konklusjonen den gang var at motsatt var sant — at den lokale filen hadde bindestrek med identisk hash, og at opplastingen til prosjektet hadde strippet den.

⚠️ **Den konklusjonen holdt ikke. Rettet 22. august, kveld.** Ved gjennomgangen samme kveld var prosjektfilen `fixtures2627.csv` — **uten bindestrek** — mens alle fem tekstreferansene fortsatt brukte bindestrek. Enten var «identisk hash»-sjekken feil den 22. august tidligere på dagen, eller filen ble lastet opp på nytt uten bindestrek i mellomtiden. Ingen av delene er etterprøvd nå; det faktiske filnavnet er verifisert direkte med `ls` mot `/mnt/project/`, ikke utledet. **Alle referanser i `01`–`04` og `CLAUDE.md` er rettet til `fixtures2627.csv`** for å matche det bekreftede filnavnet.

**Regelen som fulgte, stående:** én observert artefakt slår ikke fem samstemte referanser *uten at artefakten er verifisert på nytt*. Men motsatt gjelder også: fem samstemte referanser beviser ikke et filnavn hvis ingen av dem er sjekket mot disk samme økt. **Ved filnavnkonflikt: sjekk disk direkte (`ls`) hver gang, stol aldri på forrige økts konklusjon om at det er avklart** — filnavn kan endre seg mellom opplastinger på en måte ingen tekstreferanse fanger opp.

### Ny feil, 21. august kveld: bench-mekanikk forvekslet med kampdeltakelse

Kinsky ble omtalt som «garantert null poeng» i en Bench Boost-vurdering, med begrunnelsen at han er benket i vår ellever. Det er sant i **normale** runder — bench teller ikke da, uansett hvem som er der. Men Kinsky **spiller** for Tottenham mot Brentford uansett, og med Bench Boost aktivert ville hans faktiske poeng fra den kampen ha telt fullt ut. Feilen ble brukt som argument for å utsette Bench Boost i GW1 — et argument som falt bort idet feilen ble rettet, men konklusjonen (vent til etter GW16-wildcarden) sto likevel, nå på riktig grunnlag: chipen er engangs, og et bevisst bygget benk i en dobbeltrunde har høyere forventet verdi enn en tilfeldig sammensatt GW1-benk, ikke fordi GW1-benken er «død».

**Regelen som fulgte:** skill mellom «teller ikke i vårt lag» og «spiller ikke sin kamp». Det første er en konsekvens av chip-valg; det andre er en faktisk tilgjengelighetsstatus. Sjekk alltid om en benket spiller faktisk spiller for klubben sin før en påstand om «null poeng» brukes i en chip-vurdering — de to spørsmålene har forskjellige svar.

⚠️ **Syv nye oppføringer 20.–21. august. Alle er begått av Claude i løpet av det siste døgnet før GW1-deadline.**

| Feil | Hva skjedde | Regelen som fulgte |
|---|---|---|
| **Protokollen brukt som optimeringsverktøy** | Gjennom hele deadline-dagen ble hvert forslag testet mot «velter ny informasjon den gamle konklusjonen?» — aldri mot «hva ville jeg valgt hvis jeg bygget troppen i dag?». Denne filen er bygget for å hindre *feil*. Ingen regel i den tester *allokering*. En tropp kan passere hele protokollen og likevel være middelmådig. Brukeren måtte spørre «hvorfor vil du ikke vurdere endringer?» før gjennomgangen ble gjort. | **Fravær av feil er ikke bekreftelse.** Før hver deadline: still spørsmålet «hvis troppen var tom, ville jeg valgt denne spilleren til denne prisen?» for hvert slott — separat fra spørsmålet om noe har endret seg. |
| **Gulvpris forvekslet med handlingsrom** | Dúbravka-slottet ble avvist to ganger med «£4,0m er gulvet for keepere, ingen handling mulig». Gulvprisen er irrelevant. Spørsmålet var om £0,5m kjøpte en toer som **spiller** — og det gjorde den (Verbruggen £4,5m, 37 av 37 kamper). Rotårsak: `01`s beslutning fra 19. august om å beholde Dúbravka ble lest som at slottet var avgjort. Den beslutningen avviste et *dårlig argument mot* Dúbravka; den svarte aldri på om slottet var godt brukt. | **En trukket anbefaling lukker ikke slottet.** Skill mellom «argumentet mot var galt» og «valget er riktig». Og enumerér alltid hva et beløp faktisk kjøper — ikke hva som er billigst i klassen. |
| **Forhåndsomtale lest som skadeliste — tredje gang samme mønster på to døgn** | Brit Briefs artikkel var en *forhåndsomtale av hva Maresca kom til å bli spurt om*: «Maresca will provide injury updates on the likes of Doku and Nunes… Marmoush also picked up a knock». Det ble gjengitt som en skadeliste med seks poster og formuleringen «systematisk demontert». Marescas faktiske ord samme ettermiddag: **kun Doku ute, 2–3 uker, Nunes tilbake, Marmoush ikke nevnt.** | **Se de tre oppføringene over og under denne.** Šeško (Yahoo/AOL), Mbeumo-posisjonen (Yahoo) og City-skadene (Brit Brief) er samme feil tre ganger på under 48 timer: **en sekundærkildes parafrase, forhåndsomtale eller projeksjon gjengitt som primærkildens ord.** Mønsteret er nå navngitt som egen regel — se under. |
| **Inflatert premiss drev en avvisning** | Gibbs-White → Semenyo ble avvist med «å øke City-eksponeringen motsier min egen City-analyse». Den analysen var den inflaterte skadelisten over. Konklusjonen holdt — £0,5m for 0,20 i fikstursforskjell er en dårlig handel — men begrunnelsen var sirkulær: en feil jeg selv hadde laget, ble brukt som argument. | **Fjerde gang samme mønster: riktig konklusjon, gal begrunnelse.** Når en avvisning hviler på en analyse fra samme økt, kryssjekk analysen før du bruker den som premiss. |
| **Manglende oppkjøringsminutter lest som fravær fra planene** | Det ble hevdet i to svar at «Spurs' bakre firer ikke finnes» fordi Porro, Udogie og van de Ven ikke hadde spilt i sommer. De Zerbi utpekte samme dag fem lagkapteiner, og **van de Ven og Porro var to av dem.** | **Fravær fra oppkjøringen er ikke fravær fra planene**, særlig for sene VM-returnerende. Det er samme feiltype som VM-flagget på Groß: et *filter* brukt som en *dom*. |
| **Sekundærkilde oppgraderte hedget primæruttalelse** | Det ble rapportert at «Carrick har bekreftet at Šeško er tilgjengelig for uttak». Carricks faktiske ord: «*Ben is back training… looking forward to getting him some minutes.*» Yahoo og AOL skrev «set to be available for selection, Carrick has confirmed», og oppgraderingen ble gjentatt som faktum. | **Speilbildet av Vicario-feilen.** Der ble et *could* lest som usikkerhet; her ble «back training» lest som bekreftelse. Samme rotårsak: primærkilden ble ikke lest. **Les alltid trenerens egne ord før du gjengir en sekundærkildes sammendrag av dem.** |
| **Gruppeuttalelse lest som navngitt klarering** | Glasners «Yates og Savona blir ikke i troppen, vi har 23 spillefør spillere» ble rapportert som «en eksplisitt klarering av både N.Williams og Gibbs-White». Ingen av de to ble nevnt. Glasner sa dessuten «*I will make my decisions tomorrow*». | **Tilgjengelighet er ikke uttak, og fravær fra en skadeliste er ikke nærvær i en ellever.** Kravet om positivt signal krever et navn. |
| **Aggregator prioritert foran klubbside** | Kl. 15:24 ble det meldt at «ingenting fra dagens pressekonferanser er publisert». Arsenal.com hadde da lagt ut fullt referat fra Artetas pressekonferanse. Det ble søkt på FFScouts liveblogg og generiske nyhetssøk, men ikke gått til klubbens egen nettside — **nivå 1 i kildehierarkiet**. | **Gå klubb for klubb til primærkilden før du melder at noe ikke finnes.** «Jeg fant det ikke» er ikke «det er ikke publisert». |
| **Mbeumo-posisjonen revidert fire ganger på tre dager** | Framstillingen gikk fra «bekreftet spiss» til «uavklart» til «Cunha på nieren» til «uavklart» mellom 19. og 20. august, uten at noen beslutning endret seg. | **Når et spørsmål ikke lar seg besvare fra tilgjengelig bevis, skal det avklares som irrelevant — ikke besvares på nytt hver runde.** Spørsmålet som betydde noe var «starter han», og svaret var ja hele veien. |

### Ny feil, 21. august kveld: årstall ikke sjekket før bruk

Et si.com-oppslag om Szoboszlai ble brukt i Szoboszlai-vurderingen. Artikkelen omtalte Arne Slot som Liverpool-manager — han er avgått, Iraola er bekreftet manager for 2026/27. URL-en bar datostempelet «8-25-25»: artikkelen var fra august **2025**, ett år gammel. Feilen ble oppdaget fordi manager-navnet var åpenbart galt, ikke fordi datoen ble sjekket først.

**Regelen som fulgte:** se firukersregelen øverst i filen. Sjekk publiseringsdato før innhold brukes, ikke som feilsøking etterpå.

### Regel, ny 21. august: skill parafrase fra sitat

Tre feil på under 48 timer hadde identisk rotårsak. Alle tre kom av at en sekundærkilde beskrev hva en primærkilde hadde sagt eller kom til å si, og beskrivelsen ble gjengitt som primærkildens ord.

| Sak | Sekundærkilden skrev | Primærkilden sa faktisk |
|---|---|---|
| Šeško | «set to be available for selection, Carrick has confirmed» | «*Ben is back training… getting him some minutes*» |
| Citys skader | «Maresca **will provide** injury updates on the likes of Doku and Nunes» | «kun Doku ute, 2–3 uker, Nunes tilbake» |
| Mbeumos posisjon | «Cunha deputises centrally, **meaning** Mbeumo moves out to the right» | Carrick ble ikke spurt og sa ingenting |

**Regelen:** før en påstand om hva en trener har sagt føres inn i en fil eller en anbefaling, skal den finnes som **sitat**, ikke som referat. Merk særlig futurum — «*will provide*», «*is set to*», «*is expected to*» — som er varsel om et spørsmål, ikke svar på det.

**Praktisk konsekvens:** klubbens egen nettside og BBCs liveblogg gjengir ordrett. Aggregatorer gjør det ikke. Gå til de to første.

### Verktøybegrensninger — verifisert 20.–21. august

| Verktøy | Begrensning |
|---|---|
| `web_fetch` mot FFScouts liveblogg | Serverte **hurtiglagret versjon** som sto på «Coming soon…» mens søkeindeksen viste oppdatert innhold to timer gammelt. Innholdet måtte hentes via søkefragmenter |
| `web_fetch` mot `bbc.com` | **Blokkert** (SITE_BLOCKED). `feeds.bbci.co.uk` fungerer, men URL-en må først komme fra et søkeresultat |
| BBCs liveblogg | Paginert. Én henting gir **én av sju sider**, nyeste først. En pressekonferanse fra kl. 13:00 ligger seks sider bakover |
| `web_fetch` generelt | Avviser URL-er som ikke har stått i et tidligere søke- eller hentingsresultat, selv om de sto som lenke i en hentet side |
| `web_fetch` mot bildebaserte oppstillingsgrafikker (FFScout predicted XI) | Leverer ofte kun rundtekst, ikke spillernavnene i selve grafikken. Posisjonsdetaljer må da bekreftes fra en tekstbasert kilde i tillegg |
| **`web_fetch` mot `event/{n}/live/` og `bootstrap-static`** | **Kutter etter ca. 120 000 tegn.** `live` gir kun element-ID 1–167; `bootstrap-static` gir `events`, `teams`, `element_types` og deretter kun de ~30 første spillerne. Spillere med høyere ID må hentes en annen vei. `text_content_token_limit` har ingen virkning — kuttet er fast |
| **`element-summary/{id}/`** | ~~**Avvises av `web_fetch`** med PERMISSIONS_ERROR, fordi den konkrete URL-en ikke har stått i et tidligere søkeresultat. Malen i dokumentasjonen teller ikke~~ ✅ **Endret 17.10.:** WebFetch hentet `element-summary/{id}/` for 426, 427, 12, 399 og 40 på første forsøk, uten forutgående søk. Summene stemte med `players.csv`. Raden fra august er ikke lenger grunnlag for å la være å prøve |
| **`fantasy.premierleague.com` fra `bash`** | **Blokkert på vertsnivå** (HTTP 403, `x-deny-reason: host_not_allowed`). ⚠️ **Løst 3. september:** gå ikke via `web_fetch` lenger — bruk snapshot-repoet, som gir samme data uten kutt og uten 403. `curl -s https://raw.githubusercontent.com/steinim/fpl-data/main/data/{fil}` |
| **`api.github.com` fra `bash`** | Uautentiserte kall treffer ratebegrensning raskt. For å liste filer i repoet: hent `https://github.com/steinim/fpl-data/tree/main/data/{katalog}` og `grep` ut `"path":"..."` fra HTML-en i stedet |
| **LiveFPL Price Predictor, lagret som .mht** | Parses med `email.message_from_bytes`; sidas HTML ligger i den største `text/html`-delen. **Kun «Risers»-fanen lagres** — fallerlista er klientrendret og følger ikke med. Sida har **ingen tidsstempel**, så alderen på tallene må oppgis av den som lagret den |
| ID → navn-oppslag | `raw.githubusercontent.com/vaastav/Fantasy-Premier-League/master/data/2026-27/player_idlist.csv` er tilgjengelig fra `bash` og gir hele ID-listen. **`players_raw.csv` i samme repo er et førsesongsnapshot** — priser og eierandeler der er utdaterte, kun ID, navn, klubb og posisjon kan brukes |

**Konsekvens:** når brukeren limer inn et transkript, er det som regel raskere og mer pålitelig enn noe Claude kan hente selv. Be om det tidlig i stedet for å bruke ti søk på å rekonstruere det.

### Tidligere feillogg

| Feil | Hva skjedde | Regelen som fulgte |
|---|---|---|
| **Årsaksregelen anvendt på én side av byttet** | Generalprøven mot Milan ble lest som bevis mot Mbeumo: Cunha startet på nieren, Mbeumo kom inn for ham. Årsaken sto i samme referat — Mbeumo hadde startet to ganger den uken, Cunha gjorde sin første oppkjøringsstart etter fem VM-kamper og sykdom. Byttet ville erstattet full oppkjøring med sen VM-returnerende, i strid med VM-regelen over. | **Sjekk årsaken for begge spillerne i et bytte, ikke bare den du eier.** Og les referatets forklaring, ikke bare XI-en i det. |
| **Hedget sekundærkilde ført som åpen risiko** | `01` førte Dúbravkas toerrolle som «betinget, ikke bekreftet» fordi Scout skrev at Vicarios avgang *kunne* gi ham plassen. Vicario var utlånt til Juventus, og Dúbravka var signert i juni eksplisitt som Kinskys reserve. Det ble anbefalt et unødvendig bytte på dette grunnlaget. | **Slå opp primærkilden før et *could* føres som usikkerhet.** Fravær av bevis er ikke bevis på usikkerhet. |
| **Fikstursargument i strid med egen tabell** | `01` begrunnet Egan → Diop delvis med «Ipswich har tre realistiske clean sheet-kamper, Hull har én». `02` gir begge 2,46 i GW1–5. Konklusjonen var riktig; det ene av to argumenter for den var det ikke. | **Kryssjekk fikstursutsagn mot vanskelighetstabellen i `02` før de skrives.** Tredje gang samme mønster: riktig konklusjon, feil begrunnelse. |
| **BPS-tesen overvektet i fire dager** | `02` kalte BPS-omskrivingen «den viktigste enkeltendringen for laguttak» og hevdet at den rammer holdende midtbanespillere. Endringen treffer kun C, B og I — ikke takler, ikke ballerobringer. Den fjernede taklet-straffen sto ikke i filen i det hele tatt. Overvektingen drev en bekymring for forsvarsstrukturen som ikke var berettiget, og skrev inn et keeperbytte i GW16 som peker motsatt vei av mekanikken. | **En tese som styrer laguttak skal verifiseres mot primærkilden med samme grundighet som en pris.** Se regelen om spillets regler øverst i filen — den gjelder også regelendringer man selv har tolket. |
| **Ubegrensede bytter oversett** | Hele førsesongen ble rådgitt som om troppen kostet ett frikjøp per endring. Konkret utslag: Egan-byttet ble rangert *under* Mbeumo-byttet «fordi du bare har ett frikjøp», og forsvarssvakheten ble utsatt til GW16-wildcardet. Ingen av delene er sanne før 21. august 19:30. Brukeren måtte selv korrigere. | **Slå opp spillets regler før du anvender dem.** Punkt 0 i sjekklisten. En feil om rammebetingelsene forplanter seg til hver eneste anbefaling og blir aldri motsagt av en kamp — den blir bare stående. |
| **Dokumentrettelse utsatt** | Da feilen var kjent, ble det foreslått å vente med å oppdatere `01` «for å slippe å skrive den om to ganger». `01` inneholdt da en konklusjon som var kjent gal. | **En kjent feil i kontekstfilene rettes samme time den oppdages.** Churn er billigere enn en gal fil som blir lest som fasit i neste runde. |
| **£0,1m avfeid som ubetydelig** | Prisfallsrisiko på en £4,0m-spiller ble avvist med «£0,1m av £100,0m». Feil målestokk. Med £0,0m i banken avgjør £0,1m om et sidebytte i det hele tatt lar seg gjennomføre — Mbeumo↔Cunha til £8,0m er blokkert av enhver ugunstig bevegelse på £0,1m. Brukeren måtte korrigere. | **Mål prisrisiko i blokkerte bytter, ikke i prosent av lagverdi.** Konklusjonen (Egan → Diop) var riktig, men begrunnelsen var gal — samme feiltype som Diop-oppføringen lenger ned. |
| **Egan lest som bekreftet** | Han startet generalprøven mot Nice 15. august, og det ble lest som at han har plassen. Mendy — klubbrekord £21m, 11,37 DefCon per 90 i La Liga, samme side av midtstopperparet — hadde signert 12. august og satt på benken. | Årsaksregelen. Sjekk signeringsdatoene til konkurrentene før du leser en start som bekreftelse. |
| Coventry-forsvarere anbefalt | Valgt på at de var sikre startere, uten å se kampprogrammet. Coventry har ligaens dårligste åpning. | Sjekk alltid kampene, ikke bare spilleren. |
| Igor Jesus kjøpt | Valgt på fire treningskampmål mot League Two- og Championship-motstand. Faktisk fasit: 2 ligamål på 23 kamper, 18 % skudd på mål. | Treningskampmål er aldri bevis. Slå opp ligastatistikken. |
| Rice kjøpt | Valgt på 35 starter forrige sesong. Overså at han var sen VM-returnerende med skadehistorikk og null oppkjøring. | Startfrekvens i fjor sier ingenting om tilgjengelighet nå. |
| «United hardner etter GW8» | Gjentatt fra en sekundærkilde. Den faktiske listen viser vekslende program uten sammenhengende dårlig periode. | Ikke gjenta fikstursvurderinger uten å se listen. |
| Forsvaret uthulet gradvis | Fire enkeltbytter, hvert forsvarlig isolert, flyttet topplagseksponeringen fra £13,5m til £5,5m uten at noen bestemte det. | Anti-drift-sjekken i punkt 6 over. |
| Guimarães kalt uthvilt | Antatt fordi Brasil ikke nådde finalehelgen. Han startet alle fem VM-kampene. | Sjekk kamper spilt, ikke bare hvor langt laget kom. |
| Opplastet fikstur-CSV | En CSV med korrekt kalenderstruktur, men fabrikkerte kamper. Null av ti GW1-kamper stemte. | Kryssjekk alltid nye datasett mot minst tre kjente ankere før bruk. |
| Calafiori flagget gult | Han satt på benken mot Como 12. august, og det ble lest som skadesignal. | Én benking i nest siste oppkjøringskamp er rotasjon, ikke signal. Vent på generalprøven. |
| Trenerlisten ufullstendig | `02` listet fem trenerbytter. Ipswich, Chelsea og Bournemouth manglet. | Gå gjennom alle 20 klubber systematisk. |
| Trafford ført som Man City-keeper | Prislisten i `01` hadde ham som MCI £5,0m. Han gikk til Leeds for rundt £40m og er førstekeeper. Prisen var riktig, klubben var feil. | Klubbtilhørighet i prislisten må verifiseres like nøye som prisen. |
| CSV lest som kampdatoer | Alle GW1-kamper står 21. august i datasettet. Faktiske avspark: 21.–23. august. | CSV-en er på rundenivå. Ikke bruk den til chip-timing. |
| Diop-avvisningen ble stående på feil grunnlag | Avvist på «uavklart startplass». Han startet som midtstopper i begge Ipswich' siste oppkjøringskamper. | Oppdater begrunnelsen når faktagrunnlaget endrer seg, selv når konklusjonen holder. En riktig konklusjon med feil begrunnelse smitter over på neste beslutning. |
| Feil Sangare slått opp | Claude søkte opp Ibrahim Sangaré i Forest. Det var Mamadou Sangare, Brentford, £5,5m. | Etternavn er ikke identifikasjon. Verifiser fornavn, pris *og* klubb. |
| Formasjonen antatt, ikke telt | Claude antok 3-4-3 og kalte Scout-elleveren umulig. Laget går opp i 3-5-2. | Tell posisjonene i troppen før du hevder at en oppstilling ikke går opp. |
| VM-flagget trukket for langt på Groß | Presentert som at han «bryter VM-regelen». Han hadde oppkjøringsminutter og hadde overtatt Brightons straffer. | VM-status er et *filter*, ikke en dom. |

## Hva oppkjøringen kan og ikke kan brukes til

**Kan:** hvem som spiller, hvor mange minutter, i hvilken posisjon, hvem som er tilbake fra skade eller VM, hvem som tar corner og frispark, hvilken formasjon en ny manager bruker.

**Kan ikke:** vurdere form. Motstandsnivået spenner fra League Two til Barcelona, laguttakene er treningsdoser, og flere klubber kjører to lag samtidig.

**Splittet tropp er et signal:** klubber som legger to kamper på samme dag har to treningsgrupper. Eksempler denne sommeren: Spurs (Hoffenheim 15. og 16. august), Liverpool (Como to ganger 16. august), Ipswich (Oxford og Wycombe samme dag 1. august).

## Status per 21. august — GW1-deadline 19:30

**Alle punkter merket «må avgjøres før fredag» er nå enten gjennomført eller falt bort.**

| Punkt | Utfall |
|---|---|
| Full gjennomgang av troppen | **Gjennomført to ganger.** 19. august (fire endringer) og 21. august (enumerering av £0,5m, se `01`) |
| Bank | **£0,0m.** Brukt på Dúbravka → Verbruggen. Salgsprisregelen gjelder nå fullt ut: sidebytter er blokkert fra GW1 |
| Toerkeeperslottet | **Løst 21. august.** Dúbravka £4,0m → Verbruggen £4,5m. Bench Boost avblokkert |
| Keeper i GW1-XI | **Verbruggen.** Se `01` |
| Forsvarsstrukturen | Lukket som bevisst valg. £14,5m av £32,0m = 45,3 % |
| Mbeumos posisjon | **Avklart som irrelevant**, ikke lukket. Se `01` |
| Torsdagens pressekonferanser | Gjennomgått. Ingen endret en beslutning; tre endret en begrunnelse (Timber, Calafiori, Šeško) |
| Fredagens pressekonferanser | ⚠️ **Ikke lest.** O'Neil, De Zerbi og Maresca gikk 13:30 UK; ingen referater hadde landet da denne filen ble skrevet. Gjelder Davis, Diop, Kinsky og **Haaland** |
| Maguire og Semenyo | **Vurdert og avvist 21. august kveld.** Se `01` |
| Bench Boost i GW1 | **Avvist — men på riktig grunnlag etter rettelsen over.** Chip spares til etter GW16-wildcarden |

### Åpne punkter etter deadline

| Punkt | Frist | Hva som avgjør det |
|---|---|---|
| **Tzolis' plass** | ~~GW1~~ → GW2–3 | **GW1 avgjort:** startet mot Coventry, bekreftet fra kamptroppen. Det blinde slottet leverte. Gakpo £7,0m står fortsatt som førstevalg hvis han ryker senere |
| **Calafiori/Hincapié** | ~~GW1~~ → GW2–3 | **GW1 avgjort:** Calafiori startet, Hincapié på benken. Parformuleringen ga ikke utslag i første uttak |
| **Šeško tar nieren?** | GW3–5 | Avgjør om Mbeumo er permanent kantspiller. Ikke et salgssignal i seg selv |
| **Citys tilførsel** | Løpende | Seks avganger/skader på fjorten dager. Berører Haaland direkte og GW13-planen for O'Reilly |
| Slaters og Davis' plass | 1. september 23:00 BST | Vinduet stenger **etter** GW2-deadline. Opprykkslagene bygger fortsatt tropp |
| **Konsa** | — | **Lukket 21. august.** Arsenal kjøpte ham fra Villa (£51m + £4m, Sky Sports/ESPN/Just Arsenal). Ikke spilleberettiget GW1 — rakk ikke registreringsfristen torsdag. Se `01` og `02`. |
| Full gjennomgang av prislisten | Etter 1. september | Trafford-feilen viser at klubbkolonnen drifter under vinduet. **Cherki (MCI) mangler.** Meslier (ARS) £5,0m lagt inn i `01` 22. august |
| BPS-tesen — holder den? | Etter GW5 | **Mekanikken er nå verifisert mot regelsiden, ikke bare mot artikler** (se `05`). Keeperdelen er korrigert: netto per skuddredning er uendret. Det som gjenstår er faktisk bonusfordeling. Avgjør GW16-keepervalget, som nå gjelder Verbruggen/Kinsky → Raya |
| **2025/26-BPS som sammenligningsgrunnlag** | Før GW16 | `05` gir 2026/27-tabellen komplett. Fjorårets tabell er kun delvis verifisert (straffemål 12, takling 2, redning på strek 9, posisjonsbaserte mål 24/18/12 — alle uendret). **Ballerobringsverdien for 2025/26 mangler.** Uten den kan «urørt» ikke hevdes om den halve |
| **Manglende rader i `02`s vanskelighetstabell** | Før GW6 | Brighton, Brentford, Aston Villa, Sunderland, Newcastle, Coventry, Everton, Fulham, Palace og Bournemouth mangler. **Verbruggen ble kjøpt uten et beregnet fikstursstall for Brighton.** Roefs og Thiaw ble ført som «uvurdert», ikke avvist, av samme grunn |

⚠️ **Den siste raden er den viktigste.** `02`-tabellen dekker ti av tjue klubber, og halve troppens beslutningsgrunnlag hviler på tall som ikke finnes for motparten. Beregn de ti resterende fra `fixtures2627.csv` før GW6, med samme metode som de eksisterende.

## Referanseoppstillinger

**Arsenal 3–0 Coventry, 21. august 2026, Emirates. GW1.**
Arsenal: Raya; White, Mosquera, Gabriel, Calafiori; Ødegaard, Rice, Lewis-Skelly; Saka, Havertz, Tzolis. Benk brukt: Nwaneri, Dowman, Hincapié, Zubimendi.
Coventry: Rushworth; **Van Ewijk**, B.Thomas, Amenda, DaSilva; Onyeka, Yirenkyi, Grimes; Thomas-Asante, Simms, Tchaouna.
Mål 15', 23', 49'. Coventry hadde **ett skudd på mål** i hele kampen. Arsenals bakre firer er identisk med Community Shield — Mosquera holder plassen så lenge Saliba er ute og Konsa ikke er integrert.

⚠️ **Datapunkt til BPS-etterprøvingen etter GW5:** Raya endte på 6 poeng med **én redning** — nøyaktig profilen `02` beskriver som taperen av keeperomskrivingen (toppklubbkeeper, få redninger, verdien i clean sheet). Ett datapunkt beviser ingenting. Før det inn i GW5-gjennomgangen.

**Community Shield 16. august, Principality Stadium, Arsenal 3–0 Man City.**
Arsenal (4-3-3): Raya; White, Mosquera, Gabriel, Calafiori; Ødegaard, Guimarães, Lewis-Skelly; Madueke, Havertz, Tzolis.
Man City (4-3-3): Donnarumma; Khusanov, Dias, Gvardiol, O'Reilly; Kovacic, E.Anderson, Semenyo; Foden, Haaland, Doku.

**Hull City v Nice, 15. august, MKM Stadium, 0–0.**
Hull (4-2-3-1): Tzolakis; Giles, Egan, Ajayi, Coyle; Crooks, Slater; Stroud, Dahl, Belloumi; McBurnie.
Benk inkluderte Mendy, Herrington, McNair, Targett, Dowell, McCarthy.

**Coventry v Monaco, 15. august.**
Coventry XI: Rushworth, van Ewijk, Thomas, Amenda, Dasilva, Onyeka, Grimes, Yirenkyi, Tchaouna, Simms, Thomas-Asante. Lampard gjorde bare to bytter — førstelagspreg.

## GW1-referanseoppstillinger og datapunkter — ført inn 25. august

**Hull City 2–0 Man Utd, 22. august, MKM Stadium.**
Hull: Tzolakis; Mendy, Egan, Ajayi, Coyle, Stroud; Crooks, Slater, Giles; Belloumi, McBurnie. Innbyttere brukt: Herrington, Hjerto-Dahl, Drameh, Gourna-Douath (alle inn 64' eller senere).
Man Utd: Lammens; Mazraoui, Maguire, Heaven, Shaw; Andrey Santos, Tielemans; Mbeumo, Fernandes, Dorgu; Cunha. Innbyttere brukt: Lacey, Mainoo, Yoro, Sesko, **Rashford (inn i pausen)**.
Mål: Ajayi 17', Mendy 38' (**assist Slater**, frispark). ⚠️ **Hvem som gikk av for Rashford er ikke funnet i noen kilde.** Ikke ført som kjent.

**Man City 2–1 Bournemouth, 23. august, Etihad.**
City (mancity.com, nivå 1): Donnarumma; Khusanov, Dias (K), Guehi, Gvardiol, Lewis, Anderson, O'Reilly, Semenyo, Foden, Haaland.
Bytter: Nunes for Rico Lewis 56', **Cherki for O'Reilly 63'**, Kovacic for E.Anderson (skade etter sammenstøt), én bytte 82'.
Mål: Tavernier 26' (BOU), **Guehi 84'** (assist Cherki), **Gvardiol 90'** (assist Cherki). Haaland hadde skudd på mål 75' — **derfor over 60 minutter**, som er det eneste minuttbeviset vi har for ham.

⚠️ **Uavklart: O'Reillys posisjon.** mancity.com lister elleveren uten posisjoner. FotMob fører 4-2-3-1 med Rico Lewis høyreback, Gvardiol venstreback og O'Reilly i treeren bak spissen — **nivå 5**. Sportradar klassifiserer ham som forsvarer, men det er FPL-posisjon, ikke banerolle. Én liveblogg skrev «you'd also have to assume Nico O'Reilly will be in midfield» — **hedget, ikke bevis** (se regelen om parafrase mot sitat). **Dette er ikke avklart, og GW13-planen i `02` kan ikke bygges om på det.** Krever bekreftelse fra mancity.com eller et fulltekstreferat.

### Keeper-BPS — første datapunkt til etterprøvingen etter GW5

Alle tall fra `fixtures`-endepunktet. Poengsummene er regnet mot `05` der de ikke er hentet direkte.

| Keeper | Redninger | Clean sheet | BPS | Bonus | Poeng |
|---|---|---|---|---|---|
| Tzolakis (HUL) | 5 | ✓ | **41** | 3 | 10 |
| Kelleher (BRE) | 4 | ✓ | 34 | 0 | **7** (API-verifisert) |
| Trafford (LEE) | 3 | ✓ | 28 | 2 | 9 |
| Verbruggen (BHA) | **0** | ✓ | 25 | 0 | **6** (API-verifisert) |
| Raya (ARS) | 1 | ✓ | 24 | 0 | **6** (API-verifisert) |
| Kinsky (TOT) | **5** | ✗ (3 baklengs) | 15 | 0 | 2 |

**Hva raden Kinsky gjør med tesen:** `02` hevder at BPS-omskrivingen favoriserer travle keepere i midt- og bunnlag. Kinsky leverte akkurat den profilen — fem redninger bak et nybygget forsvar — og fikk 15 BPS. Verbruggen med **null** redninger fikk 25. Clean sheet dominerer fortsatt; redninger er en modifikator oppå den, ikke en erstatning for den. Retningen i tesen (travle keepere henter mer enn før) kan fortsatt stemme, men **den slår ikke ut uten clean sheet.** Ett datapunkt. Føres videre til GW5-gjennomgangen.

### DefCon — første datapunkt

**Null av de femten i troppen nådde terskelen** (forsvarere 10, midtbane/spiss 12). Høyeste: Davis 7, N.Williams 6, B.Fernandes 6, Tzolis 6.

Til sammenligning i samme runde: Egan (HUL) 21, Acheampong (CHE) 15, Mendy (HUL) 13, Janelt (BRE) 13, Ajer (BRE) 10 — alle over terskel. Rundens høyestscorende spiller var **De Cuyper (BHA, DEF, £4,5m) med 17 poeng** (mål, assist, clean sheet, 2 bonus, 46 BPS) — men **DefCon-tallet hans var 4**. Han passer profilen tesen peker mot og hentet null poeng gjennom mekanismen tesen påberoper seg.

**Merk:** at De Cuyper var rundens beste er hentet fra `top_element` i `events`-blokken og er derfor **ikke verifisert** — se regelen om aggregatfelt. De 17 poengene hans er derimot hentet fra elementnivået og står.

## Verifisert 28. august: Gibbs-White-skadeflagget løst — presser slår appens prosentflagg

FPL-appen viste 25. august «Knee injury – 75 % chance of playing» for Gibbs-White (nivå 5, modellert av FPL selv, ikke en klubbkilde). Glasner bekreftet 28. august i offisiell pressekonferanse foran Liverpool-kampen (nottinghamforest.co.uk, nivå 1): «Morgan is available and Ryan Yates is available, which is good news.» Spiller.

Samtidig kom informasjon som ikke fantes 25. august: **Ibrahim Sangaré ute** — mindre leggskade fra onsdagens trening (skjedde etter at 75 %-flagget ble avlest, kan derfor ikke ha vært priset inn i det). **Ryan Yates tilgjengelig for første gang denne sesongen.** Savona **ikke nevnt** i sitatet — fravær av opplysning er ikke bekreftet tilgjengelighet, og føres ikke som det.

**Regelen som fulgte:** FPLs prosentflagg er en modellert sannsynlighet på avlesningstidspunktet, ikke en prognose fram til kampdag. Et 70–90 %-flagg lest flere dager før kamp skal ikke behandles som avgjort — hverken i positiv eller negativ retning — før en fersk offisiell kilde (klubbside, pressekonferanse nær kampen) foreligger. Jo lenger tid mellom avlesning og kamp, desto svakere er flagget som bevis.

Lukket i `01-strategi-og-tropp.md`, raden «Gibbs-White skadeflagget» i tabellen «Åpne risikoer inn i GW1». **Følgeeffekt ikke lukket:** GW2-benkbegrunnelsen for Slater i samme fil hviler delvis på dette flagget og er markert for revurdering, ikke revurdert i denne økten.
