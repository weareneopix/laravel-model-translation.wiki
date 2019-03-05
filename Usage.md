## Usage

All you have to do in order to make a model translatable is to have it use the `WeAreNeopix\LaravelModelTranslation\Translates` trait.
This trait enhances your model and alters its inner workings to allow you to store translations for them, and minimally affect the way
you use the models. 

All of the storing and accessing translations is done automatically, using the code implemented within the trait. All you have to do is specify
the language you want your model to be in, and everything else will happen on its own.

### Choosing a language for a model

To specify a language on the model, you can simply use the `setLanguage()` method like this:

```php
$article = Article::find($id);
$article->setLanguage('ru');

$article->title; // Returns the title of the article in Russian
```

If, however, you don't feel like setting a language explicitly, the trait will automatically detect the app locale and use it as the active language.

```php
$article = Article::find($id);
App::setLocale('nl');

$article->title; // Returns the article title in Dutch 
```

**Note:** it does not matter whether you set the locale before or after loading the model, it will detect the locale in both scenarios.
The locale will not be used only if you explicitly set a language.

##### Choosing a language for a collection of models

To set a language on a collection of models, you may simply invoke the `setLanguage()` method.

```php
$articles = Article::all();
$articles->setLanguage('fr');

$articles->first()->title; // Returns the first article's title in French
```

This method is designed to remove the N queries problem and is supposed to send a single request to the persistent storage where the translations are.
However, that depends on the driver itself and sometimes it is impossible to achieve the desired effect with a single query 
(i.e. the translations are stored in multiple files on the local filesystem.)

If you find yourself in a situation where you want to set a language on a collection of models without loading the translations themselves, you may pass
`false` as the second argument to the `setLanguage()` call. 

```php
$articles = Article::all();
/*
* Set French as the selected language on all the models in the colleciton, but do not load the translations themselves.
*/
$articles->setLanguage('fr', false);
```

**Note:** this approach can be good for deleting or updating models, but it is not good for reading them. If you try to access any of the translated attributes
later in your code they will automatically be loaded and you will end up sending N requests to the permanent storage. 

**It is advised to always call the `setLanguage()` method on a collection of models if you know you are going to need the translations later in your code.**


### Storing translations

The goal of this package is to stay true to Laravel's core syntax and API as much as possible. With this in mind, all you need to do in order to save your model's
translations is simply choose the language, and the trait will do all the work for you.

#### Making attributes translatable

In order for the package to work, and be able to differentiate your model's base attributes from the attributes you want to make translatable,
you have to create a `$translatable` array on your model which holds the names of the attributes that should be translated.

```php
class Article extends Model
{
    use WeAreNeopix\LaravelModelTranslation\Translates;

    protected $translatable = [
        'title', 'body'    
    ];
}
``` 

Bear in mind that in the current version of the package, the `$translatable` attributes **will not be stored with the model's base attributes**. 
The scenario in which that would be possible is the one in which you are using your own driver with such an implementation, but that would
have to be done on the driver level.

#### Persisting translations upon model creation

As mentioned earlier, this package takes automation seriously and aims to do all the work in the back, without worrying you about all the details.

That being said, when creating a new model, all you have to do is set the app locale prior to creating your model, pass the translations along 
with your base attributes and watch the magic happen. It's that simple.

```php
App::setLocale('rs');
$article = Article::create([
    'title' => 'Naslov na srpskom', // These two attributes will be stored as translations
    'body' => 'Sadržaj članka',     // because they are present in the $translatable array
    'author' => 'Miša Ković'        // But this one will be stored as a base attribute
]);

App::setLocale('en');

$anotherArticle = Article::make();

$article->title = 'Title in English'; // This two attributes will be stored as translations here too
$article->body = 'Article content';   // Also because they are present in the $translatable array
$article->author = 'Misha Kovic';     // And this one will find its way into the model's base attributes

$article->save();
```

#### Persisting translations on existing models

To store translations in a particular language, simply call the `setLanguage()` method on your model and do everything else as you would with the rest of your attributes.

```php
$article = Article::find($id);
$article->setLanguage('en');

$article->title = 'Breaking News: Awesome New Laravel Package Is Now Available';
$article->save();
```

**Note:** when storing translations you may not call the `setLanguage()` method after setting the translations but before persisting them. If you did,
you would lose all the changes you made since the newly selected language's translations will be loaded into the model automatically.

```php
$article = Article::find(1);

$article->setLanguage('en');
$article->title = "I'm about to get overriden";

$article->setLanguage('de'); // At this point we are overriding the previously set title and losing the change.
```

As with reading attributes, if you do not set a language explicitly, the `$translatable` attributes will still be treated in the same way, i.e. they will still 
be saved as translations and the current app locale will be used as the model's language.

In this case it is also irrelevant where you change the app locale, as long as you do it before persisting the changes.

```php
$article = Article::find($id);
$article->title = "I'm not going anywhere";

App::setLocale('en');

$article->save();
```

The order of execution below will produce the same outcome:

```php
$article = Article::find($id);

App::setLocale('en');

$article->title = "I'm not going anywhere either!";
$article->save();
``` 

