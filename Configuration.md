# Configuration

Add your own check helpers so the rules can see them. Lists in NEON merge with the defaults:

```neon
parameters:
	hmPhpstan:
		requestHandlers:
			capabilityChecks:
				- 'Example\Auth\require_admin'
				- 'Example\Auth::require_capability'
			nonceChecks:
				- 'Example\Security\verify_request'
			writeFunctions:
				- 'Example\Store\save'
			inputWriteHooks:
				- save_post
				- save_post_*
				- edit_post
```

| Parameter | Default |
|---|---|
| `alwaysCapabilityHooks` | `wp_ajax_*`, `admin_post_*` |
| `publicHooks` | `wp_ajax_nopriv_*`, `admin_post_nopriv_*`, `init`, `wp_loaded`, `parse_request`, `wp`, `template_redirect` |
| `inputWriteHooks` | `admin_init` |
| `capabilityChecks` | `current_user_can`, `user_can`, `current_user_can_for_site`, `current_user_can_for_blog`, `author_can`, `is_super_admin`, `WP_User::has_cap` |
| `nonceChecks` | `wp_verify_nonce`, `check_admin_referer`, `check_ajax_referer` |
| `writeFunctions` | Option, meta, post, term, user and comment writes, file writes, `wp_mail()` and `wp_remote_post()`. See `rules.neon` for the full list. `$wpdb->insert()`, `update()`, `delete()` and `replace()` always count. `$wpdb->query()` counts unless its SQL is a known `SELECT`, `SHOW`, `DESCRIBE` or `EXPLAIN`. |

Turn a rule off with its identifier:

```neon
parameters:
	ignoreErrors:
		- identifier: hm.requestHandler.missingNonce
```

To accept one finding, add `// @phpstan-ignore hm.restRoute.publicWrite` on the line above, with a note that says how the route is protected.

Rules that join data across files run only when PHPStan analyses the whole project, not when you analyse a single file.
