# Conversiedocument China Vision

## Inleiding
ChinaVision was launched in 1991. It was a prestigious digitization project of a large collection of slides, one of the earliest digitization projects in European higher education. The collection eventually contained over 11.000 slides. A dedicated team worked on the project throughout the 1990s under the direction of the late Professor Erik Zürcher. 

The visual materials were subdivided into several subjects. The subjects derived from themes covered in a one-semester course which consisted of weekly slide shows presented by Professor Zürcher or his assistant. Most of the materials were taken from books held by the East Asian Library, but the ChinaVision team also contributed historical maps and other artwork, for example, on the casting of bronzes or the construction of traditional walls. Zürcher's team wrote a description of each slide, added tags, and digitized the image.
 The main series of ChinaVision covers the following subjects:
•The Written Word 
•China and the Outer World
•Buddhism 
•Imperial Institution 
•China Historical Survey
•The Chinese city
•Buddhist painting

## Inventarisatie huidige collectiebeschrijving

### Overzicht

* Aantal records: 10.523, elk record bestaat uit 1 scan met metadata
* Aantal Gbytes: 3,8 GB
* Documenttype: Collectie
* Bestandsformaat: TIF, JP2 en JPG in DigiTool

* Metadataformaat: 
DigiTool: metadata op objectniveau in Marc21
Daarnaast bestaat er een database in ofwel MySQL, of Tab telimited textfile met aanvullende, uitgebreide metadata
* Identifiers: PID (niet persistent)
* Gebruiksvoorwaarden: niet vrij
* Rechten: Er zijn scans uit boeken (waar nog copyright op kan rusten), er zijn ingescande originele dia’s en er zijn kopieen van foto’s uit andere instellingen, zoals British Museum. Ook hier kan nog copyright op rusten.
* Andere specifieke kenmerken: de set is in DigiTool gemarkeerd en vindbaar via W-Domain= dighumchv in GEN01

### Hiërarchie


**Collectie (DigiTool)**

`└	Item (enkelvoudige items met metadata)`


`└	Bitstream (TIFF master of JPEG)`


`└	Bitstream (JPEG en/of ofJP2)`


`└	Bitstream (1 of meer JPEG thumbnail)`


### Relaties

DigiTool: 
Individuele items met metadata
* Digibeeld-ChinaVision 
* DIGHUMCHV[opvolgend nr.] e.g. DIGHUMCHV411
* Shelfmark: [opvolgend nr.] e.g. 411
* photographs digibeeld

Vaak: meerdere thumbnails, en zowel JPEG als JP2 als access bestand 
Bestandsnamen: betekenisloos
* 30578.TIF
* 30578_jpg.jpg
* 1251288.jp2
* _30578_tiff_thumbnail.jpg
* _30578_jpg_jpg_thumbnail.jpg
* __30578_tiff_jp2000_jp2_thumbnail.jpg

## Definiëren gewenste collectiebeschrijving

Collectie (de collectie ChinaVision; beschrijvende metadata converteren naar MODS, inclusief de externe file met extra MD)

`└	Deelcollectie (collegereeks)`


`└	Item (enkelvoudige items met metadata)`


`└	Bitstream (TIFF master of JPEG)`


`└	Bitstream (JPEG ofJP2)`


`└	Bitstream (JPEG thumbnail)`


Indien mogelijk verdubbeling files verwijderen
Batchingest en/of formulier: batchingest

## Implementatie
* 	Keuze solutionpacks
* 	Bitstream mapping structuur bestanden
* 	Bitstream mapping metadata
* 	Formulier, aanpassingen
* 	Batch ingest, script
* 	Gebruiksvoorwaarden
* 	Rechten

## Relatie met andere systemen (harvesting)
* 	Wens is om de metadata uit de externe database toe te voegen aan de huidige metadata.  
* 	Wordt de collectie geharvest: nee
* 	Wordt de collectie automatisch gemuteerd: nee

## Migratie
* 	Planning
* 	Testplan
* 	Overdracht

## Communicatie
Wie moet er ingelicht worden over veranderingen
Contactpersoon: Alice de Jong