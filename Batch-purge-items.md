Deze aanpassing voegt twee nieuwe acties toe:

- aan de Islandora Batch queue voor een specifieke set, namelijk het verwijderen (purge) van alle items in deze set. Dit is handig als een bepaalde importeer actie mis is gegaan.
- aan collectie zodat alle items met een bepaalde content model verwijderd kunnen worden

### Installatie

Plaats onderstaande bestanden in de directory 'ubl_batch_purge_items' in de directory modules van de betreffende Drupal site.

Vergeet niet de module hierna te activeren binnen de Drupal site via admin/modules

### Bestanden

De onderstaande bestanden en directories moeten binnen ubl_batch_purge_items worden aangemaakt:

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
        'file' => drupal_get_path('module', 'ubl_batch_purge_items') . '/includes/purge.inc',
        'operations' => $operations,
      );
    
      $form_state['redirect'] = array(
        $management ? 'admin/reports/islandora_batch_sets' : 'islandora_batch/reports/set',
      );
    
      batch_set($batch);
    
    }
    
    function islandora_batch_delete_single_item_operation($itemid, AbstractObject $collection, &$context) {
      if ($object = islandora_object_load($itemid)) {
        module_load_include('inc', 'islandora_basic_collection', 'includes/utilities');
    
        $context['message'] = t('Deleting item with id @pid', array('@pid' => $itemid));
    
        $other_parents = islandora_basic_collection_get_other_parents($object, $collection);
        // If only one parent, delete the object.
        if (empty($other_parents)) {
          islandora_delete_object($object);
        }
        else {
          // If more than one parent, only remove parent relationship.
          islandora_basic_collection_remove_from_collection($object, $collection);
        }
    
        $context['results'][] = $itemid;
      }
      else {
        $context['message'] = t('Item with id @pid already deleted', array('@pid' => $itemid));
      }
    }
    
    function islandora_batch_delete_set_finished($success, $results, $operations) {
      ubl_batch_delete_purge_set_finished('Deleted', $success, $results, $operations);
    }
    
    function islandora_batch_purge_single_item_operation($itemid, &$context) {
      if ($object = islandora_object_load($itemid)) {
        $context['message'] = t('Purging item with id @pid', array('@pid' => $itemid));
    
        islandora_delete_object($object);
    
        $context['results'][] = $itemid;
      }
      else {
        $context['message'] = t('Item with id @pid already purged', array('@pid' => $itemid));
      }
    }
    
    function islandora_batch_purge_set_finished($success, $results, $operations) {
      ubl_batch_delete_purge_set_finished('Purged', $success, $results, $operations);
    }
    function ubl_batch_delete_purge_set_finished($verb, $success, $results, $operations) {
      if ($success) {
        drupal_set_message(format_plural(count($results), $verb.' 1 item.', $verb.' @count items.'));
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
    
    This module does two things:
    
     -  it adds a way to delete/purge all items of a specific content model
        from a collection
    
     -  adds a 'purge all items'-action to the batch queue set of Islandora.
        In this way, one can easily delete an import action that has gone awry.


    
#### ubl_batch_queue_purge_items.info

    name = Batch queue purge items
    description = Adds functionality to delete all items of a specific content model from a collection or to purge all items of a specific set in the batch queue
    package = UBL
    version = "7.x-1.x-dev"
    core = "7.x"
    
    files[] = ubl_batch_queue_purge_items.module
    

#### ubl_batch_queue_purge_items.module

    <?php
    
    /**
     * @file
     * ubl_batch_purge_items
     *
     */
    
    /**
     * Implements hook_menu().
     */
    function ubl_batch_purge_items_menu() {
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
    
    function ubl_batch_purge_items_islandora_basic_collection_build_manage_object(array $form_state, AbstractObject $object) {
      $form_state['manage_collection_object']['delete_items_by_model'] = array(
        '#id' => 'delete_items_by_model',
        '#group' => 'delete_items_by_model_group',
        '#access' => user_access(ISLANDORA_XACML_EDITOR_ADMINISTER_INHERITANCE_PERMISSION),
        '#type' => 'fieldset',
        '#title' => t('Delete members by model'),
        'form' => drupal_get_form('ubl_batch_purge_items_delete_items_by_model_form', $object),
      );
      $form_state['manage_collection_object']['delete_items_by_model']['form']['#submit'][] = 'ubl_batch_purge_items_delete_items_by_model_form_submit';
      return $form_state;
    }
    
    function ubl_batch_purge_items_delete_items_by_model_form(array $form, array &$form_state, AbstractObject $collection) {
      module_load_include('inc', 'islandora_basic_collection', 'includes/utilities');
      module_load_include('inc', 'islandora_generate_collection_datastreams', 'includes/utilities');
      module_load_include('inc', 'xml_form_builder', 'includes/db');
      module_load_include('inc', 'islandora_basic_collection', 'includes/manage_collection');
      $form_state['collection'] = $collection;
      $content_models = islandora_basic_collection_get_content_models_as_form_options(islandora_generate_collection_datastreams_get_child_content_models($collection));
      $content_model = islandora_generate_collection_datastreams_get_current_content_model($collection, $form_state);
      $form = array(
        '#action' => request_uri() . '#delete-items-by-model',
        'delete_items_by_model_wrapper' => array(
          '#prefix' => '<div id="delete-items-by-model-wrapper">',
          '#suffix' => '</div>',
          'content_model' => array(
            '#type' => 'select',
            '#title' => t('Content model to target'),
            '#options' => array('' => t('choose a content model')) + $content_models,
            '#ajax' => array(
              'callback' => 'islandora_generate_collection_datastreams_update_regenerate_metadata_list',
              'wrapper' => 'delete-items-by-model-wrapper',
              'effect' => 'fade',
              'event' => 'change',
              'progress' => array('type' => 'throbber'),
            ),
          ),
          'delete_type' => array(
            '#type' => 'select',
            '#title' => t('How to delete'),
            '#options' => array(
                'do nothing' => t('choose a value'),
                'think before act' => t('- Think before you continue!!! -'),
                'are you sure 1' => t('- Are you sure you want to delete so many items? -'),
                'delete' => t('delete from this collection, but purge if not in another collection'),
                'are you sure 2' => t('- The items will be deleted without any way to undo this -'),
                'purge' => t('purge objects from repository'),
                'are you sure 3' => t('- last chance to change your mind... -'),
              ),
          ),
          'submit_all' => array(
            '#type' => 'submit',
            '#value' => t('Delete objects'),
          ),
        ),
      );
      return $form;
    }
    
    function ubl_batch_purge_items_delete_items_by_model_form_validate(array $form, array &$form_state) {
      if (isset($form_state['clicked_button'])) {
        if (empty($form_state['values']['content_model'])) {
          form_set_error('content_model',t('You did not read carefully!'));
          drupal_set_message(t('Please select the content model of the items you want to delete.'),'error');
          drupal_set_message(t('Be careful!! This can delete a lot of items!'),'error');
        }
        $deletetype = $form_state['values']['delete_type'];
        if ($deletetype != 'delete' && $deletetype != 'purge') {
          form_set_error('delete_type',t('You did not read carefully!'));
          drupal_set_message(t('Please select the way you want to delete items.'),'error');
          drupal_set_message(t('Be careful!! This can delete a lot of items!'),'error');
        }
      }  
    }
    
    function ubl_batch_purge_items_delete_items_by_model_form_submit(array $form, array &$form_state) {
      $col = $form_state['collection'];
      $type = 'manage'; 
      $cmodel = $form_state['values']['content_model'];
      /* what items to purge */
      $purged = 0;
      $operations = array();
      list($count,$colobjs) = islandora_basic_collection_get_member_objects($col,-1,-1,$type,$cmodel);
    
      $deletetype = $form_state['values']['delete_type'];
      if ($deletetype == 'delete') {
        foreach ($colobjs as $colobj) {
          $itemid = $colobj['object']['value'];
          $operations[] = array('islandora_batch_delete_single_item_operation',array($itemid,$col));
          $purged++;
        }
      }
      else if ($deletetype == 'purge') {
        foreach ($colobjs as $colobj) {
          $itemid = $colobj['object']['value'];
          $operations[] = array('islandora_batch_purge_single_item_operation',array($itemid));
          $purged++;
        }
      }
    
      $verb = ($deletetype == 'purge')?'Purging':'Deleting';
      $batch = array(
        'finished' => ($deletetype == 'purge')?'islandora_batch_purge_set_finished':'islandora_batch_delete_set_finished',
        'progress_message' => t('Time elapsed: @elapsed <br/>Estimated time remaining @estimate.'),
        'error_message' => t('An error has occurred.'),
        'title' => format_plural($purged, $verb.' 1 item.', $verb.' @count items.'),
        'file' => drupal_get_path('module', 'ubl_batch_purge_items') . '/includes/purge.inc',
        'operations' => $operations,
      );
    
      batch_set($batch);
    }


    