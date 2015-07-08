Het importeren van METSen vanuit DigiTool bestaat uit een aantal stappen op verschillende systemen.
Hieronder de uitleg voor de verschillende stappen:

### Exporteer de data uit DigiTool

DigiTool kan via een webinterface data exporteren:

* ga met Internet Explorer naar http://socrates.leidenuniv.nl/mng (andere browsers werken niet goed).
* login met je usernaam/password van Digitool
* kies uit het menu de optie Maintenance en vink aan Export Digitool Entities en klik middenonderaan de pagina op Next.
* selecteer de parent van het object dat je wilt exporteren en klik op Search.
* klik op Next. Dan komt het volgende scherm en dat vul je als volgt in:   
`Parallel processes: 		laat staan op 1`   
`Export directory: 		geef een betekenisvolle naam, bv. de shelfmark.`   
`Transform using (.xsl file): 	leeg laten`   
`Format: 			extended digital entities`   
`Include Stream:               Vink aan`   
`Export Related Objects:       Vink aan`   
* klik op Next.
* Bevestig de job door op Confirm te klikken
* Op de server staat het resultaat na enige tijd in:
  `/SOD1/prod/dtl/export`

### Wijzig de structuur van de data

Het script deti kan de geëxporteerde uit DigiTool omzetten in een ZIP bestand dat geschikt is om te importeren in Islandora.
Het script is te vinden op de DigiTool server (socrates) in de volgende directory:   
`/exlibris/dtl/ubbeheer/dtl_export_to_islandora`

Het script is op de volgende manier te starten:   
`perl deti /directory/waar/export/van/digitool/staat/ /uitvoer/directory/`

Waarbij:
* **perl deti**
  de aanroep naar het script. Kan ook /exlibris/dtl/ubbeheer/dtl_export_to_islandora/deti zijn.
* **/directory/waar/export/van/digitool/staat/**
  De directory waar de export van DigiTool staat. Over het algemeen staan in deze directory de directories digital_entities en streams.
* **/uitvoer/directory/**
  De uitvoer directory waar het ZIP bestand komt te staan dat in Islandora geïmporteerd kan worden. Let er op dat er voldoende schijfruimte beschikbaar is hier.

Het kan even duren voordat het script klaar is.

### Verplaats data naar islandora server


### Importeer de data in Islandora