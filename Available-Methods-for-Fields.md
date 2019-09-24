## `attr()` 
Pass an array of html attributes to add to the field
```php
$set->text('username')->attr([
    'required' => 'required'
]);
```

## `col()`
Change the layout of the fields in form using Bootstrap column layout.
```php
$set->text('name')->col(4, 'lg'); 
$set->text('e-mail')->col(8, 'lg');

// Default type is - md, so you only need to specify the col value
$set->text('username')->col(6);
```

## `options()`
Pass an array with `key => value` options to the `select` field
```php
$set->select('languages')->options([
    'en' => 'English',
    'fr' => 'French',
    'es' => 'Spanish'
]);
```

## `rules()`
Specify validation rules for the field using [Laravel's validation rules](https://laravel.com/docs/5.8/validation#available-validation-rules).
```php
$set->text('name')->rules('required|min:1|max:255');
```

## `translatable()`
Make field translatable
```php
$set->text('occupation')->translatable();
```


***
[Custom routes ➜](https://github.com/laradium/laradium/wiki/Custom-Routes)