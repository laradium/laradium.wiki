Specify field configuration for your create and edit actions.

## Text
```php
$set->text('name')->rules('required')->translatable();
```
## WYSIWYG
```php
$set->wysiwyg('name')->rules('required')->translatable();
```
## Email
```php
$set->email('email')->rules('required|email');
```
## Password
```php
$set->password('password')->rules('required|confirmed|min:3|max:36');
$set->password('password_confirmation');
```
## Boolean
```php
$set->boolean('is_active');
```
## Select
```php
$set->select('target')
    ->options([
        '_self'   => 'Self',
        '_target' => 'Target',
    ])
    ->rules('required');
```
## Date
```php
$set->date('starts_at')->rules('date_format:Y-m-d');
```
## Time
```php
$set->time('starts_at')->rules('date_format:H:i');
```
## DateTime
```php
$set->datetime('starts_at')->rules('date_format:Y-m-d H:i');
```
## Color
```php
$set->color('color');
```

## Tab (Lets you group fields under tabs for better UI)

1. First argument must be the name of the tab
2. Fields method must contain fields that will be under this tab
```php
$set->tab('Items')->fields(function (FieldSet $set) {
    $set->hasMany('items')->fields(function (FieldSet $set) {
        $set->boolean('is_active');
        $set->select('target')->options([
            '_self'   => 'Self',
            '_target' => 'Target',
        ])->rules('required');
        $set->text('name')->rules('required')->translatable();
        $set->text('url')->rules('required')->translatable();
    })->sortable('sequence_no');
});
```