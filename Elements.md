## Link
```php
$set->link('Google', 'https://www.google.com');
```

## Button
```php
$set->button('Send');
```

## Save Buttons
Renders `Save` and `Save and Return` buttons for the resource.
```php
$set->saveButtons();
```

## Block
Creates a separate block element that groups defined input fields.
```php
$set->block(12)->fields(function (FieldSet $set) {
        $set->text('title')->translatable()->rules('min:3');
        $set->textarea('description')->translatable()->rules('min:3');
    });
```

## Row
```php
$set->row(function(FieldSet $set) {
    $set->text('test')->col(4);
    $set->email('email')->col(4);
});
```

## Col
```php
$set->block(12)->fields(function (FieldSet $set) {
    $set->col(6)->fields(function(Fieldset $set) {
        $set->text('name');
    });
```

## Tab
Group content under tabs for better UI.

```php
$set->tab('Tab title')->fields(function (FieldSet $set) {
    $set->text('title');
    $set->textarea('description');
});
```

***
[Additional Fields](https://github.com/laradium/laradium/wiki/Additional-Fields)