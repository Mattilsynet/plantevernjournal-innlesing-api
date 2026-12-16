# Elektronisk journalføring av plantevernmidler

Mattilsynet skal samle inn data om bruk av plantevernmidler i landbruket i Norge. Team Planter er et eget produktteam som driver utviklingen av et system for dette. Vi nås på epost _plantevernjournal@mattilsynet.no_ hvis dere vil kontakte oss.

Mattilsynet sin tolkning er at journalføring for bruk av beiset såvare ikke er inkludert i plantevernmiddelforordningen. I EUs forslag til forenklinger i forordning (EF) nr. 1007/2009, COM(2025)1030, er det foreslått at beising av såvarer med plantevernmidler, og bruk av beiset såvare, skal regnes som bruk av plantevernmiddel. Foreløpig skal det ikke føres journal ved bruk av beiset såvare, men dette kan bli endret på sikt.

plantevernjournal-innlesing-api inneholder datamodellene som skal brukes når man sender inn data til Mattilsynet.

EU-kravet som skal implementeres er beskrevet her: https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32023R0564

Det er ikke bestemt hvor ofte data skal rapporteres til Mattilsynet, men vår anbefaling er at det sendes inn fortløpende, eller uten unødvendig opphold.

Input til rest-endepunktene vil ikke versjoneres i starten, men det vil de bli ved endringer som ikke er bakoverkompatible. Oversikt over [breaking changes](oversikt_breaking_changes.md).

Noen datafelter er frivillige til å begynne med, men kan bli obligatoriske etter hvert. Vi anbefaler at det sendes inn så komplett datasett som mulig, også frivillige felter.

Det gjøres i dag ikke noen validering av størrelsen på kartdata og behandletAreal. Det viktige er at sprøytingen er kartfestet. Journalføreren og fagsystemet har ansvar for at kartdataen peker på riktig lokasjon der det er brukt plantevernmiddel.

Link til api-dokumentasjon i dev: https://plantevernjournal-innlesing-api.plantevernjournal-dev.mattilsynet.io/swagger-ui/index.html


### Hvem kan sende inn
Det er lagt opp til en løsning hvor man kan sende inn data via en skifteleverandør, eller journalene kan sendes direkte til Mattilsynet fra en egen teknisk løsning. Det er samme framgangsmåte, uavhengig av om man er en skifteleverandør eller ønsker å sende inn direkte, bortsett fra at delen om samtykke faller bort dersom man sender inn direkte.


### Miljøer
[Det er tre ulike miljøer:](dokumentasjon/bilder/miljoeoversikt.png)

#### dev:
Brukes for testing av innsending av data, uten autentisering. Data som sendes inn er ikke tenkt som reelle data, de regnes kun som test. Dataene vil slettes med ujevne mellomrom. Miljøet er satt opp med testformål, for å se hvordan datamodellene virker og for å komme i gang så vi kan få tilbakemeldinger fra de som har sendt inn testdata.
Api-dokumentasjon: https://plantevernjournal-innlesing-api.plantevernjournal-dev.mattilsynet.io/swagger-ui/index.html

#### staging:
Brukes for testing av innsending av data, med autentisering. Staging går mot maskinporten sitt testmiljø. Dette er et testmiljø, og skal bare ha data for testformål. Dette miljøet kan brukes for å teste hele løpet, med autentisering med maskinporten, og innsending av data.
Api-dokumentasjon: https://plantevernjournal-innlesing-api.plantevernjournal-staging.mattilsynet.io/swagger-ui/index.html

Skifteleverandører må sende inn token med samtykke fra sluttbruker, så det kan verifiseres at det er på plass.

#### produksjon:
For å få tilgang i produksjon, må man ha sendt inn data på korrekt måte i stagingmiljøet, og fått det godkjent av Mattilsynet. Mattilsynet vil så gi tilgang til å sende inn data i produksjonsmiljøet. Ta kontakt på epost _plantevernjournal@mattilsynet.no_

