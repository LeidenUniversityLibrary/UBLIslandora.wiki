Deze aanpassing voegt een nieuwe actie toe aan de Islandora Batch queue voor een specifieke set, namelijk het verwijderen (purge) van alle items in deze set.
Dit is handig als een bepaalde importeer actie mis is gegaan.

### Installatie

Plaats onderstaande bestanden in de directory 'ubl_batch_queue_purge_items' in de directory modules van de betreffende Drupal site.

Vergeet niet de module hierna te activeren binnen de Drupal site via admin/modules

### Bestanden

De onderstaande bestanden en directories moeten binnen ubl_batch_queue_purge_items worden aangemaakt:

#### includes

##### purge.inc

    <?php
    
    function islandora_batch_set_purge_items_page_callback($id, $management = FALSE) {
      return drupal_get_form('islandora_batch_purge_set_form', $id, $management);
    }
    
    function islandora_batch_purge_set_form($form, &$form_state, $id, $management) {
      form_load_include($form_state, 'inc', 'islandora_batch', 'includes/menu');
      return confirm_form(
        $form,
        t('Are you sure you want to purge all the items in the set "@set"?', array(
          '@set' => $id,
        )),
        $management ? "admin/reports/islandora_batch_queue/$id" : "islandora_batch/reports/queue/$id"
      );
    }
    
    function islandora_batch_purge_set_form_submit(&$form, &$form_state) {
      module_load_include('inc', 'islandora_batch', 'includes/db');
      list($id, $management) = $form_state['build_info']['args'];
      
      /* what items to purge */
      $purged = 0;
      $operations = array();
      $itemids = islandora_batch_get_queued_items_for_set($id);
      foreach ($itemids as $itemid) {
        $operations[] = array('islandora_batch_purge_single_item_operation',array($itemid));
        $purged++;
      }
    
      $batch = array(
        'finished' => 'islandora_batch_purge_set_finished',
        'progress_message' => t('Time elapsed: @elapsed <br/>Estimated time remaining @estimate.'),
        'error_message' => t('An error has occurred.'),
        'title' => format_plural($purged, 'Purging 1 item.', 'Purging @count items.'),
        'file' => drupal_get_path('module', 'ubl_batch_queue_purge_items') . '/includes/purge.inc',
        'operations' => $operations,
      );
    
      $form_state['redirect'] = array(
        $management ? 'admin/reports/islandora_batch_sets' : 'islandora_batch/reports/set',
      );
    
      batch_set($batch);
    
    }
    
    function islandora_batch_purge_single_item_operation($itemid, &$context) {
      if ($object = islandora_object_load($itemid)) {
        $context['message'] = t('Purging item with id @pid', array('@pid' => $itemid));
    
        $repository = $object->repository;
        $repository->purgeObject($object);
    
        $context['results'][] = $itemid;
      }
      else {
        $context['message'] = t('Item with id @pid already purged', array('@pid' => $itemid));
      }
    }
    
    function islandora_batch_purge_set_finished($success, $results, $operations) {
      if ($success) {
        drupal_set_message(format_plural(count($results), 'Purged 1 item.', 'Purged @count items.'));
      }
      else {
        $error_operation = reset($operations);
        $message = t('An error occurred while processing %error_operation with arguments: @arguments', array(
          '%error_operation' => $error_operation[0],
          '@arguments' => print_r($error_operation[1], TRUE)));
        drupal_set_message($message, 'error');
      }
    }
    
#### README.md

    ubl_batch_queue_purge_items
    ===========================
    
    Batch Queue purge items
    
    This module adds a 'purge all items'-action to the batch queue set of Islandora.
    In this way, one can easily delete an import action that has gone awry.
    
#### ubl_batch_queue_purge_items.info

    name = Batch queue purge items
    description = Adds an option in the batch queue to purge all items of a specific set
    package = UBL
    version = "7.x-1.x-dev"
    core = "7.x"
    
    files[] = ubl_batch_queue_purge_items.module
    

#### ubl_batch_queue_purge_items.module

    <?php
    
    /**
     * @file
     * ubl_batch_queue_purge_items
     *
     */
    
    /**
     * Implements hook_menu().
     */
    function ubl_batch_queue_purge_items_menu() {
      $items = array();
    
      $set_purge_base = array(
        'page callback' => 'islandora_batch_set_purge_items_page_callback',
        'access callback' => 'islandora_batch_set_access',
        'file' => 'includes/purge.inc',
      );
      $items['islandora_batch/reports/queue/%islandora_batch_set/purge_items'] = $set_purge_base + array(
        'title' => 'Purge all items',
        'page arguments' => array(3, FALSE),
        'access arguments' => array(3),
        'type' => MENU_LOCAL_ACTION,
        'weight' => 999,
      );
      $items['admin/reports/islandora_batch_queue/%islandora_batch_set/purge_items'] = $set_purge_base + array(
        'title' => 'Purge all items',
        'page arguments' => array(3, TRUE),
        'access arguments' => array(3),
        'type' => MENU_LOCAL_ACTION,
        'weight' => 999,
      );
    
      return $items;
    }
    