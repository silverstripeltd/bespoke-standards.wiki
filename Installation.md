> 💡 Note: this only needs to be done once. And may already have been done on your project  

## Steps

1. ensure `slevomat/coding-standard` and `php-parallel-lint/php-parallel-lint` are removed from your projects dependencies.
```shell
composer remove --dev slevomat/coding-standard
composer remove --dev php-parallel-lint/php-parallel-lint
```

2. import dependency with composer require
```shell
composer require --dev silverstripeltd/bespoke-standards
```


3. Update the associated scripts in the `composer.json`'s `script` section to use the new commands  
Be mindful of all references you might need to update (i.e. circleCI configs, script that reference others, etc)   
Your final file may look something like the one below
```json
{
  "scripts": {
      "silverstripe-standards": [
          "@php-lint",
          "@phpcs",
          "yarn lint",
          "yarn prettier:check" // if you have prettier etc
      ],
      "php-lint": "bespoke-phplint",
      "phpcs": "bespoke-phpcs",
      "phpcbf": "bespoke-phpcbf",
      "phpcs-fix": "@phpcbf",
  }
}
```

4. Remove your root level `phpcs.xml` if it exists and start using the Silverstripe Bespoke Standards 🎉 

If there are standards you wish to keep, or its too large of a change in one go read the [Overriding rulesets](https://github.com/silverstripeltd/bespoke-standards/wiki/Overriding-rulesets) page to learn about more.
