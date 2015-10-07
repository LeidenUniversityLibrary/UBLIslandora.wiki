Deze aanpassing zorgt ervoor dat bij elk Islandora item een persistent url knopje getoond wordt achter het label.
Als hier op geklikt wordt, kan de gebruiker een persistente url naar het betreffende item bemachtigen.

### Installatie

Plaats onderstaande bestanden in de directory 'ubl_show_persistent_url' in de directory modules van de betreffende Drupal site.

Vergeet niet de module hierna te activeren binnen de Drupal site via admin/modules

### Bestanden

De onderstaande bestanden en directories moeten binnen ubl_show_persistent_url worden aangemaakt:

#### css

##### ubl_show_persistent_url.css

    #page-title > A.ublpersistentbutton {
      background-color: white;
      font-size: 40%;
      padding: 5px;
      border: solid black 1px;
      margin-left: 15px;
      position: relative;
      top: -5px;
      text-decoration: none;
      font-weight: lighter;
      -webkit-border-radius: 4px;
      -moz-border-radius: 4px;
      border-radius: 4px;
      white-space: nowrap;
    }
    
    #page-title > A.ublpersistentbutton:hover {
      text-decoration: none;
    }

#### js

##### ubl_show_persistent_url.js

    jQuery(document).ready(function() {
      var pagetitle = jQuery('#page-title');
      var button = jQuery(pagetitle).find('.ublpersistentbutton');
      if (pagetitle && button) {
        var title = button.data('title');
        if (title) {
          button.html(title);
        }
        button.click(function (e) {
          var url = jQuery(this).attr('href');
          prompt('Copy / paste the URL below',url);
          e.preventDefault();
        }); 
      }
    })
    
#### README.md

    ubl_show_persistent_url
    =======================
    
    Show persistent URL
    
    This module will show a button near the title of an islandora object. When the user presses the button, 
    it gives the persistent URL of that object.


#### ubl_show_persistent_url.info
    
    name = Show persistent url
    description = Shows a button near the title of the islandora object that when pressed gives the user a persistent url to the object.
    package = UBL
    version = "7.x-1.x-dev"
    core = "7.x"
    
    files[] = ubl_show_persistent_url.module
    scripts[] = js/ubl_show_persistent_url.js
    stylesheets[all][] = css/ubl_show_persistent_url.css    

#### ubl_show_persistent_url.module
    
    <?php
    
    /**
     * @file
     * ubl_show_persistent_url module.
     *
     */
    
    /**
     * Alter display output after it has been generated.
     *
     * @param AbstractObject $object
     *   A Tuque AbstractObject being operated on.
     * @param array $rendered
     *   The array of rendered views.
     */
    
    function ubl_show_persistent_url_islandora_view_object_alter(&$object, &$rendered) {
      if ($object) {
        $title = drupal_get_title();
        $label = t('persistent url');
        $url = $_SERVER['REQUEST_SCHEME'] . '://' . $_SERVER['HTTP_HOST'] . "/islandora/object/" . $object->id;
        $class = "ublpersistentbutton";
        $title .= " <A href=\"$url\" class=\"$class\" data-title=\"$label\"></A>";
        drupal_set_title($title, PASS_THROUGH);
      }
    }
    
