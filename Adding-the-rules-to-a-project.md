# Adding the rules to a project

You don't need to use PHPStan already. You can run only these rules, without a PHPStan level, so you get no other errors and need no baseline to start.

## Install

```sh
composer require --dev humanmade/phpstan-rules
```

This also installs PHPStan and the WordPress stubs.

If your `composer.json` sets `config.platform.php` lower than 8.2, Composer won't install the package. Put it in its own folder instead, such as `tools/phpstan/composer.json`:

```json
{
	"require-dev": {
		"humanmade/phpstan-rules": "^0.1"
	}
}
```

Run `composer install` in that folder, and use `tools/phpstan/vendor/...` in place of `vendor/...` below. The rules don't need your project's own dependencies to be installed.

## Run only these rules

Add `phpstan-hm.neon` at the root of the project:

```neon
includes:
	- vendor/humanmade/phpstan-rules/extension.neon

parameters:
	customRulesetUsed: true
	reportUnmatchedIgnoredErrors: false
	paths:
		- content/plugins/example-plugin
		- content/themes/example-theme
	excludePaths:
		analyseAndScan:
			- '*/vendor/*'
			- '*/node_modules/*'
```

- `customRulesetUsed: true` runs only the rules your config adds, with no PHPStan level.
- `reportUnmatchedIgnoredErrors: false` stops PHPStan from reporting `@phpstan-ignore` comments that are already in the code, because the errors they ignore don't run.
- List the plugins and themes you wrote. Leave out third-party plugins, even ones committed to the repo.
- If the project uses [phpstan/extension-installer](https://github.com/phpstan/extension-installer), leave out `includes`. The installer adds the rules for you, and also adds the rules of `szepeviktor/phpstan-wordpress`.

Then run:

```sh
vendor/bin/phpstan analyse -c phpstan-hm.neon --memory-limit=1G
```

PHPStan's default memory limit is too low for most projects.

## Add it to CI

Start with the job reporting findings without failing the build. The errors show up as notes on the pull request.

```yaml
  phpstan-hm:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          coverage: none
      - run: composer install --no-progress --no-interaction
      - run: vendor/bin/phpstan analyse -c phpstan-hm.neon --memory-limit=1G --error-format=github --no-progress
        continue-on-error: true
```

The job's PHP version doesn't need to match the site's, because PHPStan only reads the code.

When every finding is fixed, or accepted with a `@phpstan-ignore` comment that says why, remove `continue-on-error` and make the job a required check.

## When the project already uses PHPStan

Install the package, and add the `includes` line to your `phpstan.neon` if you don't use extension-installer. The rules run at every level. You don't need a second config file.