De som har fått tilgang til produksjonsmiljøet blir publisert på Mattilsynet sin nettsider: https://www.mattilsynet.no/planter-og-dyrking/plantevernmidler/arbeid-med-ny-elektronisk-plantevernjournal

Dette miljøet går mot maskinporten sitt produksjonsmiljø, og man må ha satt opp dette på korrekt måte før man kan sende inn data.

Api-dokumentasjon: https://plantevernjournal-innlesing-api.plantevernjournal.mattilsynet.io/swagger-ui/index.html

### Maskinporten
Maskinporten skal brukes til autentisering når man sender inn data. For å starte opp med maskinporten går man via Samarbeidsportalen. På [Selvbetjening av Maskinporten via Samarbeidsportalen](https://docs.digdir.no/docs/Maskinporten/maskinporten_sjolvbetjening_web.html) [Selvbetjening som API-konsument](https://docs.digdir.no/docs/Maskinporten/maskinporten_sjolvbetjening_web.html#selvbetjening-som-api-konsument) finnes det informasjon om framgangsmåte.

For å sende inn data til digital plantevernjournal er scopet _mattilsynet:plantevern.journal.innlesing_.

**Hvis du er en skifteleverandør, skal du innhente samtykke fra sluttbruker før du sender inn data. Mer informasjon om denne flyten finnes i [Autentisering via Maskinporten med Systembruker](maskinporten.md).**

Det er eier av skiftet hvor det sprøytes som er ansvarlig for innrapportering av data, men det er lagt opp til at det også kan gjøres av entrepenør. Det er eier og sprøyter som må bli enige om hvem som sender inn til Mattilsynet. Det gjøres ikke noen validering på om sprøytinger sendes inn dobbelt.

Næremere beskrivelse av oppsett i [Miljøer](#miljøer). 

Ta kontakt på _plantevernjournal@mattilsynet.no_ hvis det er noe dere trenger hjelp med.


### Datamodeller
Det er laget tre ulike datamodeller for bruk av plantevernmidler, en for [innendørs bruk](src/main/kotlin/no/mattilsynet/plantevernjournal/api/controllers/models/InnendoersBrukDto.kt), en for [utendørs bruk](src/main/kotlin/no/mattilsynet/plantevernjournal/api/controllers/models/UtendoersBrukDto.kt) og en for bruk på [frø eller annet formeringsmateriale](src/main/kotlin/no/mattilsynet/plantevernjournal/api/controllers/models/FroeEllerFormeringsMatrialeDto.kt). En del av dataene som skal samles inn er felles, men modellene har også noen egne egenskaper som gjør at det er valgt å dele de inn, i stedet for å ha en felles datamodell.


### Rest-endepunkter
Det er laget tre ulike rest-endepunkter for å sende inn data, ett for utendørsbruk, ett for innendørsbruk og ett for sprøyting på frø og formeringsmateriale. Det er valgt tre ulike rest-endepunkter, sånn at vi kan ha en datamodell for hver type sprøyting.

Det er også tre tilsvarende endepunkter for å slette innlesinger basert på id. Dersom det er en innlesing som skal endres, så må den slettes og sendes inn på nytt. Det er ikke mulig å hente data man har sendt inn, så det må man ha oversikt over selv.

Det er innsenders ansvar at dataene som sendes inn er korrekte. Det gjøres ingen validering av om det sendes inn dubletter, og innsender må sørge for at dette ikke skjer. Det er et delete-endepunkt som skal brukes dersom data som er sendt inn er feil. Om man sender inn ny journalføring med korrekte data før den tidligere innsendingen slettes, eller om man sletter før man sender inn korrekt data, spiller ingen rolle. Begge deler fungerer.

Det finnes også rest-endepunkter for å hente ut kodeverk.

Informasjon om de [ulike rest-endepunktene](dokumentasjon/bilder/endepunkter.png) finnes i [github](src/main/kotlin/no/mattilsynet/plantevernjournal/api/controllers/PlantevernjournalInnlesingController.kt) og i [swagger](https://plantevernjournal-innlesing-api.plantevernjournal-dev.mattilsynet.io/swagger-ui/index.html).


### Kartdata
Kartdata er sentralt i bruk av digital journalføring av plantevermidler. Vi har valgt å bruke [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON). Det er EPSG:4326 som skal brukes. Det er obligatorisk å sende inn kartdata.

For sprøyting utendørs sendes kartdata inn i feltet ```behandledeOmraader```.

For sprøyting innendørs og på frø og formeringsmateriale brukes feltet ``behandlingssted``. Dersom det er vanskelig eller ikke mulig å sende inn et polygon for behanlingsstedet, så skal det minimum sendes inn et koordinat, sånn at det er mulig å kartfeste hvor sprøytingen har foregått.

Gyldige geometrityper er gitt [her](src/main/kotlin/no/mattilsynet/plantevernjournal/api/shared/kodeverk/GeometriTyper.kt).

I GeoJSON er det mulig å sende inn properties, det bruker vi ikke per i dag, men det som eventuelt sendes inn i properties blir tatt vare på.

Validering av geometri er beskrevet [her](dokumentasjon/validering_geometri.md).


### Bruksområder
Det skal angis hvilket bruksområde det blir sprøytet på. Gyldige bruksområder er angitt i [Bruksomraade.kt](src/main/kotlin/no/mattilsynet/plantevernjournal/api/shared/kodeverk/Bruksomraade.kt)
Dersom bruksområdet det skal sprøytes på ikke finnes, ta kontakt på epost _plantevernjournal@mattilsynet.no_


### BBCH/vekststadier
Det skal angis vekststadium for vekstene som sprøytes, og til det skal det brukes BBCH-skala. [Her](https://en.wikipedia.org/wiki/BBCH-scale) kan man lese litt om hva dette betyr. Vi kommer tilbake til akkurat hvordan dette skal angis.

Det vil bli obligatorisk å sende inn vekststadium på sikt, så vi anbefaler at dere sender det med så fort dere er klare til det.

Her er et eksempel på utviklingsstadier for [potet](https://potet.no/kunnskap/fagartikler/potet/potet/bbch-skala-for-potet) (fra Fagforum Potet).


### Eppokoder
_Eppo Global Database_ er en internasjonal database som samler informasjon om planter og plantesykdommer. Denne vedlikeholdes av European and Mediterranean Plant Protection Organization (EPPO). Man kan lese om databasen og hva den inneholder: https://gd.eppo.int/

I Eppodatabasen er det laget et kodeverk for klassifisering av planter, og det skal plantevernjournal-innlesing-api bruke for å angi behandlede vekster. Plantekodeverket kan man finne her: https://gd.eppo.int/taxon/1PLAK

Det finnes flere måter å hente eppokoder for planter på, dokumentasjon til rest-api'et til eppo finnes her: https://data.eppo.int/documentation/rest Det er også mulig å manuelt søke på planter på nettsiden: https://gd.eppo.int/

Det valideres om det er gyldige eppokoder som sendes inn, og det returneres feil dersom en eller flere koder ikke finnes i eppo-databasen. Kodene som sendes inn må være på _Species_ (8) eller _Genus_ (7) nivå. Det er også mulig å sende inn koden for [gressavling](https://gd.eppo.int/taxon/3GRAC) og [non-crop objects](https://gd.eppo.int/taxon/3NOCRO).Koder fra andre deler av hierarkiet vil gi feil.

Det finnes ikke eppokoder for alle plantearter, så det kan være tilfeller hvor man ikke klarer å angi eksakt hva som er sprøytet på. Da skal den nærmeste eppokoden i hierarkiet sendes inn, og så angis sort i feltet for 'sort'.


### Testdata
Det er laget filer med testdata som man kan bruke som utgangspunkt for egen testing, eller for å teste rest-endepunktene i swaggerdokumentasjonen. Eksempelfilene ligger [her](src/test/http-requests).
Dette er testfiler som vi bruker i utviklingen, så de vil oppdateres forløpende etter som datamodellene og rest-endepunktene endrer seg.
