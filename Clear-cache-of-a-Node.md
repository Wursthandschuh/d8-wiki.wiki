```php
function my_module_clear_cache($entity) {
  // gets id of node entity
  if($id = $entity->id()) {
    $tags = ['node:' . $id];
    Cache::invalidateTags($tags);
  }
}
```