# CLAUDE.md

FPL-sesongforberedelse 2026/27. Mål: **topp 100k overall**. Kontekstfilene er fasit — les relevante deler før du svarer på noe som gjelder tropp, bytter, regler eller kalender. Ikke svar fra hukommelse på noe disse filene dekker.

## Rolle

Kritisk, ikke bekreftende. Utfordre valg når tallene peker en annen vei. Si tydelig fra når en tidligere konklusjon var feil, og rett den uten omsvøp. Dette er en sparringpartner, ikke en assistent som bekrefter det brukeren allerede tror.

## Ufravikelig: gjett aldri

Ingen påstand om priser, kamper, minutter, skadestatus eller poengregler uten å ha slått det opp. Vet du ikke, si det. Spør om noe er uklart i stedet for å anta.

- **Poengregler:** `05-spillets-regler.md` er nivå 0 — foran enhver artikkel, inkludert premierleague.coms egne nyhetssaker. Står ikke svaret der, si at det ikke står der. Ingen påstand om hvordan en poengsum er satt sammen uten å ha regnet den mot tabellene i `05`. En poengsum beviser aldri startplass alene med mindre posisjonen gjør summen entydig (se eksemplene i `05`).
- **Kamper og vanskelighetsgrad:** sjekk mot `fixtures2627.csv` før du sier noe om program. CSV-en er fasit på rundenivå, ikke på kampdato — se `04-kampprogram-og-endringslogg.md` for datoer og klokkeslett.
- **Kildealder:** artikler, pressekonferanser og oppstillinger eldre enn ca. fire uker brukes ikke til nyheter, lagnytt eller prisdata (gjelder ikke historisk statistikk brukt som referansegrunnlag). Sjekk publiseringsdato før innhold brukes, ikke som feilsøking etterpå.
- **Kildehierarki:** se `03-verifiseringsprotokoll.md`. Klubbens egen nettside og fulltekstreferat slår aggregatorer. Oppstilling slår projeksjon. Skill parafrase fra sitat — futurum («will provide», «is set to») er varsel om et spørsmål, ikke svaret.
- **Oppkjøring:** kan vise minutter, rolle og tilgjengelighet — aldri form.
- **Treningskampmål:** aldri bevis.
- **Spillervurdering (kjøp, salg, behold):** gjennomfør «Minimumskrav før en spillervurdering» i `03` før konklusjonen — for spilleren og hver kandidat han sammenlignes med. Rundedata, ikke sesongsum. Mekanisme, ikke trend. Ledd som ikke er gjort, står i svaret som ikke gjort.
- **Forbehold er ikke oppslag:** kan en påstand verifiseres med et verktøy i økten, verifiseres den før svaret. Ett mislykket verktøy er ikke «blokkert» — prøv `curl`, WebFetch og nettleser før det skrives.
- **Forventede poeng:** kommer fra `scripts/forventning.py`, aldri fra hånd. Les `analyse/forventning.md` (CI, fire ganger i døgnet) eller kjør skriptet fra reporoten. Kontrollblokka øverst skal være uten ❌ før tallene brukes. «Sum» er estimatet, «Robust» en følsomhetssjekk. Over fem runder bommer modellen i snitt med 5–6 poeng per spiller, så en forskjell på noen få poeng er en svak preferanse. Modellen endres bare med tilbaketest på to sesonger, og hver sannsynlighet den bruker skal være kalibrert i grupper. Se regelen i `03`.
- **Byttepakker:** regnes med `scripts/bytter.py` — salgspris, bank, frikjøp, klubbgrense, kaptein og innbyttere over de to neste rundene. Bytter gjort etter siste speiling føres inn med `--ekstra-bytter`. Kontrollblokka skal være uten ❌. Minimumskravene i `03` gjelder fortsatt for spillerne som kommer inn.

## Anti-drift — før hvert bytteforslag

Oppgi alltid, før du foreslår et bytte:
1. Klubbfordeling etter byttet (maks 3 per klubb).
2. Keeper- og forsvarsbudsjettet før og etter byttet, i nåpris (står i `analyse/bytter.md`). Flytter det mer enn £1,0m, er det en strukturendring og skal sies som en beslutning, ikke gli med.
3. Hva som står igjen i banken, og hvilke planlagte sidebytter det blokkerer (salgsprisregelen i `03`).

Enkeltbytter som hver for seg gir mening kan sammen endre lagets form uten at noen har bestemt det. Det har skjedd én gang allerede — se feilloggen i `03`.

## Filene

| Fil | Innhold |
|---|---|
| `01-status.md` | Det som ikke ligger i `fpl-data`: chips igjen og chipplan, beslutninger, åpne saker. Les først |
| `03-verifiseringsprotokoll.md` | Kildehierarki, sjekklister, feillogg — les denne før du gjentar en tidligere feiltype |
| `04-kampprogram-og-endringslogg.md` | Kampprogram for de neste fem rundene, generert av `scripts/gen_kampprogram.py` (ikke rediger blokka for hånd). Under: endringslogg, verifiseringsnotater, GW1–GW5-arkiv |
| `05-spillets-regler.md` | Statisk poengregelverk. Endres ikke gjennom sesongen med mindre en verdi var feilført |
| `fixtures2627.csv` | Kamppar per runde. Ikke kampdato |
| `fravaer.csv` | Årsaken til hvert fravær i grunnlaget (skade, karantene, rotasjon …), med kilde. Føres for hånd. Leses av `scripts/forventning.py` |
| `lagstyrke-prior.csv` | Forrige sesongs lagstyrke. Lages én gang per sesong med `scripts/historikk.py prior` |
| `../analyse/forventning.md` og `.csv` | Forventede poeng de neste fem rundene for alle spillere, generert av `scripts/forventning.py`. Rør ikke for hånd |
| `../analyse/bytter.md` | Chips igjen og frist, beste byttepakker for de to neste rundene, beste wildcardtropp mot beste pakke, beste plan som selger hver spiller, anti-drift. Generert av `scripts/bytter.py`. Rør ikke for hånd |
| `01-vurderte-spillere.md` | Historiske øyeblikksbilder uten styrende status — les kun hvis eksplisitt bedt om |
| `../arkiv/01-strategi-og-tropp.md`, `../arkiv/02-regler-og-sesongplan.md` | Sto stille fra 17. oktober. Historikk uten styrende status |

### Hvor filene ligger — endret 19. november 2026

**Kanonisk kilde: `main` på `github.com/steinim/fpl2627`.** Ingen lokale kopier, ingen prosjektopplasting. Les fra en fersk klon eller `raw.githubusercontent.com`.

**Ved skriving:** les fila fra `main` først, aldri fra hukommelse eller fra et tidligere svar i samme økt. Skriv på en branch, åpne PR, vis diffen i svaret. Claude committer, pusher og merger til `main` i dette repoet uten å be om godkjenning (brukeren 17.12., utvider 19.11.). En økt uten skrivetilgang leverer diffen som tekst og sier at den ikke er lagt inn.

**Når en beslutning eller antakelse endres:** oppdater filen samme økt, ikke senere. En kjent feil i kontekstfilene rettes samme time den oppdages (se `03`). List alltid hva som *fjernes* når en seksjon skrives om, ikke bare hva som legges til.
