<li>ga naar de Drupal folder om het theme te installeren
	<code>cd /var/www/drupal/current/sites/default</code>
<li>installeer het Zen theme (dit Theme ondersteunt Responsive design, is gebaseerd op de nieuwse technieken (HTML5 en CSS3), standaard is de opmaak eenvoudig waardoor alleen opmaak toegevoegd hoeft te worden en niet verwijderd, veel gebruikt en aktueel doorontwikkeld.
	<code>drush dl zen</code>
<li>enable het Zen theme
	<code>drush pm-enable zen</code>
<li>run cron na de installatie van het nieuwe theme
	<code>drush cron</code>
<li>maak een sub theme aan (hierdoor worden aanpassingen niet overschreven als het Zen theme een update krijgt)
	<code>drush zen "Student Zen Theme"
<li>"Student Zen Theme" created in: /var/www/drupal/drupal-7.36/sites/all/themes/student_zen_theme
open de folder van het theme</code>
	<code>cd /var/www/drupal/drupal-7.36/sites/all/themes/student_zen_theme</code>
<li>enable het "Student Zen Theme"
	<code>drush pm-enable student_zen_theme</code>
<li>vraag de status van de themes op
	<code>drush status theme
<li>set het theme "Student Zen Theme" als default
	<code>drush vset theme_default student_zen_theme</code>
<li>diverse aanpassingen in de css gemaakt om de kleuren en stijl'Leidsch' te maken
	<code>edit in het bestand: /var/www/drupal/drupal-7.36/sites/all/themes/student_zen_theme/css/styles.css</code>
	<code>of styles.css de beste locatie is om aanpassingen te doen moet nog nader uitgezocht worden.</code>
<li>[Youtube - Drupal 7: Basic Theming with Zen and CSS](http://drupalonlinetraining.com/youtube/linwclark/drupal-7-basic-theming-zen-and-css)