Hieronder wordt beschreven hoe een module op de islandora server geïnstalleerd moet worden als deze module op github beschikbaar is. Als voorbeeld wordt de islandora_newspaper_batch module gebruikt.
Voer de volgende commando's uit:

1. log in op de command line van de server als een gebruiker die rechten heeft om modules te installeren.
2. `cd /var/www/html/drupal7/sites/all/modules`
3. `git clone https://github.com/Islandora/islandora_newspaper_batch.git`
4. indien nodig: `chgrp -R apache islandora_newspaper_batch/`
5. `drush en islandora_newspaper_batch`