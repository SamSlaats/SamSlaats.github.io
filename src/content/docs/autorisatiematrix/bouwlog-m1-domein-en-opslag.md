---
title: 'Bouwlog M1: domein en opslag'
description: Het rechtenmodel test-first, opslag met EF Core en SQLite, en een onveranderlijk auditlog.
sidebar:
  order: 5.1
---

## Doel

De eigen logica van de app: een model van rollen, rechten, medewerkers en uitzonderingen,
met een berekening van de effectieve rechten die test-first is gebouwd. Daarnaast opslag
in een database, en een auditlog waarin elke wijziging aan de matrix wordt vastgelegd en
dat achteraf niet meer kan worden aangepast.

:::note[Stand van zaken]
M1 is bijna af. Het model, de opslag en het auditlog zijn af (issue 5, 6 en 7). Open
staan nog de licentie en branch protection
([#39](https://github.com/SamSlaats/autorisatiematrix/issues/39)) en een rol zonder naam
die niet wordt geweigerd
([#43](https://github.com/SamSlaats/autorisatiematrix/issues/43)). Tussendoor faalde de
build door een lek in een pakket; dat staat bij [storingen](/autorisatiematrix/storingen/).
:::

## Wat ik gebouwd heb

**Het model (issue 5)**

| Klasse | Wat het is |
|---|---|
| `Recht` | Een beveiligingsgroep, aangeduid met zijn naam |
| `Rol` | Een functie met een vaste set rechten |
| `Uitzondering` | Een extra recht voor één medewerker, met een verplichte reden, eigenaar en vervaldatum |
| `Medewerker` | Iemand met rollen en uitzonderingen |
| `EffectieveRechten` | Berekent de rechten van een medewerker: alle rechten uit zijn rollen, plus zijn uitzonderingen die nog niet verlopen zijn |

Een uitzondering die vandaag verloopt, telt vandaag al niet meer mee. De datum van vandaag
wordt meegegeven aan de berekening, zodat een test met een vaste datum kan werken.

**Opslag (issue 6)**

EF Core met SQLite. De configuratie staat in Infrastructure, in een klasse per tabel
(`IEntityTypeConfiguration`). Het domein weet niets van de database: de enige concessies
zijn een `Id` en een private constructor voor EF Core. Integratietests slaan rollen en
medewerkers op in een SQLite-database in het geheugen, laden ze terug met een nieuwe
context, en controleren dat de effectieve rechten hetzelfde zijn.

**Het auditlog (issue 7)**

Eerst het ontwerp van een regel, uitgaande van de vragen die een auditor stelt. Daarvoor
heb ik een tabel ingevuld met per veld het type, of het verplicht is, en welke vraag het
beantwoordt. De keuzes staan in [beslissing 12](/autorisatiematrix/beslissingen/).

Daarna, in het domein:

- Twee enums: `SoortWijziging` (rol aangemaakt, medewerker aangemaakt, rol toegewezen,
  uitzondering toegevoegd) en `OnderwerpSoort` (rol of medewerker). Boven elke enum staat
  in commentaar dat de namen nooit hernoemd mogen worden, omdat ze als tekst worden
  opgeslagen.
- De klasse `AuditRegel`, met alleen eigenschappen om te lezen. Het `Id` heeft een
  `private set`: de database deelt het nummer uit, niet de klasse.
- Een publieke constructor die ongeldige invoer weigert, en een private constructor
  zonder controles voor EF Core. Waarom die twee, staat in
  [beslissing 13](/autorisatiematrix/beslissingen/).

En in Infrastructure: een configuratie met het nummer uit de database
(`ValueGeneratedOnAdd`), de enums als tekst (`HasConversion<string>()`), maximale lengtes
voor namen en de reden, en geen maximale lengte voor de toestand voor en na, omdat een rol
met veel rechten een lange tekst geeft.

Daarna de migratie `AuditRegels`. Die maakt de tabel aan met alle kolommen als `TEXT`,
behalve het nummer: SQLite kent maar een paar opslagtypen, dus ook tijdstippen, ID's en
enums worden tekst. SQLite controleert de maximale lengte niet (zie beslissing 11). Het
nummer krijgt `Autoincrement`, zodat een nummer nooit opnieuw wordt uitgedeeld.

Daarna het onveranderlijk maken, test-first. Eerst drie integratietests, één per manier
om een regel weg te krijgen of te veranderen:

| Test | Route | Verwachte fout |
|---|---|---|
| `AuditRegel_Verwijderen_WordtGeweigerd` | `Remove` en `SaveChanges`, via de change tracker | `DbUpdateException`: EF verpakt de fout van de database |
| `AuditRegel_Bijwerken_WordtGeweigerd` | `ExecuteUpdate`, directe SQL | `SqliteException`: er komt geen `SaveChanges` aan te pas |
| `AuditRegel_DirectVerwijderen_WordtGeweigerd` | `ExecuteDelete`, directe SQL | `SqliteException` |

Elke test controleert daarna in een nieuwe context dat de regel er nog is en niet
veranderd is. Een fout alleen bewijst dat er iets misging, niet dat de regel nog bestaat.

Daarna de migratie `AuditRegelsOnveranderlijk`. EF Core kent geen triggers, dus de
migratie bevat losse SQL voor SQLite: een `BEFORE DELETE`- en een `BEFORE UPDATE`-trigger
die de opdracht afbreken met `RAISE(ABORT, ...)`. `Down` verwijdert beide triggers weer.
Het maakt dan niet uit langs welke weg iemand het probeert: de database weigert.

Tot slot de constructor voor EF Core. Een vierde test voegt met losse SQL een regel met een
lege reden in, buiten de constructor om, en leest hem terug. Die test liet zien dat EF Core
de verkeerde constructor gebruikte (zie hieronder). Nu heeft de private constructor geen
parameters, en staan de verplichte teksten daarin op `null!`, omdat EF Core ze pas na het
bouwen invult.

Daarna de vraag *wie* een wijziging deed. Alleen Web weet van inloggen en claims, maar de
code die straks een auditregel maakt, hoort in Application, en Application mag Web niet
kennen. Daarom staat in Application de interface `IHuidigeGebruiker`: een belofte "ik kan
je vertellen wie er is ingelogd". Web komt die belofte na. Waarom die interface
asynchroon is, staat in [beslissing 15](/autorisatiematrix/beslissingen/).

| Klasse | Laag | Wat het doet |
|---|---|---|
| `IHuidigeGebruiker` en het record `Gebruiker` | Application | De belofte: `HaalOpAsync()` geeft een `Gebruiker` met `Id` en `Naam` |
| `AuditRegelMaker` | Application | Krijgt een `IHuidigeGebruiker` mee in zijn constructor (constructor injection). `MaakAsync` vult zelf het tijdstip (nu, in UTC) en `DoorId`/`DoorNaam` in; de aanroeper geeft de andere zeven velden mee |
| `IngelogdeGebruiker` | Web | Haalt via de `AuthenticationStateProvider` van Blazor de ingelogde gebruiker op, en uit diens claims het object-ID en de naam. Zonder een van beide stopt hij met een duidelijke fout, in plaats van een auditregel met lege gegevens te laten maken |
| `NepGebruiker` | Tests | Dezelfde belofte met vaste waarden, zodat de test niet hoeft in te loggen |

In `Program.cs` staat de koppeling: `AddScoped<IHuidigeGebruiker, IngelogdeGebruiker>()`.
`AddScoped` geeft elke verbonden gebruiker zijn eigen exemplaar, zodat de ene beheerder
nooit de naam van een andere krijgt.

Tot slot een refactor: de opzet van de testdatabase stond in acht integratietests.
`TestDatabase` doet het nu op één plek, en `NieuweContext()` geeft steeds een nieuwe context
op dezelfde database.

Wat bewust nog niet kan: "elke matrixwijziging levert een auditregel op". Er is nog geen
plek waar de matrix gewijzigd wordt; dat komt in M3. De issues daarvoor
([#11](https://github.com/SamSlaats/autorisatiematrix/issues/11),
[#12](https://github.com/SamSlaats/autorisatiematrix/issues/12)) eisen dat elke wijziging
via `AuditRegelMaker` gaat.

Bij het teruglezen bleek ook dat `Medewerker` hetzelfde constructorprobleem had als
`AuditRegel`. Dat is in een eigen issue opgelost
([#42](https://github.com/SamSlaats/autorisatiematrix/issues/42)), met dezelfde soort test;
bij `Uitzondering` toonde die test aan dat EF Core al de goede constructor gebruikte.

## Bewijs

| Wat | Hoe aangetoond |
|---|---|
| Een lege reden wordt geweigerd | Eerst de test, zonder controle in de constructor: `should throw System.ArgumentException but did not`. Na het toevoegen van de controle: 15 van 15 geslaagd |
| Een geldige regel wordt geaccepteerd | Een test met `Should.NotThrow`. Die faalde eerst, en wees zo fouten in de constructor aan (zie hieronder). Daarna 16 van 16 |
| Alleen tijdstippen in UTC | Eerst de test met een lokale tijd: `but did not`. Na de controle op `tijdstip.Kind`: 17 van 17 |
| Elke andere controle werkt | Acht tests, één per controle. Alle acht controles tijdelijk uitgezet: precies die acht tests rood, 17 groen. Controles teruggezet: 25 van 25 |
| De private constructor verandert niets | `dotnet build` geslaagd, daarna `dotnet test`: 25 van 25 |
| Configuratie en `DbSet` | `dotnet build` geslaagd. Pas `dotnet test` liet zien dat de configuratie nog niet compleet was (zie hieronder) |
| Zonder migratie weigert de database | Na het aanvullen van de configuratie: de twee integratietests rood met `PendingModelChangesWarning`. `Migrate()` weigert als het model is veranderd zonder migratie |
| Migratie en configuratie samen | Na de migratie `AuditRegels`: 25 tests geslaagd, 23 unittests en 2 integratietests, hetzelfde aantal als in de code |
| Verwijderen wordt geweigerd | Zonder trigger: `should throw DbUpdateException but did not`. Na de trigger: 26 van 26 |
| Bijwerken wordt geweigerd | Zonder trigger: `should throw SqliteException but did not` op regel 77. Na de tweede trigger: 27 van 27 |
| Ook `ExecuteDelete` wordt geweigerd | Meteen groen, 28 van 28. Daarom de verwijdertrigger tijdelijk uitgezet: precies de twee verwijdertests rood, de bijwerktest groen. Trigger teruggezet: 28 van 28 |
| Teruglezen zonder controles | Met de oude private constructor: `ArgumentException: Een auditregel moet een reden hebben`, uit de publieke constructor, bij het teruglezen. Na de constructor zonder parameters: 29 van 29 |
| `AuditRegelMaker` vult de gebruiker in | Eerst rood: `CS0246` (de klasse bestond niet), daarna `CS1061` (`Maak` bestond niet). Groen: 32 van 32. Elke controle gesloopt: een willekeurig ID maakt `DoorId` rood, een andere naam `DoorNaam`, en `DateTime.Now` geeft de `ArgumentException` uit de constructor van `AuditRegel` |
| Na de overstap naar async | Via `CS1061` en `CS0535` terug naar groen, 32 van 32. Een andere naam in `MaakAsync` maakt `DoorNaam` weer rood |
| De echte gebruiker uit Entra | Handmatig getest in de testtenant, met een tijdelijke knop op de startpagina: naam en ID verschenen en kwamen overeen met de ingelogde gebruiker. Daarna de pagina teruggezet met `git restore` |
| De refactor verandert niets | 32 van 32, en `new SqliteConnection` en `Migrate()` staan in `tests/` alleen nog in `TestDatabase.cs` |
| Op `main` | CI bij PR #45: `total: 32, failed: 0, succeeded: 32` |

## Wat niet in één keer werkte

**Lokale tijd als eerste keus.** Ik wilde het tijdstip eerst in lokale tijd opslaan. In de
nacht dat de klok een uur teruggaat, bestaat 02:30 twee keer, en dan kan een log niet meer
laten zien wat eerst gebeurde. Daarom UTC opslaan en lokale tijd tonen.

**Een enum als getal.** EF Core slaat een enum standaard op als getal: de eerste waarde is
0, de tweede 1. Zet je later een nieuwe waarde tussen de bestaande, dan schuiven de nummers
op, en zeggen de oude regels in het log opeens iets anders. Zonder foutmelding, en niet te
repareren. Daarom de namen als tekst.

**Type en naam door elkaar.** In de constructor en in de tests heb ik namen van
eigenschappen als type gebruikt, zoals `new OnderwerpNaam("Planner")`, terwijl het gewoon
een `string` is. `new` is alleen voor klassen en records. Een tekst, een getal of een
enumwaarde schrijf je zo op.

**Controles op eigenschappen in plaats van parameters.** De controles staan bovenaan de
constructor, vóór het toekennen. Ik controleerde `OnderwerpId` (de eigenschap, nog leeg)
in plaats van `onderwerpId` (de parameter, met de echte waarde). Daardoor weigerde de
constructor elke regel. Samen met een omgedraaide controle bij de enums
(`Enum.IsDefined` zonder `!`) kwam dat pas aan het licht met de test voor een geldige
regel. Die test was er eerst niet, omdat ik de controles had geschreven vóór de tests.

**Een gekopieerde test die niets testte.** Bij de test voor het standaardtijdstip had ik
het geldige tijdstip uit de gekopieerde test laten staan. De test faalde dus terecht,
omdat de regel gewoon geldig was. Ook het standaardtijdstip moet in UTC staan; anders
houdt de controle op UTC hem al tegen, en bewijst de test niets over de controle op de
standaardwaarde.

**Een configuratie die de build goedkeurde.** De eigenschappen van `AuditRegel` hebben
alleen een `get`. Zulke eigenschappen neemt EF Core alleen op als ze in de configuratie
genoemd worden. Ik had alleen de eigenschappen genoemd waarvoor iets in te stellen viel,
zoals een lengte of een conversie. `Tijdstip`, `OnderwerpId`, `DoorId` en `Voor` ontbraken
daardoor. De build vond dat niet, maar de integratietests wel: EF Core kon geen
constructor vinden, omdat het die vier parameters niet aan een kolom kon koppelen
(`No suitable constructor was found for the type 'AuditRegel'`). Ook tests die niets met
het auditlog doen, faalden, omdat het hele model niet kon worden opgebouwd. Opgelost door
de vier eigenschappen toe te voegen, met `Voor` als enige niet verplicht.

**Het tijdstip kwam niet als UTC terug.** De eerste verwijdertest faalde eerst om een
andere reden: `Een auditregel moet in de UTC tijdzone zitten`, bij het teruglezen. SQLite
heeft geen datumtype en slaat het tijdstip op als tekst, waardoor EF Core bij het teruglezen
niet meer weet dat het UTC was. Opgelost met een converter op `Tijdstip`: ongewijzigd naar
de database, en bij het teruglezen `DateTime.SpecifyKind(..., DateTimeKind.Utc)`. Niet
`ToUniversalTime()`: die rekent een tijd zonder label om alsof het lokale tijd is, en
verschuift hem in Nederland een of twee uur.

**EF Core koos de publieke constructor.** Die UTC-fout liet ook zien dat EF Core bij het
teruglezen mijn publieke constructor gebruikte, met alle controles. EF Core kiest de
constructor met de minste parameters die het kan koppelen. Mijn private constructor had
er elf, één meer dan de publieke (het `Id`). Daardoor klopte beslissing 13 in de praktijk
niet. Opgelost met een private constructor zonder parameters. `Medewerker` blijkt hetzelfde
probleem te hebben; dat wordt een eigen issue
([#42](https://github.com/SamSlaats/autorisatiematrix/issues/42)).

**Een controle die te veel uitzette.** Om te zien of de test voor `ExecuteDelete` kan
falen, zette ik de verwijdertrigger tijdelijk in commentaar. Er werden drie tests rood in
plaats van twee: ook de bijwerktest. Het commentaar (`/* ... */`) liep door tot na de
tweede trigger. Pas toen precies de twee verwijdertests rood werden, was de controle
geldig.

**`null!` waar het niet past.** Bij het ophalen van de gebruiker dacht ik eerst aan `null!`,
zoals bij de constructors voor EF Core. Maar `null!` stelt alleen de compiler gerust; het
verandert niets aan wat er tijdens het draaien gebeurt. Bij EF Core is dat goed, omdat EF
Core de waarde direct daarna invult. Bij de gebruiker is de waarde er echt niet op het
moment dat je hem leest. De oplossing was een andere vorm van de interface, een methode
met `await`, en in Web `?? throw` om hard te stoppen als het token geen ID of naam heeft.

**Dezelfde foutmelding als in M0.** Bij het handmatig testen gaf Entra `AADSTS50011`, net
als in M0. Eerst draaide de app weer op het http-profiel, daarna opende ik hem via
`127.0.0.1` in plaats van `localhost`. Voor Entra zijn dat andere adressen dan het
toegestane `https://localhost:7022/signin-oidc`. Dat is een beveiliging: een token wordt
alleen teruggestuurd naar een adres dat op de lijst staat.

**Een typfout die de build had gevonden.** `ValueGenerateOnAdd` in plaats van
`ValueGeneratedOnAdd`. Eerst `dotnet build`, dan pas de code doorsturen.
