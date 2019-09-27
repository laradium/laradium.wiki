## Text
Renders an `<input type="text" name="title">` element with the given name attribute.

```php
$set->text('title')->rules('required')->translatable();
```


## Number
Renders an `<input type="number" name="amount">` element with the given name attribute.
```php
$set->number('amount')->rules('required');
```

## Textarea
Renders a `<textarea name="description">` element with the given name attribute.
```php
$set->text('description')->rules('required')->translatable();
```

## WYSIWYG
Renders a rich text editor.
```php
$set->wysiwyg('name')->rules('required')->translatable();
```
## Code
Renders a code editor.
```php
$set->code('code_example');
```

## Email
Renders an `<input type="email "name="email">` element.
```php
$set->email('email')->rules('required|email');
```

## Password
Renders a `<input type="password" name="password">` element.
```php
$set->password('password')->rules('required|confirmed|min:3|max:36');
$set->password('password_confirmation');
```

## Boolean
Renders an `<input type="checkbox" name="is_active">` element.
```php
$set->boolean('is_active');
```

## Hidden
Renders an `<input type="hidden" name="comment_id">` element.
```php
$set->hidden('comment_id');
```

## Radio
Renders a list of radio buttons with the values specified in the `options()` method. Values need to be passed as an array of key => value pairs.
```php
$set->radio('size')->options([
    'small'       => 'S',
    'medium'      => 'M',
    'large'       => 'L',
    'extra-large' => 'XXL'
]);
```

## Select
Creates a select field populated with values set in the `->options()` method. `->options()` takes in an array of key => value items.
```php
$set->select('target')
    ->options([
        '_self'   => 'Self',
        '_target' => 'Target',
    ])
    ->rules('required');
```

## Select2
`->select2()` renders a searchable select list.
```php
$set->hasOne('role')->fields(function (FieldSet $set) {
    $set->select2('user_role')
        ->label('User Role')
        ->source(route('user.roles'))
        ->dataProperty('')
        ->textField('role')
        ->col(6);
```

## Date
Creates a date picker widget.
```php
$set->date('starts_at')->rules('date_format:Y-m-d');
```
## Time
Creates a time picker widget.
```php
$set->time('starts_at')->rules('date_format:H:i');
```
## DateTime
Creates a dateTime picker widget.
```php
$set->dateTime('starts_at')->rules('date_format:Y-m-d H:i');
```
## Color
Renders a color picker widget.
```php
$set->color('color');
```

## File
Creates a file upload button.
```php
$set->file('image');
```
For managing files we use the `https://github.com/czim/laravel-paperclip` package. You don't need to set it up individually as it is included in the base package.

By default `czim/laravel-paperclip` uses Laravel's public storage, but we don't like dealing with symlinks. That's why we have changed the configuration in `config/paperclip.php` to this:
```php
'storage' => [
    // The Laravel storage disk to use.
    'disk' => 'public_root',

    // Per disk, the base URL where attachments are stored at
    'base-urls' => [
        'public_root' => config('app.url') . '/uploads',
    ],
]
```
Add new disk to `config/filesystems.php`
```php
'public_root' => [
    'driver' => 'local',
    'root'   => public_path('uploads'),
]
```

***
[Fields with Relations ➜](https://github.com/laradium/laradium/wiki/Fields-with-Relations)