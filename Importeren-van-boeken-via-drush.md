Het importeren van boeken via de commandline met behulp van drush wordt in detail beschreven op https://coalliance.atlassian.net/wiki/display/AI7D/Using+drush+to+batch+ingest+multiple+Book+objects

Om boeken via drush te importeren moeten ze in een zip bestand staan met het volgende formaat:
* zip bestand
  * boek titel een
    * page001
      * OBJ.tif
    * page002
      * OBJ.tif
    * page003
      * OBJ.tif
    * etcetera
  * boek titel twee
    * page001
      * OBJ.tif
    * page002
      * OBJ.tif
    * page003
      * OBJ.tif
    * etcetera
  * etcetera


Dus per boek is er een directory. Binnen de boek directory zijn er per bladzijde een directory met daarin een OBJ.tif bestand. Eventueel kan in de boek directory een MODS.xml opgenomen worden waarin de metadata van het boek staat. Ook kan er op bladzijde niveau een MODS.xml bestand opgenomen worden, mocht de bladzijde eigen metadata hebben. Ook kan op bladzijde niveau een OCR.txt bestand opgenomen worden voor de OCR van die bladzijde. Dit zou er dan zo uitzien:

* zip bestand
  * boek titel een
    * MODS.xml
    * page001
      * OBJ.tif
      * OCR.txt
    * etcetera
  * etcetera


Wanneer deze bestandsstructuur klaar is, kan het gezipt worden in 1 zip bestand. Dit zip bestand moet dan verplaatst worden naar de islandora server.


Het eigenlijke importeren gaat in 2 stappen, namelijk een preproces stap en daarna het echte importeren:

Het drush commando voor de preproces stap is (wijzig de _schuingedrukte_ waarden!):   

`drush
-v
--root=/var/www/drupal/drupal-7.36
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_book_batch_preprocess
--namespace=islandora
--parent=`_urn-van-collectie_`
--content_models=islandora:bookCModel
--type=zip
--target=`_/path/to/books.zip_

Waarbij:
* **drush -v** 
   start drush op met veel logging aan
* **--root=/var/www/drupal/drupal-7.36** 
   de root directory van de drush installatie opp de server
* **--uri=http://islandora-o.leidenuniv.nl/**
   de URL van de Islandora site
* **--user=_user-name_**
   de gebruikersnaam van een drupal user waaronder geïmporteerd wordt
* **islandora_book_batch_preprocess**
   hiermee wordt aangegeven dat het hier gaat om een boek dat geïmporteerd wordt
* **--namespace=islandora**
   de namespace die gebruikt wordt voor de te importeren nieuwe objecten. Deze moet al bekend zijn binnen Islandora
* **--parent=_urn-van-collectie_**
   de identifier van de te gebruiken collectie, bijv. islandora:109
* **--content_models=islandora:bookCModel**
   de content models die gebruikt worden
* **--type=zip**
   het type invoerbestand wat gebruikt wordt
* **--target=_/path/to/books.zip_`**
   het pad naar het books.zip bestand wat eerder gegenereerd is.

Hierna voer je de stap uit voor het echte importeren. Dat doe je met onderstaande commandline (wijzig de _schuingedrukte_ waarde):

`drush
-v
--root=/var/www/drupal/drupal-7.36
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_batch_ingest`