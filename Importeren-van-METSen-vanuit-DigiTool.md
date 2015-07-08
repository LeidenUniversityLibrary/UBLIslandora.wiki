Het importeren van METSen vanuit DigiTool bestaat uit een aantal stappen op verschillende systemen.
Hieronder de uitleg voor de verschillende stappen:

### Exporteer de data uit DigiTool

### Wijzig de structuur van de data

Het script deti kan de geëxporteerde uit DigiTool omzetten in een ZIP bestand dat geschikt is om te importeren in Islandora.
Het script is te vinden op de DigiTool server (socrates) in de volgende directory:
> /exlibris/dtl/ubbeheer/dtl_export_to_islandora

Het script is op de volgende manier te starten:
> perl deti /directory/waar/export/van/digitool/staat/ /uitvoer/directory/

Waarbij:
* perl deti
  de aanroep naar het script. Kan ook /exlibris/dtl/ubbeheer/dtl_export_to_islandora/deti zijn.
* /directory/waar/export/van/digitool/staat/
  De directory waar de export van DigiTool staat. Over het algemeen staan in deze directory de directories digital_entities en streams.
* /uitvoer/directory/
  De uitvoer directory waar het ZIP bestand komt te staan dat in Islandora geïmporteerd kan worden. Let er op dat er voldoende schijfruimte beschikbaar is hier.

### Verplaats data naar islandora server

### Importeer de data in Islandora
