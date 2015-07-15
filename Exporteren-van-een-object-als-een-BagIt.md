BagIt is een standaard formaat om bestanden in op te slaan. Dit is niet specifiek voor Islandora, maar veel breder, waardoor een BagIt niet altijd bevat wat je verwacht. Zo zal een BagIt van een book object niet de bladzijdes van het boek bevatten, maar alleen het boek object uit Islandora. Let dus goed op wat je precies wil exporteren hiermee.

Voordat je het echte exporteren doet, is het nodig om eerst de juiste instellingen te kiezen. Dit doe je op de volgende manier:

- log in onder een rol met voldoende rechten
- ga naar de BagIt configuratie pagina (https://islandora-o.leidenuniv.nl/#overlay=admin/islandora/tools/bagit) of volg de volgende stappen om er te komen:
  - druk op 'Islandora'
  - druk op 'Islandora Utility Modules'
  - druk op 'Islandora BagIt'
- vul de juiste waarden in die passen bij de export die je op dat moment wil. Let vooral op:
  - `Temporary directory for unserialised Bags` een tijdelijke directory, meestal /tmp
  - `Output directory for serialised Bags` de directory waar de uitvoer komt te staan op de server. Als het meteen downloadbaar moet zijn, moet dit een directory zijn die bereikbaar is vanaf de website.
  - `Object plugins` hier stel je in wat er in de Bag moet komen. Kies hier minstens 1 optie.
- druk op 'Save configuration'als je klaar bent

Om het exporteren te starten doe je dit:

 - log in onder een rol met voldoende rechten
 - navigeer naar het object of de collectie
 - druk op 'manage'
 - druk op 'Create Bag(s)'
 - download de BagIt bestanden of haal ze van de server
