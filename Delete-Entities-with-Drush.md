```
drush eval '$nids = \Drupal::entityQuery('<entity_type>')->execute();
$storage = Drupal::entityTypeManager()->getStorage('<entity_type>');
$e = $storage->loadMultiple($nids);
$storage->delete($e);'
```