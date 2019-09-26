## Link
```php
$set->link('Google', 'https://www.google.com')
    ->attr([
        'target' => '_blank'
    ]);
```
Renders an `<a href="https://www.google.com">Google</a>` element.

## Button
```php
$set->button('Send')->attr([
    'class' => 'btn btn-success
]);
```
Renders a `<button>Send</button>` element. 

## Save Buttons
Renders `Save` and `Save and Return` buttons for the resource.
```php
$set->saveButtons();
```

## Block
Creates a separate block element that groups defined input fields.

Takes one argument - a Bootstrap col value, that sets the width of the block.
```php
$set->block(12)->fields(function (FieldSet $set) {
        $set->text('title')->translatable()->rules('min:3');
        $set->textarea('description')->translatable()->rules('min:3');
    });
```

## Row
Adds a Bootstrap row element with the input fields specified within.

```php
$set->row(function(FieldSet $set) {
    $set->text('test')->col(4);
    $set->email('email')->col(4);
});
```

## Col
Adds a Bootstrap column element with the input fields specified within.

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