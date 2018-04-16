my_module/src/Routing/myRouteSubscriber.php

```php
use Drupal\Core\Routing\RouteSubscriberBase;
use Symfony\Component\Routing\RouteCollection;

class myRouteSubscriber extends RouteSubscriberBase {

  protected function alterRoutes(RouteCollection $collection) {

    if ($route = $collection->get('<route>')) {
      $defaults = $route->getDefaults();
      $defaults['_form'] = ... ;
      $route->setDefaults($defaults);
    }
  }

}
```