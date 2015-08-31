Het importeren van TIF bestanden vanuit DigiTool bestaat uit een aantal stappen op verschillende systemen.
Hieronder de uitleg voor de verschillende stappen:

### Exporteer de data uit DigiTool

DigiTool kan via een webinterface data exporteren:

* ga met Internet Explorer in compatibility mode naar http://socrates.leidenuniv.nl/mng (andere browsers werken niet goed).
* login met je usernaam/password van Digitool in op LEI01
* kies uit het menu de optie Maintenance en vink aan Export Digitool Entities en klik middenonderaan de pagina op Next.
* zoek hier naar de gewenste objecten: kies voor advanced search en op usage type VIEW
* Als de juiste objecten gevonden zijn, klik je op Next. Dan komt het volgende scherm en dat vul je als volgt in:   
`Parallel processes: 		laat staan op 1`   
`Export directory: 		geef een betekenisvolle naam, bv. de shelfmark of de naam van de collectie.`   
`Transform using (.xsl file): 	leeg laten`   
`Format: 			extended digital entities`   
`Include Stream:               Vink aan`   
`Export Related Objects:       Vink aan`   
* klik op Next.
* Bevestig de job door op Confirm te klikken
* Op de server staat het resultaat na enige tijd in:
  `/SOD1/prod/dtl/export/je_eigen_betekenisvolle_naam/`

### Wijzig de structuur van de data

Het script deti_files kan de geëxporteerde data uit DigiTool omzetten in een ZIP bestand dat geschikt is om te importeren in Islandora.
Het script is te vinden op de DigiTool server (socrates) in de volgende directory:   
`/exlibris/dtl/ubbeheer/dtl_export_to_islandora`

Het script is op de volgende manier te starten:   
`perl deti_files /SOD1/prod/dtl/export/je_eigen_betekenisvolle_naam/ /uitvoer/directory/`

Waarbij:
* **perl deti_files**
  de aanroep naar het script. Kan ook /exlibris/dtl/ubbeheer/dtl_export_to_islandora/deti_files zijn.
* **/SOD1/prod/dtl/export/je_eigen_betekenisvolle_naam/**
  De directory waar de export van DigiTool staat. Deze directory bevat de directories digital_entities en streams.
* **/uitvoer/directory/**
  De uitvoer directory waar het ZIP bestand komt te staan dat in Islandora geïmporteerd kan worden. Let er op dat er voldoende schijfruimte beschikbaar is hier.

Het kan even duren voordat het script klaar is.

### Verplaats data naar islandora server

In de opgegeven directory staat nu op de digitaal server een zip bestand klaar. Verplaats dit bestand (in binary format) naar de Islandora server, bijv. met behulp van WinSCP.


### Importeer de data in Islandora

Hierna kan de data vanaf de commandline van de Islandora server geīmporteerd worden via een drush commando. De volledige tekst is te vinden op 
https://github.com/Islandora/islandora_batch

Het importeren gaat in 2 stappen, namelijk een preproces stap en daarna het echte importeren:

Het drush commando voor de preproces stap is (wijzig de _schuingedrukte_ waarden!):   

`drush
-v
--root=/var/www/drupal/drupal-7.36
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_batch_scan_preprocess
--namespace=_namespace_
--parent=`_urn-van-collectie_`
--content_models=islandora:sp_large_image_cmodel
--type=zip
--target=`_/path/to/files.zip_

Waarbij:
* **drush -v** 
   start drush op met veel logging aan
* **--root=/var/www/drupal/drupal-7.36** 
   de root directory van de drush installatie opp de server
* **--uri=http://islandora-o.leidenuniv.nl/**
   de URL van de Islandora site
* **--user=_user-name_**
   de gebruikersnaam van een drupal user waaronder geïmporteerd wordt
* ** islandora_batch_scan_preprocess**
   hiermee wordt aangegeven dat het hier gaat om een scan dat geïmporteerd wordt
* **--namespace=_namespace_**
   de namespace die gebruikt wordt voor de te importeren nieuwe objecten. Deze moet al bekend zijn binnen Islandora
* **--parent=_urn-van-collectie_**
   de identifier van de te gebruiken collectie, bijv. islandora:109
* **--content_models= islandora:sp_large_image_cmodel**
   de content models die gebruikt worden
* **--type=zip**
   het type invoerbestand wat gebruikt wordt
* **--target=_/path/to/files.zip_`**
   het pad naar het files.zip bestand wat eerder gegenereerd is.

Hierna voer je de stap uit voor het echte importeren. Dat doe je met onderstaande commandline (wijzig de _schuingedrukte_ waarde):

`drush
-v
--root=/var/www/drupal/drupal-7.36
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_batch_ingest`