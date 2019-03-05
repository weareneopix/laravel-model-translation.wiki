## Testing

The package comes with built-in utilities for testing your code and this package. 

If you do not want to use your persistent storage mechanisms for test, you may use the `Translation::fake()` method which stores your translations during a single test but erases them after it has completed,
and also doesn't rely on any external permanent storage systems but keeps everything in memory.

```php
use Tests\TestCase;
use WeAreNeopix\LaravelModelTranslation\Translation;

class OmniTest extends TestCase
{
    public function test_everything()
    {
        Translation::fake();
        /*
        * The rest of the test
        */    
    }
}
```

If you need to test whether models have or haven't got some translations, you may exploit one of the following methods:
+ `Translation::assertModelHasTranslation(Model $model, string $attribute, string $language)`
    + This asserts that the provided model has a translation for the provided attribute in the provided language
    ```php
  Translation::fake();
  $article = Article::create();
  $article->setLanguage('en');
  $article->update(['title' => 'Title in English']);

  Translation::assertModelHasTranslation($article, 'title', 'en');
    ``` 
+ `Translation::assertNotModelHasTranslation(Model $model, string $attribute, string $language)`
    + This method asserts that a model doesn't have a translation for the provided attribute in the provided language.
    ```php
    Translation::fake();
    $article = Article::create();
  
    Translation::assertNotModelHasTranslation($article, 'title', 'en');
    ```
+ `Translation::assertModelTranslation(Model $model, string $attribute, string $language, string $expected)`.
    + This asserts that the given model's provided attribute's translation in the provided language is equal to the provided expected value.
    
**Note:** assertion methods are available only after calling the `Translation::fake()` method.