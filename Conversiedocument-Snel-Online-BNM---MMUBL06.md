# Inleiding
De Bibliotheca Neerlandica Manuscripta (BNM) verzamelt en presenteert gegevens over middeleeuwse handschriften uit de Nederlanden (waar ook ter wereld bewaard), in het bijzonder gegevens over de Middelnederlandse teksten en hun auteurs, over de personen betrokken bij de handschriftproductie en over de bezitters van handschriften, vanaf de Middeleeuwen tot op heden. De BNM bestaat uit mappen met beschrijvingen en afschriften, foto's en bandwrijfsels, alsmede indices in de vorm van kaartenbakken. Een groot deel van de papieren documentatie is toegankelijk via een database.
1900-2000

# Inventarisatie huidige collectiebeschrijving

## Overzicht
* Aantal records: 1923
* Aantal Gbytes: 1,6 TB
* Documenttype: Archief
* Bestandsformaat: TIF en JPEG in UBL edepot; TIF, JPEG en Thumbnail in DigiTool
* Metadataformaat: 
DigiTool: 
EAD met inventaris
Marc21 (minimaal record)
* Identifiers: 
EAD identifier = ubl244
DigiTool: PIDs
* Gebruiksvoorwaarden: vrij
* Rechten: UBL
* Andere specifieke kenmerken: metadata in DigiTool zijn minimaal

## Hiërarchie

Collectie (DigiTool)


`└	Item (collectiebeschrijving in xml, ubl244, met inventaris, link naar items in snelonline. Het item zelf bevat een Top (een bibliografische beschrijving in Marc21) )`

 
`└	Item (inventarisnr,”Titel volgt”)`


`└	Item (pagina)`


`└	Bitstream (TIFF master)`


`└	Bitstream (JPEG view)`


`└	Bitstream (JPEG thumbnail)`




Collectie (GGC)


`└	Item (alleen records voor de brieven, dus alleen voor de fysieke objecten)`




## Relaties

**UBL e-depot:**

* Bevat directories met de naam BNM0001, BNM0002 etc.
* Elke directory bevat twee submappen en een csv bestand met een concordantie, 1 voor de archiefkopieën in TIFF en 1 voor het presentatiebestand in JPEG. 
* Er is gebruik gemaakt van betekenisvolle bestandsnamen: MMUBL06_BNM0001_0001.tif
* MMUBL06_BNM0001_0001.jpg Etc.

**GGC en Aleph:**
* Een klein deel van de collectie, nl. alleen de brieven is gecatalogiseerd in GGC, op het niveau van het fysieke object. Hiermee hoeft niets te worden gedaan. In de andere systemen zijn namelijk dezelfde items gecatalogiseerd, maar dan voor het digitale object en met een beperktere set metadata. 
* De EAD bevat nog geen (koepel-)record in GGC

**DigiTool:**
Individuele items:
* METS bestanden met minimale metadata: 
Shelfmark: BNM 1 etc.
[titel volgt]
Link naar collectiebeschrijving
* Deze records komen niet in GGC. De metadata in DigiTool moeten alleen nog wel worden uitgebreid met de titel. 

**EAD:**
* Bevat een inventarislijst (1 hiërarchisch niveau) met items (inventarisnummers) genaamd BNM 1, BNM 2 etc.
* Deze items in de inventaris bevatten beperkte metadata, bestaande uit het nummer van de map (BNM 1, BNM 2 etc.) en de titel e.g. Aken, Stadtarchiv — Hss
* Elk inventarisnummer bevat een koppeling naar de digitale items (nu nog snel online, wordt DigiTool)


## Definiëren gewenste collectiebeschrijving
Collectie (de collectie BNM)

`└	Item (collectiebeschrijving in xml, de Top als Marc converteren naar MODS) `


`└	Item (inventarisnummer, beschrijvende metadata uit de xml file converteren naar MODS??)`


`└	Item (pagina)`


`└	Bitstream (TIFF master)`


`└	Bitstream (JPEG view)`


`└	Bitstream (JPEG thumbnail)`




Batchingest en/of formulier: batchingest

## Implementatie
* Keuze solutionpacks
* Bitstream mapping structuur bestanden
* Bitstream mapping metadata
* Formulier, aanpassingen
* Batch ingest, script
* Gebruiksvoorwaarden
* Rechten


## Relatie met andere systemen (harvesting)
* Metadata zitten niet in GGC, alleen in een EAD. Om in een EAD te muteren dient nu het xml bronbestand te worden aangepast en opnieuw gepubliceerd te worden. 
* Wordt de collectie geharvest: nee
* Wordt de collectie automatisch gemuteerd: nee


## Migratie
* Planning
* Testplan
* Overdracht


## Communicatie
Wie moet er ingelicht worden over veranderingen
Contactpersoon: André Bouwman