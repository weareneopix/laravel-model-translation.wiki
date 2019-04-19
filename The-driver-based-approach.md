## Driver-based approach

As mentioned previously, this package is implemented through a driver-based approach, meaning that it is architecture agnostic and can very easily be adapted to any permanent storage system you are using.
The idea of the package is to enhance Laravel's current syntax and expose API's for fluently storing model translations, but at the same time provide enough flexibility to be compatible with any architecture
and not impose any technologies nor dependencies.

As mentioned in the introduction, this package comes prepacked with two drivers, MySQL and JSON. As the names suggest, the MySQL driver employs a MySQL database for persistently storing translation, and the JSON 
driver stores the translations in JSON files in a predefined structure on the filesystem.

### The JSON driver

The JSON driver is the simplest one to use as it requires no setup whatsoever. It is preconfigured as the default driver, and after installing the package via Composer you may instantly inject the 
`WeAreNeopix\LaravelModelTranslation\Translates` trait into the models you want to make translatable and use it.  

By default, it will store the translation files and folders in your `storage/app/translations` directory, but you are free to change this setting in the configuration file.
It is advised that you do not stray from your `storage/app` folder when storing translations as this could provoke unnecessary implications, 
however if you know what you doing are there are no restrictions in the package that would stop you.  

```php
/*
 * The configuration for the 'json' Laravel Model Translation driver.
 */
'json' => [

    /*
     * The path where the translation JSON's should be stored
     */
    'base_path' => storage_path('app/translations'), // Specify your desired location on the filesystem here

    /*
    * Define whether you want to cache which models are available in which languages using the language-model JSON map.
    * This significantly reduces the execution time of the JSONTranslationDriver::getModelsAvailableInLanguage() method
    * and the inLanguage() scope that relies on the before-mentioned * The cost of this improvement is slightly slower write operations and a meagerly larger storage * however writing to the cache will be queued if you have a queue configured and the increase in storage requirement is negligible.
    */
    'cache' => true,

],
```

#### Caching the language-model map

The JSON driver stores JSON objects of translations named by the language the translation belongs to. The language files are located in a folder named after the identifier of the instance the model the translations belong to, and that folder is a subfolder of the model identifier that the instance belongs to, e.g. the class name.

If we had a `Model` called `WeAreNeopix\LaravelModelTranslation\Article` and its instance with the ID of 3, which was translated into English, Spanish and Swahili, this is what you translation storage tree would look like:

```bash
├── translation
│   ├── weareneopix-laravelmodeltranslation-article
│   │   ├── 3
│   │   │   ├── en.json
│   │   │   ├── es.json
│   │   │   ├── sw.json
```

This kind of filesystem structure makes deducing which models are available in a particular language complicated and expensive. To gather the mentioned piece of information, it is necessary that we iterate through all of the instances that have any translations and check whether they have a file for the requested language. This operation is costly both time and resource wise.

To avoid performing such a operation, it is possible to cache a map of all the models that are available in a particular language. This feature significantly reduces the time required for returning all the models available in a particular language at the price of slightly slower write operations, and a meagerly higher storage memory consumption. If you have a queue configured, the caching of the map will be handled asynchronously. 

This feature is enabled by default, but if you wanted to opt out you should simply change the `cache` option in the configuration file to false:

```php
/*
 * The configuration for the 'json' Laravel Model Translation driver.
 */
'json' => [

    /*
     * The path where the translation JSON's should be stored
     */
    'base_path' => storage_path('app/translations'), // Specify your desired location on the filesystem here

    /*
    * Define whether you want to cache which models are available in which languages using the language-model JSON map.
    * This significantly reduces the execution time of the JSONTranslationDriver::getModelsAvailableInLanguage() method
    * and the inLanguage() scope that relies on the before-mentioned * The cost of this improvement is slightly slower write operations and a meagerly larger storage * however writing to the cache will be queued if you have a queue configured and the increase in storage requirement is negligible.
    */
    'cache' => true, // <---Change this to false---

],
```

### The MySQL driver

The MySQL driver is simple to use and is really simple to setup in applications which already contain a MySQL database. Before using this driver you are required to publish and then run the migrations that come with this package.
To publish the migrations simply call the following command:

```bash
php artisan vendor:publish --provider="WeAreNeopix\LaravelModelTranslation\ModelTranslationServiceProvider" --tag=migrations
```