It also does not matter if the locale was set even before loading the model, hence this snippet has the same result:

```php
App::setLocale('en');

$article = Article::find($id);
$article->title = "I'm safe, nothing to worry about";
$article->save();
```

Translatable attributes are subject to Laravel's mutator methods just like any other attributes. Having a `setTitleAttribute()` method is still possible 
and allows you to transform the attributes before storing them as translations. The fact that an attribute is translatable should in no way alter the structure of the mutator, 
you should implement it and store the value in the `$attributes` array as you would with any other mutator.

```php
class Article extends Model
{
    use WeAreNeopix\LaravelModelTranslation\Translates;
    
    public function setTitleAttribute($originalTitle)
    {
        $this->attributes['title'] = ucwords($originalTitle);
    }
}
```

When using Laravel's `fill()` method, the translations will still be handled as they would with manual assignment. 

However, in order to be mass-assigned, the `$translatable` attributes have to be inside the `$fillable` array to. Being Laravel's native feature, the `$fillable`
array takes precedence over the `$translatable` and if the attribute is not marked as fillable, it will not be saved during mass-assignment despite being marked as `$translatable`.

```php
$article = Article::find($id);
$article->setLanguage('rs');

/*
* This will store the translation in Serbian provided the title attribute is both translatable and fillable
*/ 
$article->fill([
    'title' => 'Naslov na srpskom'
]);
$article->save();

/*
* This will behave the same way
*/
$article->update([
    'body' => 'Sadržaj članka na srpskom'
]);
```

### Deleting translations

When deleting a model all the translations will be deleted along with it. The package is careful, though, and if your model utilizes soft-deleting, the translations will not be
deleted until your model is fully deleted too, keeping the translations in store in case you need to restore your model later. 

Deleting the translations along with your model requires no work additional to deleting the model itself;

```php
App::setLocale('en');

$article = Article::first();
$article->update([
    'title' => 'Title in English', // Store the title and body translations
    'body' => 'Body in English'    // in your selcted driver's permanent storage
]);

$article->delete(); // Delete the translations too (provided the Article model does not encorporate soft-deleting)

Translation::getTranslationsForModel($article, 'en'); // returns an empty array
```

In addition to deleting the complete model with all of its translations, you are also able to delete the translations explicitly, without deleting the model.
You may achieve this by utilizing the `deleteLanguages()` method, the one that is also used upon model deletion. Optionally, you may pass in the codes of the languages that you want to delete, provided you
don't want to delete all the languages but rather select ones.

```php
/*
* Let's imagine that this article is available in 'en', 'rs', 'es', 'ru', 'nl', 'bg'
*/
$article = Article::first();

$article->deleteTranslations('en', 'nl'); // Deletes all the translations in English and Dutch for this article

$article->deleteTranslations(['rs', 'ru']); // Deletes all the Serbian and Russian translations leaving only the Spanish and Bulgarian

$article->deleteTranslations(); // Delete all the languages, in this case Spanish and Bulgarian
``` 

**Note:** when explicitly deleting translations you have full control and the trait will not check for soft-deletion, but delete the translations no matter what.
It is your responsibility when calling the `deleteTranslations()` method to keep track of which data you are erasing.

### Other capabilities

#### Getting the currently selected language

If you need to get the language your model is currently using you may access the `active_langauge` dynamic property. This property will have either the value of the language code
currently set on the model, or the value of the current app locale. In other words, it will return exactly the code of the language it would return the translations for.

```php
App::setLocale('en');
$article = Article::first();
$article->active_language; // Returns 'en'

$article->setLanguage('bg');
$article->active_language; // Returns 'bg'
```

#### Getting an array of all the available languages for a model instance

It is also possible to obtain an array of all the languages your model has translations in. To get this value simply access the `available_languages` dynamic property and you will
get an array containing  the codes of all the languages your model instance has translations in. However, when using this property keep in mind that it queries the persistent translation driver 
on each call in order to maintain the integrity of the result.

```php
// Let's imagine that we have this article in 'en', 'rs' and 'bg'
$article = Article::first();
$article->available_languages; // returns ['en', 'rs', 'bg']

$article->deleteLanguage('bg');

$article->available_languages; // returns ['en', 'rs']
```

**Note:** both `active_language` and `available_languages` are implemented as Laravel's accessors. This is done so it is possible to add those dynamic properties to the `$appends` array on your model 
and have them automatically loaded upon each serialization. However, with 'available_languages' this would cause the N + 1 queries problem when serializing a collection of models, depending on the driver you're using.

#### Getting models available in a particular language

It is intuitive that the opposite of loading all languages for a model it is possible to load all models for a particular language. This is possible by using a custom query scope on your model loading query
called `inLanguage()`. This scope takes a single parameter, the code of the language you want to load the models for, and ensures that all the models returned by the query are available in the provided language.
Keep in mind that this **does not load the translations**, but merely constrains your query.

```php
$articles = Article::inLanguage('rs')->get(); // Returns only the articles that are available in Serbian
```