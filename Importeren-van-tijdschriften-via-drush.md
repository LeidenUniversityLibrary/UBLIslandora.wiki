Het importeren van tijdschriften via de commandline met behulp van drush wordt in detail beschreven op https://wiki.duraspace.org/display/ISLANDORA/Islandora+Newspaper+Batch

Voordat met importeren begonnen kan worden, moet aan de volgende voorwaarden voldaan zijn:
 - De Islandora Newspaper Batch module moet geïnstalleerd zijn. 
 - De collectie waarin ingeladen wordt, moet de volgende collectie policies hebben: 
   - Collection Content Model
   - Newspaper Content Model
   - Newspaper Issue Content Model
   - Newspaper Page Content Model


Om tijdschriften via drush te importeren moeten ze in een directory structuur staan met het volgende formaat:
* hoofddirectory
  * issue001
    * MODS.xml
    * 001
      * OBJ.tif
    * 002
      * OBJ.tif
    * 003
      * OBJ.tif
    * etcetera
  * issue002
    * MODS.xml
    * 001
      * OBJ.tif
    * 002
      * OBJ.tif
    * 003
      * OBJ.tif
    * etcetera
  * etcetera

Binnen de MODS.xml moet er dateIssued veld zijn met als formaat YYYY-MM-DD, zodat het issue de juiste datum krijgt.
Eventueel kunnen naast de tif bestanden andere afgeleide bestanden al meegeleverd worden, zoals JP2.jp2, JPG.jpg, PDF.pdf.

Dus per issue is er een directory. Binnen de issue directory zijn er per bladzijde een directory met daarin een OBJ.tif bestand. Ook kan er op bladzijde niveau een MODS.xml bestand opgenomen worden, mocht de bladzijde eigen metadata hebben. Ook kan op bladzijde niveau een OCR.txt bestand opgenomen worden voor de OCR van die bladzijde. 

Het eigenlijke importeren gaat in 2 stappen, namelijk een preproces stap en daarna het echte importeren:

Het drush commando voor de preproces stap is (wijzig de _schuingedrukte_ waarden!):   

`drush
-v
--root=/var/www/html/drupal7
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_newspaper_batch_preprocess
--namespace=islandora
--parent=`_urn-van-newspaper-object_`
--type=directory
--target=`_/path/to/directory_with_issues_

Waarbij:
* **drush -v** 
   start drush op met veel logging aan
* **--root=/var/www/html/drupal7** 
   de root directory van de drush installatie opp de server
* **--uri=http://islandora-o.leidenuniv.nl/**
   de URL van de Islandora site
* **--user=_user-name_**
   de gebruikersnaam van een drupal user waaronder geïmporteerd wordt
* **islandora_newspaper_batch_preprocess**
   hiermee wordt aangegeven dat het hier gaat om een tijdschrift dat geïmporteerd wordt
* **--namespace=islandora**
   de namespace die gebruikt wordt voor de te importeren nieuwe objecten. Deze moet al bekend zijn binnen Islandora
* **--parent=_urn-van-newspaper-object_**
   de identifier van een eerder ingeladen newspaper object, bijv. islandora:109
* **--type=directory**
   het type invoerbestand wat gebruikt wordt
* **--target=_/path/to/directory_with_issues_ `**
   het pad van de directory structuur die eerder gegenereerd is.

Hierna voer je de stap uit voor het echte importeren. Dat doe je met onderstaande commandline (wijzig de _schuingedrukte_ waarde):

`drush
-v
--root=/var/www/html/drupal7
--uri=http://islandora-o.leidenuniv.nl/
--user=`_user-name_`
islandora_batch_ingest`