Het importeren van TIF bestanden via de commandline met behulp van drush wordt in detail beschreven op https://github.com/islandora/islandora_batch

Meerdere TIF bestanden kunnen als een zip bestand geïmporteerd worden via de commandline. De naam van het TIF bestand wordt gebruikt als het label van het item in Islandora. Eventueel kan meteen metadata in MODS formaat mee geïmporteerd worden. Het zip bestand moet er als volgt uitzien:

* zip bestand
  * naam_van_bestand_1.tif
  * naam_van_bestand_1.xml
  * naam_van_bestand_2.tif
  * naam_van_bestand_2.xml
  * een_heel_andere_naam_kan_ook.tif
  * een_heel_andere_naam_kan_ook.xml
  * of_alleen_een.tif
  * etcetera

Als de metadata meegeleverd wordt, moet deze dezelfde naam hebben als het TIF bestand, maar met de extensie xml.
Overigens kan deze methode ook gebruikt worden voor andere bestanden dan TIF bestanden, zoals PDF of JP2. Binnen het zip bestand kan dit gemengd worden, en ook is niet voor elk bestand een MODS xml nodig.


Het eigenlijke importeren gaat in 2 stappen, namelijk een preproces stap en daarna het echte importeren:

Het drush commando voor de preproces stap is (wijzig de _schuingedrukte_ waarden!):   

`drush
-v
--root=/var/www/drupal/drupal-7.36
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_batch_scan_preprocess
--namespace=islandora
--parent=`_urn-van-collectie_`
--content_models=islandora:sp_large_image_cmodel
--type=zip
--target=`_/path/to/tiffs.zip_

Waarbij:
* **drush -v** 
   start drush op met veel logging aan
* **--root=/var/www/drupal/drupal-7.36** 
   de root directory van de drush installatie opp de server
* **--uri=http://islandora-o.leidenuniv.nl/**
   de URL van de Islandora site
* **--user=_user-name_**
   de gebruikersnaam van een drupal user waaronder geïmporteerd wordt
* **islandora_batch_scan_preprocess**
   hiermee wordt aangegeven dat het hier gaat om bestanden die geïmporteerd worden
* **--namespace=islandora**
   de namespace die gebruikt wordt voor de te importeren nieuwe objecten. Deze moet al bekend zijn binnen Islandora
* **--parent=_urn-van-collectie_**
   de identifier van de te gebruiken collectie, bijv. islandora:109
* **--content_models=islandora:sp_large_image_cmodel**
   de content models die gebruikt worden. Eventueel kan dit ook een ander, of meerdere content models zijn gescheiden door komma's
* **--type=zip**
   het type invoerbestand wat gebruikt wordt
* **--target=_/path/to/tiffs.zip_`**
   het pad naar het tiffs.zip bestand wat eerder gegenereerd is.

Hierna voer je de stap uit voor het echte importeren. Dat doe je met onderstaande commandline (wijzig de _schuingedrukte_ waarde):

`drush
-v
--root=/var/www/drupal/drupal-7.36
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_batch_ingest`