After running this command you should have a new migration in your migrations folder with this structure:

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateTranslationsTable extends Migration
{
    /**
     * Run the migrations and create the translations table.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('translations', function(Blueprint $table) {
            $table->increments('id');

            $table->string('language');
            $table->string('translatable_type');
            $table->string('translatable_id');

            $table->string('name');
            $table->string('value');
        });
    }

    /**
     * Reverse the migrations and drop the translations table.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('translations');
    }
}
```

It is highly advised that you **do not change the table structure** as that could potentially cripple the driver and make it non-functional. However, you are free to change the name of the table used for 
storing translations, but if you decide to do that you also have to input the same table name into the `config/translations.php` file.

```php
/*
         * The configuration for the 'mysql' Laravel Model Translation driver.
         * Only change this if you alter the migration published with the package.
         */
        'mysql' => [

            /*
             * The name of the table in which the translations are stored.
             */
            'table' => 'translations' // <--The name of the table goes here--
        ]
``` 

Of course, the final step of this process is to run the migrations.

After completing all of the steps above you are able to use your models as you would per the instructions above, and all the translations will be handled and will live happily in your database.


### Creating your own drivers

Creating a driver-based approach without a way to create and plug your own drivers in would be meaningless. With this package it is extremely easy to create, plugin and test your custom drivers.  

#### Implementing the contract

All that it takes to create your own driver is that you implement the `WeAreNeopix\LaravelModelTranslation\Contracts\TranslationDriver` contract and extend the 
`WeAreNeopix\LaravelModelTranslation\TranslationManager` with your shiny new translation driver.

All the methods the contract imposes are thoroughly described in the contract itself, but here is a list of the methods you need to implement:

+ `storeTranslationsForModel(Model $model, string $language, array $translations): bool`
    + This method is mostly used for testing purposes and as an internal helper method in some of the first-party drivers.
    This method needs to unconditionally store the provided translations for the provided language, without performing any checks.
    It should return `true` on success and `false` if it failed.
    
+ `getTranslationsForModel(Model $model, string $language): array`
    + This one returns an array of all the available translations in the provided language for the provided model.
    It needs to return an associative array where the keys are names of the translated attributes and the values are the translations themselves
    ```php
    [
        'title' => 'Title in English',
        'body' => 'Content of the article'
    ]
    ``` 
    
+ `getTranslationsForModels(Collection $models, string $language): array`
    + This one is a little tricky. It is meant to do the same as the previous method, but for multiple models. The point of this method is to avoid the N queries problem, but that may be impossible depending 
    on your architecture. Its return value is also required to be in this format:
    ```php
    [
        /*
        * The first level keys are ID's of the models they belong to
        * The second level keys are names of the translated attributes
        */
        1 => [
            'title' => 'Title in English'
        ],
        7 => [
            'title' => 'English Title'
        ]
    ]
    ```
+ `getAvailableLanguagesForModel(Model $model): array`
    + This methods returns an array of all the languages available for the provided model. If the model has at least a single translation
    in a particular language, that language should be part of the returned array. The array should be a simple array of language codes in the form of strings. 
    
+ `getModelsAvailableInLanguage(string $modelIdentifier, string $language): array`
    + This method is in a way opposite of the `getAvailableLanguagesForModel()` as it returns an array of ID's of all the model instances that have translations in the provided language.
    The first argument defines which model the returned instances should belong to. By default settings, this will be the fully qualified name of the model. The second argument defines the language
    returned instances should be available in.
    
+ `putTranslationsForModel(Model $model, string $language, array $translations): bool`
    + This method is meant for upserting translations for a designated model in the designated language. It is supposed to persistently store the provided translations and remove all other translations for the 
    provided model in the provided language. In other words, all the available translations for the provided model in the provided language should be those from the `$translations` parameter and no other.
    It should return `true` on success and `false` if it failed. 
    
+ `patchTranslationsForModel(Model $model, string $language, array $translations): bool`
    + This method should also perform an upsert-like operation, but unlike the previous one it should only affect the translations present in the `$translations` parameter. 
    It should only edit the ones present in both the parameter and the storage, and create the ones present in the parameter but not the storage, and not deal with any other translations.
    It should return `true` on success and `false` if it failed. 
    
+ `deleteAllTranslationsForModel(Model $model): bool`
    + This one is rather straightforward. It should simply delete all the translations available for the provided model instance.
    It should return `true` on success and `false` if it failed.
    
+ `deleteLanguagesForModel(Model $model, array $languages): bool`
    + This one is similar as the previous method, except that it constrains the deletion to the specified languages. Namely, this method should delete all the translations for the provided model in the provided language.
    It should return `true` on success and `false` if it failed. 

+ `deleteAttributesForModel(Model $model, array $attributes, string $language = null): bool`
    + This deletes only the particular attributes for the provided model. The attributes that should be deleted are present in the `$attributes` parameter in the form of an array with attribute names as strings.
    It should be possible to additionally constrain the deletion by passing in a language, in which case the method should still delete only the provided translations, but only in the provided language.
    It should return `true` on success and `false` if it failed. 


#### Model instance identification

Since the driver should be model-agnostic, i.e. the driver should be able to store translations for all of your models, it needs a way to distinguish model instances not on the instance level, but on the class level as well.
For an example, if we wanted to store translations for an `App\Models\Article` instance with the ID of 3, and an `App\Models\Category` model with the ID of 3 as well, it would not be possible to identify them simply by their ID, we would need to be aware
that one set of translations belongs to the article with the ID of 3, and the other to the category with the same ID. 

In order to solve the previously illustrated problem, the `Translates` trait that translatable models should use exposes the `getModelIdentifier()` and `getInstanceIdentifier()` calls which should be used by drivers to uniquely and uniformly identify model instances.
These calls should be used in almost every method of your driver as they ensure the integrity and simplicity of unique identification of your models. 
In order to better understand how you can utilize these methods it is best that you get familiar with the implementation of the existing drivers, especially the `JSONTranslationDriver`.

#### Registering custom drivers

Once you implement your driver, you must register it with the package in order to use it. To register a package, within a service provider simply call the `Translation::extend($abstract, $callback)` method and pass in the abstract name of the driver and a callback function 
which should return an instance of your driver. The callback function should accept an instance of Laravel's service container as its only parameter.

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use App\TranslationDrivers\MongoTranslationDriver;
use WeAreNeopix\LaravelModelTranslation\Translation;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     *
     * @return void
     */
    public function register()
    {
        /*
         * Imagine that we have a driver called MongoTranslationDriver in the App\TranslationDrivers namespace
         */
        Translation::extend('mongo', function ($app) {
            return $app->resolve(MongoTranslationDriver::class);
        });
    }
}
``` 

#### Testing custom drivers

The package comes with a test suite for testing custom drivers. It relies on Laravel's Artisan CLI and PHPUnit to test your custom drivers.
The package includes an Artisan command which gathers all of the custom drivers you registered and then starts a testsuite for testing all the packages you have.

To start these tests simply run the following Artisan command:

```php
php artisan translation:test-extensions
``` 

You are able to optionally pass in the abstract names of the drivers you want to test, however if you do not pass any parameters, the command will test all of the custom drivers you have registered.

```php
php artisan translation:test-extensions textfiles
```

If your drivers do not utilize a database, or for whatever the reason, you do not have a database set up, you may include the `--no-database` option in your command call which will ensure that you do not receive
an error about attempting to communicate with a database that doesn't exist.

```php
php artisan translation:test-extensions textfiles --no-database
```

This command proxies the testing call to PHPUnit and proxies the full output from PHPUnit back to you. If any of the tests fail, the test suite is equipped with 
detailed failure messages to help you realize where your driver is not behaving as desired.

**This command is the best way to ensure that your driver is compatible with the rest of the package architecture and will not break its behaviour.**

#### Using custom drivers

After having implemented, registered and tested your custom drivers, you are finally ready to see it in action.
To use your driver in combination with the `Translates` trait and have all the capabilities listed in the Usage page, all you have to do is specify your driver's abstract name as the default driver in the config.
 
```php
return [

        /*
         * The default driver to be used.
         * Out of the box, Laravel Model Translation comes with the 'mysql' and 'json' drivers
         */
        'driver' => 'mongo',
```

This will make the manager use your driver as the default, and the trait will do all the work in communicating with your driver automatically. 
If you wanted to change your driver on the fly, you may resort to the `Translation::setDefaultDriver()` method on the `Translation` facade. This method accepts the driver's abstract name as its default parameter.

Of course, you are not limited to using drivers only through the your models. You may call any of the driver's methods on the `Translation` facade, and they will be proxied to your default driver.
