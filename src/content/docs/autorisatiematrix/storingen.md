---
title: Storingen en herstel
description: Wat er bij het bouwen van de autorisatiematrix stukging, en hoe het hersteld is.
sidebar:
  order: 6
---

Per storing: symptoom, oorzaak, herstel en wat ik ervan leerde.

## 1. De build faalt na een update van de .NET SDK

**Datum.** 26 december 2026, tijdens issue 7. **Status: opgelost.**

**Symptoom.** `dotnet build` faalde al bij de restore, nog voordat er code werd gebouwd:

```txt
error MSB4018: The "ResolveAppHosts" task failed unexpectedly.
System.IO.FileNotFoundException: Could not load file or assembly
'System.Linq.Expressions, Version=10.0.0.0, ...'
```

In het pad stond SDK `10.0.115`. Op 13 december was dat nog `10.0.114`: Ubuntu had de
SDK in de tussentijd bijgewerkt.

**Oorzaak.** Niet precies vastgesteld. De fout kwam uit de SDK zelf, niet uit mijn code.
Het past bij een update die nog niet helemaal was doorgevoerd, of bij build-processen
die nog draaiden met de oude versie in het geheugen.

**Herstel.** `dotnet build-server shutdown` en opnieuw bouwen. Daarna was deze fout weg.
`dotnet --info` toonde toen SDK `10.0.116` en runtime `10.0.16`, en alle
`dotnet`-pakketten in `apt` stonden op dezelfde versie. Of het afsluiten van de
build-processen of het afronden van de update de fout heeft opgelost, weet ik niet.

**Les.** Kijk bij een fout die niets met je eigen code te maken heeft eerst naar wat er
in de omgeving veranderd is, zoals het versienummer in het pad. Na een SDK-update eerst
de build-processen afsluiten.

## 2. Een bekend lek in een pakket dat ik zelf niet gebruik

**Datum.** 26 en 27 december 2026. **Status: opgelost, met een tijdelijke maatregel.**

**Symptoom.** Na storing 1 faalde de restore met een andere melding, lokaal en ook op
`main`:

```txt
error NU1903: Warning As Error: Package 'Microsoft.Bcl.Cryptography' 10.0.2 has a known
high severity vulnerability, https://github.com/advisories/GHSA-jhxf-6qff-p2jg
```

**Oorzaak.** NuGet controleert bij elke restore of er pakketten met een bekend lek in het
project zitten. Omdat waarschuwingen in dit project als fouten tellen
(`TreatWarningsAsErrors`), stopt de build dan. `Microsoft.Bcl.Cryptography` staat niet
in mijn projectbestanden: het komt transitief binnen. Met `dotnet nuget why` bleek dat
elk pad via `Microsoft.Identity.Web` 4.18.0 en `Microsoft.IdentityModel.Tokens` 8.23.0
loopt. Mijn code was niet veranderd: het lek was na mijn laatste build bekend geworden.

**Herstel.**

1. De waarschuwing níet onderdrukt met `NoWarn`, want dan staat de controle uit die hier
   zijn werk doet.
2. Eerst bovenaan geprobeerd: `Microsoft.Identity.Web` bijgewerkt naar 4.19.0. Dat hielp
   niet: ook 4.19.0 neemt `IdentityModel.Tokens` 8.23.0 en daarmee de lekke versie mee.
3. Daarna onderaan vastgezet: `Microsoft.Bcl.Cryptography` 10.0.16 als eigen
   `PackageReference`, met een opmerking over het lek, de herkomst en wanneer de regel
   weg mag. Gekozen voor de nieuwste 10.x, omdat het project op .NET 10 draait.
4. `dotnet list package --vulnerable --include-transitive` meldt geen lekke pakketten
   meer. Alle tests slaagden, en CI is groen.

De fix is op een eigen branch vanaf `main` gebouwd
([#40](https://github.com/SamSlaats/autorisatiematrix/issues/40)), zodat `main` meteen
weer werkte. Het halve werk op de branch van het auditlog heb ik met `git stash` opzij
gezet, en na de merge haalde ik `main` met `git merge main` in die branch binnen.

**Aanpassing.** De vastgezette versie is tijdelijk. Zodra `Microsoft.Identity.Web` zelf
een gepatchte versie meeneemt, haal ik de regel weg, en controleer ik met een restore dat
`NU1903` niet terugkomt.

**Les.** Een project dat gisteren groen was, kan vandaag rood zijn zonder dat er iets aan
de code is veranderd. Dat is hier geen fout maar de controle die werkt.
