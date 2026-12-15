# Human Made PHPStan rules

These pages describe each rule in [humanmade/phpstan-rules](https://github.com/humanmade/phpstan-rules): what it finds, why, and how to configure it. Install instructions are in the [README](https://github.com/humanmade/phpstan-rules#readme).

## Rules

| Identifier | Finds |
|---|---|
| [`hm.requestHandler.missingCapability`](Request-handler-capability-checks) | A request handler that never checks the user's capability |
| [`hm.requestHandler.missingNonce`](Request-handler-nonce-checks) | A request handler that writes data but never checks a nonce |
| [`hm.restRoute.missingPermissionCallback`](REST-route-permission-callbacks) | A REST route with no `permission_callback` |
| [`hm.restRoute.publicWrite`](REST-route-permission-callbacks) | A REST route that accepts writes but lets anyone call it |
| [`hm.localizeScript.duplicateObjectName`](Localized-script-object-names) | Two scripts that share a `wp_localize_script()` object name |

## Using the rules

- [Adding the rules to a project](Adding-the-rules-to-a-project): run only these rules, without a PHPStan level, and add them to CI.
- [Configuration](Configuration): add your own check helpers, opt in to more hooks, and turn rules off.
- [When rules stay silent](When-rules-stay-silent): what the rules can't prove, and so don't report.
