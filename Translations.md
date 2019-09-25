To use translations in your resource, you need to edit your resource model.

1. Import the `Dimsav/Translatable` trait.
```php
use Dimsav\Translatable\Translatable;

class AboutUs extends Model
{
    use Translatable;
```

2. Set the `$translationModel` property to the corresponding translation model class.
```php
protected $translationModel = AboutUsTranlsation::class;
```

3. Set the `$with` property to the `'translations'` relation.
```php
protected $with = ['translations'];
```

4. Add non-translatable columns to your `$fillable` property in the resource model:
```php
protected $fillable = [
        'id'
    ];
```

5. Add translatable columns along with `locale` to your `$fillable` property in the translation model:
```php
protected $fillable = [
        'locale',
        'headline'
    ];
```