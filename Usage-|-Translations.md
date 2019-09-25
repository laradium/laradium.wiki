If you used the `--t` flag when creating your resource you will have a translation model under `App\Models\Translations` or `App\Models\Widgets\Translations` for widget translations. 

If you didn't create the translation model from the terminal, you can add it manually. The class title should be appended with `Translation` (i.e. `TaskTranslation`) to follow the naming convention for translation models.

To use translations in your resource or widget, you need to edit the corresponding model.

1. Import the `Dimsav/Translatable` trait.
```php
use Dimsav\Translatable\Translatable;

class AboutUs extends Model
{
    use Translatable;
```

2. Set the `$translationModel` property to the corresponding translation model class.
```php
protected $translationModel = AboutUsTranslation::class;
```

3. Set the `$with` property to the `'translations'` relation.
```php
protected $with = ['translations'];
```

4. Add non-translatable columns to your `$fillable` property in the **resource** or **widget** model:
```php
protected $fillable = [
        'id'
    ];
```

5. Add translatable columns along with `locale` to your `$fillable` property in the **translation** model:
```php
protected $fillable = [
        'locale',
        'headline'
    ];
```