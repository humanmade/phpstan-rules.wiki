# Request handlers that write must check a nonce

Identifier: `hm.requestHandler.missingNonce`

```php
add_action( 'admin_post_example_save', 'example_save' );

function example_save() {
	if ( ! current_user_can( 'manage_options' ) ) {
		wp_die();
	}
	// No nonce, so another site can make an admin's browser send this request.
	update_option( 'example', sanitize_text_field( $_POST['example'] ) );
}
```

This rule checks the same handlers as the capability rule, but only when the handler writes data. WPCS's `WordPress.Security.NonceVerification` sniff also looks for nonces. That sniff only sees one function, so it can't see a nonce checked in a helper. This rule can.

It follows the hook, the handler and its calls the same way as the [capability rule](Request-handler-capability-checks).

See also: [When rules stay silent](When-rules-stay-silent).
