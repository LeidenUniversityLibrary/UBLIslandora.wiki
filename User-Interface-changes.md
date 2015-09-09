Deze aanpassing zorgt voor de volgende aanpassingen in de user interface:

 - in grid view alleen de eerste 5 regels tonen van het label van een item
 - bij manage item alleen het stuk van het label tonen dat past binnen de breedte van de pagina

### Installatie

Plaats onderstaande bestanden in de directory 'ubl_ui_changes' in de directory modules van de betreffende Drupal site.

Vergeet niet de module hierna te activeren binnen de Drupal site via admin/modules

### Bestanden

De onderstaande bestanden en directories moeten binnen ubl_ui_changes worden aangemaakt:

#### css

##### ubl_ui_changes.css


    /*
     * limit the number of lines per object displayed in grid view
     */
    
    dd.islandora-basic-collection-caption A {
      display: block;
      /* Fallback for non-webkit */
      display: -webkit-box;
      height: 112px; // font-size * line-height * -webkit-line-clamp
      /* Fallback for non-webkit */
      margin: 0 auto;
      font-size: 16px;
      line-height: 1.4;
      -webkit-line-clamp: 5;
      -webkit-box-orient: vertical;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    

#### js

##### ubl_ui_changes.js


    jQuery(document).ready(function() {
    /**
     ** lvs: shorten overlay-title
     **/
      var overlayOrigTitleText;
    
      var overlayTitleShortner = function() {
        var overlayTitleElem = jQuery('#overlay-title');
        if (overlayTitleElem.length == 0) {
          return;
        }
        if ( ! overlayOrigTitleText) {
          overlayOrigTitleText = overlayTitleElem.text();
        }
        var margin = 50;
        var overlayTabs = jQuery('#overlay-tabs');
        if (overlayTabs.length == 0) {
          return;
        }
        var overlayTitleText = overlayOrigTitleText;
        overlayTitleElem.text(overlayTitleText);
        while (overlayTitleText.length > 10 && ((overlayTitleElem.offset().left + overlayTitleElem.width()) > (overlayTabs.offset().left - margin))) {
          overlayTitleText = overlayTitleText.slice(0,-10) + '...';
          overlayTitleElem.text(overlayTitleText);
        }
      };
    
      jQuery(window).resize(overlayTitleShortner);
      overlayTitleShortner();
    })
    
#### ubl_ui_changes.info
    
    name = User Interface Changes
    description = Various user interface changes
    package = UBL
    version = "7.x-1.x-dev"
    core = "7.x"
    
    files[] = ubl_ui_changes.module
    scripts[] = js/ubl_ui_changes.js
    stylesheets[all][] = css/ubl_ui_changes.css


#### ubl_ui_changes.module

    <?php
    
    /**
     * @file
     * ubl_ui_changes module.
     *
     */
