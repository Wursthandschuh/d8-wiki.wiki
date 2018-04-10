# Rendering something with backend theme
```class RouteSubscriber extends RouteSubscriberBase {
 protected function alterRoutes(RouteCollection $collection) {
   if ($route = $collection->get('<route>')) {
     $route->setOption('_admin_route', TRUE);
   }
 }
```