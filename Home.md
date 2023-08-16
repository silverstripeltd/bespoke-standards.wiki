# Bespoke Backend Standards

Silverstripe Backend Standards for the Bespoke squads.  
This package contains some tools and a predefined ruleset that we use in our Silverstripe Bespoke teams

This package also utilizing the following third-party tools:
* [PHP Parallel Lint](https://github.com/php-parallel-lint/PHP-Parallel-Lint)
* [Slevomat Coding Standard](https://github.com/slevomat/coding-standard)

## What is the Goal of this module? 🥅
Simply put, this module aims to centralise, maintain and handle all the details relating to coding standards for the Silverstripe Bespoke teams.

A fully implemented code base will have no specifics about coding standards present within it.

Currently, this is focusing on PHP with a Silverstripe framework in mind.

This may change in the future. 🚀


## A note for Silverstripe staff
> ⚠️ If you're a Silvertripe staff member and looking to add this to an existing project please check out the details on confluence for specific instructions
---



## Usage 🛸

These scripts are as follows:

##### Check if the code complies with the Silverstripe Bespoke Coding Standards.

```shell
vendor/bin/bespoke-cs
```

##### Fix errors automatically, where possible. (using `phpcbf` under the hood)
```shell
vendor/bin/bespoke-cs-fix
```

##### Check the syntax of PHP files.

```shell
vendor/bin/bespoke-lint
```


##### In must cases these will already be configured (See [installation](https://github.com/silverstripeltd/bespoke-standards/wiki/Installation) for an example) in the `composer.json` scripts area and can be run as per the table below.

| type           | code sniff   | code fix   | code lint   |
|--------------------|-----------------------|---------------------------|-------------------------|
| raw command           | `vendor/bin/bespoke-cs`   | `vendor/bin/bespoke-cs-fix`   | `vendor/bin/bespoke-lint`   |
| composer equivalent | `composer run php-cs` | `composer run php-cs-fix`  | `composer run php-lint` |


## Overriding the ruleset here ⛔️
We strongly advise against doing this, but there may be situations where you will need to.

This can be done with creating a `phpcs.xml` in your project directory with the following structure
```xml
<?xml version="1.0"?>
<ruleset name="{project-name}-coding-standards">
    <description>Coding standards for {project-name} - using the Silverstripe Bespoke Coding Standard</description>

    <rule ref="./vendor/silverstripeltd/bespoke-standards/phpcs.xml">
        <!-- Exclude anything you need to at a project level here -->

    </rule>

    <!-- Any further additional project specific additions can go here if needed -->
    <!-- Do note: rule > properties > property notation does not merge, you have to define the full details -->

</ruleset>
```

Consider when you're thinking about overriding something, why? Is it a new slevomat sniff thats turned up? Should the Silverstripe Bespoke Coding Standards update and handle this?

Open an [issue](https://github.com/silverstripeltd/bespoke-standards/issues) to discuss or [PR](https://github.com/silverstripeltd/bespoke-standards/pulls) to fix it

## Custom Silverstripe sniffs ✨
- `Silverstripe.Sniffs.Extension.DisallowOwnerPropertySniff`

## Maintainers 🤓
- Silverstripers! 💖


## Updates and PR guidelines 💞
* Anyone is welcome to contribute to the package and open Pull Request.
* Pull requests will only be approved by a Principal Dev/Tech Leads


## Links 🔗
* [Updating an existing project to use this module](https://github.com/silverstripeltd/bespoke-standards/wiki/Updating-an-existing-project)
* How to create a custom sniff – Coming soon
* [License](./LICENSE)
