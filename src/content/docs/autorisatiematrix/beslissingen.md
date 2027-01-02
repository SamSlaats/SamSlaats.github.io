---
title: Beslissingen
description: Keuzes over de werkwijze en opbouw van de autorisatiematrix, met de afweging erachter.
sidebar:
  order: 4
---

Elke keuze volgens hetzelfde stramien: context, opties, keuze, gevolgen.
Het sjabloon staat in `sjablonen/beslissing.md`. De functionele ontwerpkeuzes (het model,
het gedrag, Entra en AD) staan in
[docs/ontwerp.md](https://github.com/SamSlaats/autorisatiematrix/blob/main/docs/ontwerp.md)
in de repo van het project.

## 1. Ontwikkelen in WSL2, Docker pas bij het uitrollen

**Context**
Op mijn Windows-pc staat Smart App Control aan. Dat blokkeert test-DLL's die ik zelf lokaal
bouw. Het oorspronkelijke plan was om tests daarom alleen in GitHub Actions te draaien. Maar
het domein en de vergelijkingslogica bouw ik test-first (TDD), en dan wacht ik bij elke stap
een paar minuten op de pipeline. Die feedbacklus is te traag om zo te werken.

**Opties**
- *Tests alleen in GitHub Actions.* Geen extra installatie, maar elke testronde kost minuten.
- *WSL2 met Ubuntu.* Een echte Linux-omgeving naast Windows. Linux-programma's vallen niet
  onder Smart App Control, dus bouwen en testen werkt lokaal. VS Code werkt erin via de
  WSL-extensie.
- *Een dev container met Docker.* Reproduceerbaar: de hele omgeving staat als bestand in de
  repo. Maar Docker Desktop draait op Windows zelf óp WSL2, dus het is een extra laag
  bovenop dezelfde basis. Daarbij komen poortdoorsturing, HTTPS-certificaten voor
  ontwikkeling in de container en de doorverwijzing na het inloggen met Entra ID.

**Keuze**
WSL2 met Ubuntu, de .NET 10 SDK in WSL2 en VS Code met de WSL-extensie. De code staat in mijn
Linux-home (`~/repos/...`), niet op een Windows-schijf: dat is sneller, en bestanden op de
Windows-schijf vallen weer onder Windows. GitHub Actions blijft als controle dat het ook
buiten mijn pc werkt.

Docker leer ik op een plek waar het beter past: bij het uitrollen van de app in het lab
([#24](https://github.com/SamSlaats/autorisatiematrix/issues/24)). Daar gaat het om een image
bouwen en draaien, wat dichter bij systeembeheer ligt dan ontwikkelen in een container.

**Gevolgen**
Eenmalig WSL2 inrichten en Git en GitHub daarin opnieuw instellen
([#30](https://github.com/SamSlaats/autorisatiematrix/issues/30)). Daarna een snelle
testlus. De omgeving is minder reproduceerbaar dan met een dev container: een tweede
pc moet ik met de hand inrichten.

## 2. Vijf lagen in de solution

**Context**
De code moet ergens worden opgedeeld. Het hart van de app is de rechtenlogica (rollen,
uitzonderingen, de vergelijking tussen gewenst en werkelijk), en die moet te testen zijn
zonder Microsoft Graph, database of tenant. Later komt er naast Entra ID een tweede
doelsysteem bij: on-prem AD.

**Opties**
- *Vijf projecten: Domain, Application, Infrastructure, Web, Tests.* De afhankelijkheden
  lopen één kant op, naar Domain toe, en de compiler bewaakt dat. Het meeste werk en de
  meeste bestanden.
- *Drie projecten: Core, Infrastructure, Web.* Minder ceremonie, nog steeds een harde
  scheiding tussen logica en buitenwereld.
- *Eén webproject met mappen per laag.* Het eenvoudigst, maar niets houdt tegen dat de
  rechtenlogica per ongeluk de database of Graph aanroept.

**Keuze**
Vijf lagen. Het leerdoel is juist die scheiding begrijpen: waarom Domain van niets afhankelijk
is, en waarom Infrastructure naar Application wijst en niet andersom. Application beschrijft
wat de app nodig heeft (de interface `IDirectoryTarget`), Infrastructure levert het
(`EntraTarget`, later `AdTarget`).

**Gevolgen**
Voor een app van deze omvang is vijf projecten zwaar; drie zou in de praktijk vaak genoeg
zijn. Het levert wel op dat AD in fase M7 erbij kan zonder de vergelijkingslogica aan te
raken.

## 3. xUnit v3 en Shouldly, test-doubles zelf schrijven

**Context**
Er moet een testframework en een manier van controleren worden gekozen. Mijn eis: gratis.
De keuze zelf liet ik aan Claude.

**Opties**
- *Framework:* xUnit, NUnit of MSTest. Alle drie gratis en open source.
- *Asserts:* de ingebouwde asserts, Shouldly, of FluentAssertions. FluentAssertions is sinds
  versie 8 betaald voor commercieel gebruik.
- *Test-doubles:* een mocking-library (Moq, NSubstitute) of zelf een nep-implementatie
  schrijven.

**Keuze**
xUnit v3 als framework, omdat het in moderne .NET-projecten het meest gebruikt wordt.
Shouldly voor asserts die leesbaar zijn en duidelijke foutmeldingen geven. Geen
mocking-library: een `FakeDirectoryTarget` schrijf ik zelf, zodat ik zie wat een
test-double precies doet.

**Gevolgen**
Twee pakketten, allebei gratis. Een zelfgeschreven fake is meer code dan een regel met Moq,
maar er zit geen verborgen gedrag in. Componenttests voor Blazor (bUnit) zijn bewust
uitgesteld: de logica zit in Domain en Application, niet in de pagina's.

## 4. Een branch per issue, met een pull request

**Context**
Ik wil me verder verdiepen in Git. Elk issue in de repo is een stap in de leerroute.

**Opties**
- *Direct op `main` werken.* Snel, maar geen moment om te controleren voordat iets in `main`
  komt.
- *Een branch per issue, samenvoegen via een pull request.* Zo werken de meeste bedrijven
  (GitHub flow). De pipeline draait op elke pull request.

**Keuze**
Een branch per issue, genoemd naar het issue (bijvoorbeeld `1-solution-structuur`), en een
pull request met `Closes #<nummer>` zodat het issue automatisch sluit. Samenvoegen pas als
de pipeline groen is.

**Gevolgen**
Iets meer stappen per issue. Branch protection, waarmee GitHub een groene pipeline
afdwingt, is op GitHub Free niet beschikbaar voor privérepo's. Zolang de repo privé was,
hing het af van mijn eigen discipline. De repo is inmiddels openbaar, en dan kan het wel.
Sinds januari 2027 staat er een ruleset op `main`: alleen via een pull request, pas
samenvoegen als de pipeline groen is, en niemand op de lijst van uitzonderingen, ook ikzelf
niet ([#39](https://github.com/SamSlaats/autorisatiematrix/issues/39)). Een directe push
naar `main` wordt geweigerd.

## 5. De bestaande tenant van mijn Microsoft-account als testtenant

**Context**
De app leest en wijzigt groepslidmaatschappen via Microsoft Graph. Dat mag alleen in een
eigen testomgeving, nooit in een tenant van een werkgever, stagebedrijf of Illuvex. Ik had
nog geen eigen tenant, en dacht dat ik die niet met een privé-mailadres kon aanmaken.

**Opties**
- *Microsoft 365 Developer Program (E5-sandbox).* Niet beschikbaar zonder Visual
  Studio-abonnement of partnerstatus.
- *Een nieuwe tenant aanmaken via "Manage tenants".* Vraagt om een betaald abonnement:
  gratis accounts en proefabonnementen mogen geen extra tenants aanmaken.
- *Overstappen op pay-as-you-go.* Dan mag het wel, en alles wat dit project gebruikt is
  gratis. Maar er is geen bestedingslimiet: een vergeten virtuele machine wordt gewoon
  afgeschreven.
- *De tenant die al bij mijn Microsoft-account hoorde.* Er bleek al een "Standaardmap" te
  bestaan, op Entra ID Free.

**Keuze**
De bestaande tenant. Eerst gecontroleerd dat hij leeg was: alleen mijn eigen account, geen
groepen en geen app-registraties. Daarna hernoemd naar Verbeek Logistiek, hetzelfde
fictieve bedrijf als in [mijn VMware-lab](/verbeek-logistiek/). Als ik in een latere fase
een on-prem AD aan deze tenant koppel, horen het lab en de tenant zo bij dezelfde
organisatie.

Ik werk in de tenant met een apart beheeraccount, met Global Administrator en MFA (de
security defaults staan aan). Mijn privé-account blijft Global Administrator, maar alleen
als noodaccount, voor als ik met het beheeraccount niet meer binnenkom.

**Gevolgen**
Geen kosten en geen licenties. Twee beperkingen van Entra ID Free: een app-rol kan alleen
aan losse gebruikers worden toegewezen, niet aan een groep (dat vereist P1), en een eigen
Entra-rol (custom role) maken kan niet. Dat laatste heb ik niet nodig: de app gebruikt een
app-rol, zie beslissing 9. Het domein van de tenant (`...onmicrosoft.com`) is bij het
aanmaken automatisch gekozen en kan niet meer worden gewijzigd.

## 6. In CI dezelfde SDK-band als lokaal

**Context**
In `global.json` staat welke .NET SDK het project gebruikt, zodat de pipeline in GitHub
Actions met dezelfde versie bouwt als ik in WSL2. Eerst stond `rollForward` op
`latestFeature`, zodat een update van Ubuntu de build niet zou breken.

In de log van de eerste groene run zag ik dat de pipeline SDK `10.0.403` gebruikte. Lokaal
heb ik `10.0.114`. Met `latestFeature` mag elke nieuwere .NET 10-SDK, en op de machines van
GitHub stond die al.

**Opties**
- *`latestFeature` laten staan.* Werkt nu, maar een andere feature band (het middelste
  cijfer, 1 tegenover 4) kan andere waarschuwingen geven. Omdat waarschuwingen in dit
  project fouten zijn, kan de pipeline dan rood worden terwijl het lokaal groen is, of
  andersom.
- *`latestPatch`.* Alleen het laatste cijfer mag hoger zijn: elke `10.0.1xx` is goed.

**Keuze**
`latestPatch`. Ubuntu levert .NET 10 alleen in de 1xx-band, dus een update breekt de build
niet. Na de wijziging gebruikte de pipeline ook `10.0.114`.

**Gevolgen**
Lokaal en in CI dezelfde compiler en dezelfde controles. Ga ik ooit over op een SDK uit
een andere band, dan moet `global.json` mee.

## 7. Nu een client secret, een certificaat bij het uitrollen

**Context**
De app moet aan Entra ID bewijzen dat hij echt deze app is, om via Graph gebruikers te
lezen en groepen te wijzigen.

**Opties**
- *Client secret.* Een lange tekst, een soort wachtwoord, dat bij elke aanmelding wordt
  meegestuurd. Wie hem heeft, kan zich als de app voordoen.
- *Certificaat.* Een sleutelpaar: Entra krijgt het publieke deel, het privé-deel verlaat de
  machine nooit. Veiliger, en wat Microsoft aanraadt voor productie.

**Keuze**
Voor het ontwikkelen een client secret, 180 dagen geldig, opgeslagen met
`dotnet user-secrets`: in mijn Linux-home, buiten de repo. In de repo staat alleen het id
dat naar die map verwijst. User-secrets bestaat alleen tijdens het ontwikkelen; zodra de
app op een server in het lab draait, moet het toch anders. Dat is het moment voor een
certificaat.

**Gevolgen**
Het secret moet nooit in Git, in een chat of in de shellgeschiedenis komen. Daarom sla ik
het op via `read -rs` en een variabele. Voor het pushen controleer ik met
`git log -p --all` dat het nergens in de geschiedenis staat. Bij het uitrollen in het lab
komt er een certificaat bij, en gaat het secret weg.

## 8. De configuratie heet EntraId, niet Graph

**Context**
De drie gegevens in user-secrets (tenant-ID, client-ID en het secret) noemde ik eerst
`Graph:...`, omdat ze voor Microsoft Graph waren. Bij het inloggen in de app bleken
dezelfde gegevens ook voor het inloggen nodig te zijn.

**Opties**
- *`Graph` laten staan* en de bibliotheek vertellen die groep te lezen. Niets opnieuw
  invoeren, maar een naam die niet meer klopt.
- *Hernoemen naar `EntraId`.* De gegevens opnieuw opslaan.

**Keuze**
Hernoemen naar `EntraId`. In `appsettings.json` staan onder dezelfde naam de instellingen
die geen geheim zijn: het adres van de inlogdienst en de paden waar Entra na het in- en
uitloggen naartoe stuurt. .NET voegt de twee groepen samen.

**Gevolgen**
Bij het overzetten bleek met een lengtecontrole dat er bij `Graph:ClientSecret` de
*Secret ID* was opgeslagen in plaats van het secret zelf. Dat is hersteld met een nieuw
secret; het oude is verwijderd. Er is daarbij geen echt geheim uitgelekt: de Secret ID is
geen geheim.

## 9. Een app-rol, en een Matrixbeheerder zonder beheerdersrol

**Context**
Alleen wie de autorisatiematrix beheert, mag de app gebruiken. Ik zocht eerst een eigen
rol onder *Roles and administrators* in Entra, maar die vraagt om Entra ID P1 of P2.

**Opties**
- *Een Entra-rol (custom role).* Bepaalt wat iemand in Entra zelf mag, afgedwongen door
  Microsoft. Vereist P1 of P2, en past niet bij de vraag: het gaat om toegang tot mijn
  app, niet tot Entra.
- *Een app-rol op de app-registratie.* Een label dat Entra bij het inloggen in het token
  zet. De app bepaalt zelf wat het label betekent. Gratis.

**Keuze**
De app-rol `Matrixbeheerder`. Die heb ik toegewezen aan een aparte testgebruiker op de
afdeling ICT, **zonder** beheerdersrol in Entra. De app wijzigt groepen met zijn eigen
rechten (application permissions), dus de Matrixbeheerder hoeft zelf geen beheerder van
de tenant te zijn. In de app is de rol de regel voor elke pagina: wie hem niet heeft, komt
nergens in.

**Gevolgen**
De app moet de rol zelf controleren; Entra weet niet wat Matrixbeheerder mag. De waarde
van de rol moet in de code precies hetzelfde gespeld zijn als in de portal. En omdat de
app met zijn eigen rechten bij elke gewone beveiligingsgroep in de tenant kan, moet de app
ook zelf bewaken dat hij alleen aan de AUTH-groepen komt.

## 10. Uitzonderingen verdwijnen niet met de medewerker

**Context**
Een uitzondering hoort bij precies één medewerker. In de database moet vastliggen wat er
met die uitzonderingen gebeurt als de medewerker wordt verwijderd.

**Opties**
- *Cascade.* De uitzonderingen worden automatisch meeverwijderd. Handig bij opruimen,
  maar het bewijs van een afwijking op de matrix verdwijnt stilletjes.
- *Restrict.* De database weigert een medewerker te verwijderen zolang er nog
  uitzonderingen aan hangen.

**Keuze**
Restrict. Bij een audit moet je ook bij iemand die uit dienst is kunnen zien welke
uitzonderingen hij had.

**Gevolgen**
Een medewerker met uitzonderingen kan niet zomaar weg; daar moet een bewuste stap voor
komen. Wie uit dienst gaat, wordt in de praktijk niet verwijderd maar gemarkeerd. De
koppelingen tussen medewerkers en rollen staan wél op Cascade: een losse koppeling zonder
medewerker of rol betekent niets meer. Dat betekent ook dat het verwijderen van een rol
iedereen die rol laat verliezen. Het vastleggen van wie wanneer welke rol had, hoort bij
het auditlog.

## 11. Veldlengtes en kolomnamen

**Context**
Voor de reden en de eigenaar van een uitzondering moest een maximale lengte gekozen
worden. EF Core noemde de rolkolom in de koppeltabel uit zichzelf `RollenId`.

**Keuze**
De reden mag 256 tekens zijn: ruim genoeg voor een zin met een ticketnummer, te kort voor
een verhaal. De eigenaar mag 100 tekens zijn, net als de naam van een rol. De kolom in de
koppeltabel heet `RolId`, zodat hetzelfde begrip overal hetzelfde heet.

**Gevolgen**
SQLite controleert de lengte niet; die gaat pas tellen bij een database als SQL Server.
Wil ik de lengte nu al afdwingen, dan hoort die controle ook in het domein. Het hernoemen
van de kolom kon nog door de migratie weg te gooien en opnieuw te maken, omdat die nog
niet gedeeld was. Een migratie die op `main` staat, herschrijf ik niet meer: dan komt er
een nieuwe bovenop.

## 12. Het auditlog: wat er in een regel staat en hoe hij onveranderlijk blijft

**Context**
Een autorisatiematrix bestaat om te kunnen aantonen wie welke rechten heeft en waarom.
Daarvoor moet elke wijziging worden vastgelegd in een auditlog. Bij het ontwerpen van een
auditregel ben ik uitgegaan van de vragen die een auditor stelt: wie, wanneer, wat, over
wie of welke rol, hoe was het ervoor en erna, en op welke grond.

**Opties**
- *Alleen het verschil vastleggen* (bijvoorbeeld "rol Inkoop toegevoegd"), of *de hele
  toestand voor en na*.
- *Het onderwerp en de beheerder koppelen met een foreign key*, of *ID en naam als
  momentopname opslaan, zonder koppeling*.
- *Onveranderlijkheid alleen in de code bewaken*, of *ook in de database afdwingen*.

**Keuze**
- Een regel bevat: een oplopend nummer, het tijdstip in UTC, de soort wijziging, of het
  over een rol of een medewerker gaat, ID en naam van dat onderwerp, ID en naam van de
  beheerder, de toestand voor en na, en een verplichte reden. Alleen "voor" mag leeg zijn,
  bij iets nieuws.
- De hele toestand voor en na, zodat elke regel op zichzelf leesbaar is. Bij een
  medewerker zijn dat de rollen en uitzonderingen, niet de effectieve rechten: die zijn
  daaruit af te leiden.
- ID en naam als momentopname, zonder foreign keys. Een regel moet leesbaar blijven als de
  rol, de medewerker of het beheeraccount later verwijderd of hernoemd is.
- Het oplopende nummer (autoincrement) wordt nooit opnieuw uitgedeeld. Een gat in de
  nummering betekent dan dat er een regel weg is.
- Het tijdstip in UTC opslaan en in lokale tijd tonen, zodat zomer- en wintertijd geen
  dubbele of ontbrekende uren geven.
- De soort wijziging en het soort onderwerp als tekst opslaan. Die namen mogen daarom
  nooit hernoemd worden, anders kloppen oude regels niet meer.
- Onveranderlijkheid in de database afdwingen met een trigger. Opdrachten als
  `ExecuteDelete` en `ExecuteUpdate` gaan langs de controle van EF Core heen, dus alleen
  op de code vertrouwen is niet genoeg.

**Gevolgen**
Een regel is groter dan alleen het verschil, en dezelfde naam staat op meerdere plekken.
Daar staat tegenover dat het log ook na jaren nog zonder de rest van de database te lezen
is. Fouten in het log kunnen niet worden hersteld door een regel aan te passen: een
correctie wordt een nieuwe regel.

## 13. Controleren bij het aanmaken, niet bij het teruglezen

**Context**
Een auditregel is onveranderlijk. Komt er één keer een ongeldige regel in het log, zonder
naam of met een verkeerd tijdstip, dan is die nooit meer te verbeteren. Tegelijk moet EF
Core bij het teruglezen van een regel weer een object maken, en daarvoor gebruikt het een
constructor.

**Opties**
- *EF Core de publieke constructor laten gebruiken.* Eén constructor, maar dan worden de
  controles bij elk teruglezen opnieuw uitgevoerd. Maak ik later een regel strenger, dan
  geven oude regels die daar niet aan voldoen een fout, en is het log niet meer te lezen.
- *Een aparte private constructor voor EF Core, zonder controles.* Iets meer code, maar
  wat eenmaal is opgeslagen, blijft altijd leesbaar.

**Keuze**
De publieke constructor weigert een regel met een `ArgumentException` bij:

- een lege of alleen uit spaties bestaande onderwerpnaam, beheerdersnaam, toestand na of
  reden;
- een leeg ID (`Guid.Empty`) van het onderwerp of de beheerder;
- het standaardtijdstip (1 januari van het jaar 1), of een tijdstip dat niet in UTC staat;
- een soort wijziging of soort onderwerp die niet in de lijst staat, zoals `(SoortWijziging)99`.

EF Core gebruikt een private constructor zonder controles. Een regel die in de database
staat, is bij het aanmaken al gecontroleerd.

*Aanvulling, december 2026.* Mijn eerste private constructor had elf parameters, één meer
dan de publieke. EF Core kiest de constructor met de **minste** parameters die het kan
koppelen, en gebruikte daardoor toch de publieke, met alle controles. Dat bleek uit een
test die een regel met een lege reden via losse SQL invoegt en terugleest: de
`ArgumentException` kwam uit de publieke constructor. De private constructor heeft nu
geen parameters. EF Core vult de eigenschappen daarna zelf in. Omdat de compiler dat niet
kan zien, staan de verplichte teksten in die constructor op `null!`. Na de wijziging werd
dezelfde test groen.

**Gevolgen**
Elke controle heeft een eigen test. Een regel die buiten de constructor om in de database
komt, bijvoorbeeld met losse SQL, wordt bij het teruglezen niet gecontroleerd. Daarom moet
de database zelf voorkomen dat regels achteraf worden gewijzigd (zie beslissing 12).

## 14. Open source onder AGPL-3.0, en de repo blijft openbaar

**Context**
Bij veel bedrijven staat de autorisatiematrix nog in een Excel-bestand. Ik wil dat deze app
daar een moderne vervanger voor kan zijn, die ook met Entra ID en on-prem AD synchroniseert.
Het blijft een eigen project, los van mijn werk. De repo was al openbaar, maar had geen
licentie. Zonder licentie geldt "alle rechten voorbehouden": iedereen kan de code lezen,
maar niemand mag hem gebruiken.

**Opties**
- *Verkopen als dienst (SaaS).* Ik host de app en verdien eraan, maar ben verantwoordelijk
  voor beschikbaarheid, beveiliging en backups. Bij deze app weegt dat zwaar: mijn server
  zou schrijfrechten hebben in de Entra ID en AD van elke klant.
- *Open source, iedereen host zelf.* Past bij deze app: veel IT-afdelingen geven een
  externe partij liever geen schrijfrechten op hun omgeving, en voor on-prem AD moet er
  toch iets lokaal draaien.
- *Als licentie:* permissief (MIT: iedereen mag alles, ook er een gesloten product van
  maken) of copyleft (AGPL: wie de app aanpast en aanbiedt, ook als webdienst, moet die
  aanpassingen delen).
- *De repo privé maken.* Beschermt niets meer, want de code staat al een tijd openbaar, en
  past niet bij open source.

**Keuze**
Open source onder AGPL-3.0, en de repo blijft openbaar. Iedereen kan de app gratis zelf
hosten, en niemand kan er een gesloten betaalde dienst van maken zonder de code te delen.
De licentie wordt toegevoegd in
[#39](https://github.com/SamSlaats/autorisatiematrix/issues/39).

**Gevolgen**
Omdat alle code van mij is, kan ik later alsnog een betaalde versie of hosting aanbieden.
Dat blijft alleen zo zolang ik geen bijdragen van anderen opneem zonder afspraak vooraf:
hun code is van hen. De pakketten die ik gebruik, moeten samengaan met AGPL. Voor MIT en
Apache 2.0 is dat zo.

## 15. De ingelogde gebruiker via een asynchrone interface in Application

**Context**
Een auditregel moet vastleggen wie de wijziging deed. Alleen het project Web weet van
inloggen en van de claims in het token van Entra. De code die straks een auditregel maakt,
staat in Application, en Application mag Web niet kennen (zie beslissing 2).

**Opties**
- *De gebruiker meegeven bij elke aanroep.* Elke plek die iets wijzigt, zou dan zelf de
  naam en het ID moeten opzoeken en doorgeven. Dat is makkelijk te vergeten of verkeerd in
  te vullen.
- *Een interface in Application met twee eigenschappen* (`Id`, `Naam`). Eenvoudig, maar in
  een Blazor Server-app is de ingelogde gebruiker alleen betrouwbaar op te vragen via de
  `AuthenticationStateProvider`, en die werkt met `await`. Een eigenschap moet meteen een
  waarde geven.
- *Een interface in Application met één asynchrone methode.*

**Keuze**
`IHuidigeGebruiker` in Application, met `Task<Gebruiker> HaalOpAsync()`. `Gebruiker` is een
record met `Id` en `Naam`. Web voert de interface uit met de claims van Entra;
`AuditRegelMaker` gebruikt hem en vult het tijdstip en de gebruiker zelf in. De koppeling
staat in `Program.cs`, met `AddScoped`, zodat elke verbonden gebruiker zijn eigen
exemplaar heeft.

**Gevolgen**
`async` werkt door naar boven: `AuditRegelMaker.MaakAsync` en de test zijn ook asynchroon.
Tests gebruiken een eigen `NepGebruiker` met vaste waarden, zonder in te loggen.
`IngelogdeGebruiker` zelf is niet met een unittest te testen; die is handmatig getest in de
testtenant.

## 16. Een rol heeft altijd een naam en minstens één recht

**Context**
De constructor van `Rol` had geen controles, terwijl `Medewerker`, `Uitzondering` en
`AuditRegel` lege waarden wel weigeren. Een rol zonder naam is in de matrix niet te
herkennen. Voor een rol zonder rechten was het minder duidelijk.

**Opties**
- *Een rol zonder rechten toestaan.* Een beheerder kan dan eerst een rol aanmaken als
  voorbereiding, en de groepen later toevoegen.
- *Een rol moet minstens één recht hebben.*

**Keuze**
Een rol weigert een naam die leeg is of alleen spaties bevat, en een rol zonder rechten.
Een rol zonder rechten doet niets in de matrix: hij geeft niemand toegang en vervuilt
alleen het overzicht. Strenger beginnen is makkelijker dan later strenger worden: een regel
versoepelen kan altijd, maar lege rollen die al zijn opgeslagen, blijven bestaan.

**Gevolgen**
Bij het aanmaken van een rol in het rollenbeheer (M3) moet er meteen minstens één groep bij.
Als er een functie komt om een recht uit een rol te verwijderen, mag het laatste recht er
niet uit. Dat staat als opmerking bij
[#11](https://github.com/SamSlaats/autorisatiematrix/issues/11).
