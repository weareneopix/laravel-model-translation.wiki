## Installation

You can install the package via composer:

``` bash
composer require we-are-neopix/laravel-model-translation
```

This will download and install the package. The package supports Laravel's automatic package discovery, so the package's service provider will be 
automatically registered.

After installing via Composer, you should publish the configuration file using this command:

```bash
php artisan vendor:publish --provider="WeAreNeopix\LaravelModelTranslation\ModelTranslationServiceProvider" --tag=config
```

This will copy the `translation.php` configuration file to your `config` folder.

## Configuration

After publishing the configuration file, your `config` directory will contain a `translation.php` file with the following contents:

```php
return [

        /*
         * The default driver to be used.
         * Out of the box, Laravel Model Translation comes with the 'mysql' and 'json' drivers
         */
        'driver' => 'json',

        /*
         * The configuration for the 'json' Laravel Model Translation driver.
         */
        'json' => [

            /*
             * The path where the translation JSONs should be stored
             */
            'base_path' => storage_path('app/translations')

        ],

        /*
         * The configuration for the 'mysql' Laravel Model Translation driver.
         * Only change this if you alter the migration published with the package.
         */
        'mysql' => [

            /*
             * The name of the table in which the translations are stored.
             */
            'table' => 'translations'
        ]
    ];
```

The package is preconfigured to use the `json` driver, and no additional setup is needed for it to work. This driver works immediately after installation.
However, you are free to change the default driver to `mysql` or any of your extensions. Detailed explanation on extensions can be found later in this document.

**Note:** further MySQL setup instructions are provided in the drivers section
