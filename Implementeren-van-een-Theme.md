<li>ga naar de Drupal folder om het theme te installeren
	<code>cd /var/www/drupal/current/sites/default</code>
<li>installeer het Zen theme (dit Theme ondersteunt Responsive design, is gebaseerd op de nieuwse technieken (HTML5 en CSS3), standaard is de opmaak eenvoudig waardoor alleen opmaak toegevoegd hoeft te worden en niet verwijderd, veel gebruikt en aktueel doorontwikkeld.
	drush dl zen
enable het Xen theme
	drush pm-enable zen
run cron na de installatie van het nieuwe theme
	drush cron
maak een sub theme aan (hierdoor worden aanpassingen niet overschreven als het Zen theme een update krijgt)
	drush zen "Student Zen Theme"
"Student Zen Theme" created in: /var/www/drupal/drupal-7.36/sites/all/themes/student_zen_theme
open de folder van het theme
	cd /var/www/drupal/drupal-7.36/sites/all/themes/student_zen_theme
enable het "Student Zen Theme"
	drush pm-enable student_zen_theme
vraag de status van de themes op
	drush status theme
set het theme "Student Zen Theme" als default
	drush vset theme_default student_zen_theme
diverse aanpassingen in de css gemaakt om de kleuren en stijl'Leidsch' te maken
	edit in het bestand: /var/www/drupal/drupal-7.36/sites/all/themes/student_zen_theme/css/styles.css
	of styles.css de beste locatie is om aanpassingen te doen moet nog nader uitgezocht worden.