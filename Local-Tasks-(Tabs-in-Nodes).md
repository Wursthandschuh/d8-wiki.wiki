```php
function my_module_local_tasks_alter(&$local_tasks) {
  // Array of <tasks> you want to sth. with
  $tasks = [
    '<task>',
  ];

  foreach ($tasks as $task) {
    // remove tasks -> not shown anymore in view
    unset($local_tasks[$task]);
  }

  // route to e.g. node which displays tab
  $local_tasks['<task-2>']['base_route'] = 'entity.node.canonical';
  // parent_id == null -> tab ist not nested
  $local_tasks['<task-2>']['parent_id'] = null;
}
```