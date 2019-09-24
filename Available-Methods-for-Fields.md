## `attr()` 
Pass an array of html attributes to add to the field
```php
$set->text('field')->attr([
    'required' => 'required'
]);
```

## `col()`
Change the layout of the fields in form using Bootstrap column layout.
```php
$set->text('field-1')->col(4, 'lg'); 
$set->text('field-2')->col(8, 'lg');

// Default type is - md, so you only need to specify the col value
$set->text('field')->col(6);
```

## `options()`
Pass options to the `select` field
```php
$set->select('field')->options([
    'key' => 'value'
]);
```

## `rules()`
Specify validation rules for the field using Laravel's validation rules.
```php
$set->text('field')->rules('required|min:1|max:255');
```

## `translatable()`
Make field translatable
```php
$set->text('field')->translatable();
```


***
[Custom routes ➜](https://github.com/laradium/laradium/wiki/Custom-Routes)