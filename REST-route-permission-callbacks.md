# REST routes need a permission callback

Identifiers: `hm.restRoute.missingPermissionCallback` and `hm.restRoute.publicWrite`

```php
register_rest_route( 'example/v1', '/items', [
	'methods'             => WP_REST_Server::CREATABLE,
	'callback'            => __NAMESPACE__ . '\\create_item',
	'permission_callback' => '__return_true',
] );
```

`hm.restRoute.missingPermissionCallback` reports a route with no `permission_callback`. WordPress then lets anyone call the route, and it only logs a notice.

`hm.restRoute.publicWrite` reports a route that accepts `POST`, `PUT`, `PATCH` or `DELETE` when its permission callback always returns `true`. That includes `'__return_true'`, `fn () => true`, and a closure that only returns `true`. It also includes a callback that calls `wp_send_json_error()` to stop the request and otherwise returns `true`. Return `false` or a `WP_Error` from the permission callback instead. A public read route is fine.

Routes whose options are built at runtime, or merged from variables, are skipped, because the rule can't see the final array.
