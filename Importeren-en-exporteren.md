## Importeren

Binnen Islandora zijn er diverse manieren om data te importeren. Omdat het formaat van de data en de structuur van de verschillende objecten ook sterk kan variëren, is er op dit moment geen eenduidige manier om data afkomstig uit verschillende systemen te importeren.
Hieronder volgt een overzicht van bekende manieren om te importeren opgedeeld in twee delen:

### Importeren via het web

Via het web kunnen 1 of meerdere objecten per keer geïmporteerd worden in Islandora. Aangezien de bestanden geüpload moeten worden, is de beperkende factor de grootte van de bestanden. Op dit moment kunnen bestanden niet groter zijn dan 128 MB per upload.
Hieronder een overzicht van de mogelijkheden om via het web te importeren:

- [Importeren van een TIF bestand met een formulier via het web](Toevoegen van plaatjes)
- [Importeren van TIF bestanden via het web](Importeren van TIF bestanden via het web)
- [Importeren van een boek als losse bestanden via het web](Aanmaken van een boek)
- [Importeren van een boek als een zip bestand via het web](Importeren van een boek als een zip bestand via het web)

### Importeren van batches

Specifieke methoden voor de UBL:
- [Importeren van TIF bestanden vanuit DigiTool](Importeren van TIF bestanden vanuit DigiTool)
- [Importeren van METSen vanuit DigiTool](Importeren van METSen vanuit DigiTool)

Algemeen:
- [Importeren van TIF bestanden via drush](Importeren van TIF bestanden via drush)
- [Importeren van boeken via drush](Importeren van boeken via drush)
- [Importeren van tijdschriften via drush](Importeren van tijdschriften via drush)
- [Importeren van Fedora objecten via commandline](Importeren van Fedora objecten via commandline)
- [Importeren van BagIt bestanden](Importeren van BagIt bestanden)

## Exporteren

Ook exporteren kan op verschillende manieren. Ook hierbij is het formaat sterk afhankelijk van de gekozen export methode. Het exporteren van batches is momenteel alleen mogelijk vanuit Fedora.

### Exporteren via het web

- [Exporteren van een boek als een PDF](Exporteren van een boek als een PDF)
- [Exporteren van een object als een BagIt](Exporteren van een object als een BagIt)
- [Exporteren van een collectie als een BagIt](Exporteren van een object als een BagIt)

### Exporteren van batches

 - [Exporteren in batch via Fedora command line](Exporteren in batch via Fedora command line)

## Voor- en nadelen methoden
Er zijn diverse manieren om data te importeren. Hieronder volgen de voor- en nadelen van de te kiezen methoden.

### Web Ingest

#### Voordeel
Kan gebruikt worden door BC medewerkers
Voor gebruikelijke content types wordt alles automatisch afgehandeld
Software wordt onderhouden door de foundation

#### Nadelen
Zeer kleine hoeveelheden (minder dan in MEGI)
Een ZIP bestand met een strikt format
Langzaam
In het project gaan we minder gebruikelijke content types tegen komen die niet ondersteunt worden

### Batch ingest Islandora

#### Voordeel
Voor gebruikelijke content types wordt alles automatisch afgehandeld
Software wordt onderhouden door de foundation

#### Nadelen
Runnen vanaf de command line en daardoor niet geschikt voor BC medewerkers
De bestandsnamen van TIFF bestanden kunnen niet origineel blijven
De performance van front end van de productie server wordt nadelig beïnvloed
Er wordt geen controle van de benodigde vrije schijfruimte uitgevoerd
In het project gaan we minder gebruikelijke content types tegen komen die niet ondersteunt worden
Bestaande identifiers kunnen niet meegenomen worden

### Batch ingest Fedora

#### Voordeel
Ook minder gebruikelijke content types kunnen verwerkt worden
Verschillende streams kunnen onafhankelijk van elkaar verwerkt worden; het maken van afgeleiden hoeft niet gelijktijdig met het maken van OCR.
Voorbedreiding ingest kan op een ander systeem uitgevoerd kunnen worden, waardoor de performance van de productie niet beïnvloed wordt
Als we iets zelfbouwen kunnen we het ook geschikt maken voor BC medewerkers

#### Nadelen
Zelftbouw of aansluiten bij bestaande zelfbouw projecten
Eigen zelfbouw software wordt niet onderhouden door de foundation

