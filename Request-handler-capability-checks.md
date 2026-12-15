# Request handlers must check capabilities

Identifier: `hm.requestHandler.missingCapability`

```php
add_action( 'wp_ajax_reindex', [ self::class, 'reindex' ] );

public static function reindex() {
	check_ajax_referer( 'reindex' );
	// Any logged-in user, including a subscriber, gets here.
	self::rebuild( sanitize_key( $_POST['post_type'] ) );
}
```

A nonce proves that the request came from your page. It does not prove that the user is allowed to do the action. An AJAX or `admin_post` handler needs a capability check as well.

The rule checks these handlers:

- `wp_ajax_{action}` and `admin_post_{action}`. It skips the `nopriv` versions, and it skips an action that is also registered as `nopriv`, because that action is public on purpose. It also skips six core hooks that only share the prefix, because core fires them itself: `admin_post_thumbnail_html`, `admin_post_thumbnail_size`, `wp_ajax_cropped_attachment_id`, `wp_ajax_cropped_attachment_metadata`, `wp_ajax_crop_image_pre_save` and `wp_ajax_menu_quick_search_args`.
- `admin_init`. It checks this hook only when the handler reads request input (`$_POST`, `$_GET`, `$_REQUEST`, `$_FILES`, `filter_input()` or `php://input`) and writes data. `admin_init` also runs for logged-out requests to `admin-ajax.php`, so a handler there without a check can be run by anyone.

You can add `save_post`, `save_post_{post_type}` and `edit_post` to `inputWriteHooks`, as shown on the [Configuration](Configuration) page. They are off by default because when a post is saved from the editor, WordPress has already checked the nonce and the `edit_post` capability. The rule still finds meta-box handlers that skip WordPress's guidance to check both.

It also skips a handler that a public hook runs too, for example a function that `template_redirect` also calls to serve the same export publicly. The public hooks are the `nopriv` hooks, including the bare `admin_post_nopriv`, `init`, `wp_loaded`, `parse_request`, `wp` and `template_redirect`.

The handler passes when it calls `current_user_can()`, or a similar function, itself or in any function it calls. Checks inside closures the handler runs count too, but not closures it only registers as callbacks with `add_action()` or `add_filter()`. Checks in a subclass that overrides a method the handler calls also count. So does a check made earlier in the function that registers the hook, such as `if ( ! current_user_can( 'manage_options' ) ) { return; }` before the `add_action()` call. The hook, the handler and the check can be in different files. Callbacks can be function names, `[ $this, 'method' ]`, `[ Foo::class, 'method' ]`, `'Foo::method'`, closures or first-class callables.

See also: [When rules stay silent](When-rules-stay-silent).
