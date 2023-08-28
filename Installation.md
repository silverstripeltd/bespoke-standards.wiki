> 💡 Note: this only needs to be done once. And may already have been done on your project  

## Steps
1. import dependency with composer require
```shell
composer require --dev silverstripeltd/bespoke-standards
```

2. ensure `slevomat/coding-standard` is removed from your projects dependencies.
```shell
composer remove --dev slevomat/coding-standard
```

3. Update the associated scripts in the `composer.json`'s `script` section to use the new commands  
Be mindful of all references you might need to update (i.e. circleCI configs, script that reference others, etc)   
Your final file may look something like the one below
```json
{
  "scripts": {
      "silverstripe-standards": [
          "@php-lint",
          "@php-cs",
          "yarn lint",
          "yarn prettier:check"
      ],
      "php-lint": "bespoke-phplint",
      "php-cs": "bespoke-phpcs",
      "phpcbf": "bespoke-phpcbf",
      "php-cs-fix": "@phpcbf",
  }
}