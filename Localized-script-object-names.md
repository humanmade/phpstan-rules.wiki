# wp_localize_script() object names must be unique

Identifier: `hm.localizeScript.duplicateObjectName`

```php
wp_localize_script( 'theme-main', 'themeVars', [ 'nonce' => wp_create_nonce( 'contact' ) ] );
wp_localize_script( 'theme-counter', 'themeVars', [ 'locale' => get_locale() ] );
```

Each call prints `var themeVars = {...}` before its script. The second one replaces the first, so the main script loses its nonce. The rule compares calls in the same function, method or closure. Calls in different functions often run on different pages, such as admin and front end, so it doesn't compare them.
