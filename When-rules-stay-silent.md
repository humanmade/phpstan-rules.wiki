# When a rule stays silent

These rules only report what they can prove. They say nothing when:

- the hook name or route is built at runtime, such as `'wp_ajax_' . $action`
- the callback can't be resolved to one function or method
- the handler is in code that PHPStan isn't analysing
- the handler, or a function it calls directly, calls something PHPStan can't follow, such as a method on a `mixed` value or a function from a plugin that isn't installed

WordPress core functions, PHP built-ins and code under `vendor/` count as known code that makes no checks.

"Reaches a check" is not the same as "enforces a check". A handler passes if it calls `current_user_can()` anywhere on its path, even if it ignores the result or checks after it writes.

Writes count anywhere on the path too. A handler that only reads, but calls a helper that caches its result with `update_option()`, counts as writing.
