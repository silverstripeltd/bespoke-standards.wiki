Silverstripe Backend Standards for the Bespoke Squads.  
This package contains some tools and a predefined ruleset that we use in our Silverstripe Bespoke teams

This package also utilises the following third-party tools:
* [PHP Parallel Lint](https://github.com/php-parallel-lint/PHP-Parallel-Lint)
* [Slevomat Coding Standard](https://github.com/slevomat/coding-standard)

# What is the Goal of this module? 🏆
Simply put, this module aims to centralize, maintain and handle all the details relating to coding standards for the Silverstripe Bespoke teams.

A fully implemented code base will have no specifics about coding standards present within it.

Currently, this is focusing on PHP with a Silverstripe framework in mind.

This may change in the future. 🚀


# A note for Silverstripe staff
> ⚠️ If you're a Silvertripe staff member and looking to add this to an existing project please check out the details on confluence for specific instructions



# Usage 🛸

These scripts are as follows:

##### Check if the code complies with the Silverstripe Bespoke Coding Standards.

```shell
vendor/bin/bespoke-phpcs
```

##### Fix errors automatically, where possible. (using `phpcbf` under the hood)
```shell
vendor/bin/bespoke-phpcbf
```

##### Check the syntax of PHP files.

```shell
vendor/bin/bespoke-lint
```


In most cases, these will already be configured (See [installation](https://github.com/silverstripeltd/bespoke-standards/wiki/Installation) for an example) in the `composer.json` scripts area and can be run as per the table below.

| type           | code sniff   | code fix   | code lint   |
|--------------------|-----------------------|---------------------------|-------------------------|
| raw command           | `vendor/bin/bespoke-phpcs`   | `vendor/bin/bespoke-phpcbf`   | `vendor/bin/bespoke-lint`   |
| composer equivalent | `composer run phpcs` | `composer run phpcbf`  | `composer run php-lint` |


## Overriding the ruleset here ⛔️
We strongly advise against doing this, but there may be situations where you will need to.

This can be done by creating a `phpcs.xml` in your project directory with the following structure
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

Consider when you're thinking about overriding something, why? Is it a new slevomat sniff that's turned up? Should the Silverstripe Bespoke Coding Standards update and handle this?

Open an [issue](https://github.com/silverstripeltd/bespoke-standards/issues) to discuss or [PR](https://github.com/silverstripeltd/bespoke-standards/pulls) to fix it

# Maintainers 🤓
- Silverstripers! 💖 (That's you if you're reading this!)


# Updates and PR guidelines 💞
* Anyone is welcome to contribute to the package and open Pull Request.
* Pull requests will only be approved by a Principal Dev/Tech Leads
