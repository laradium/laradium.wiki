## Text
```php
$set->text('name')->rules('required')->translatable();
```

## Number
```php
$set->number('amount')->rules('required');
```

## Textarea
```php
$set->text('description')->rules('required')->translatable();
```

## WYSIWYG
```php
$set->wysiwyg('name')->rules('required')->translatable();
```
## Code
Renders a code editor.
```php
$set->code('code_example');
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

## Hidden
```php
$set->hidden('comment_id');
```

## Radio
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

## File
```php
$set->file('image');
```
For managing files we use the `https://github.com/czim/laravel-paperclip` package. You don't need to set it up individually because it is included in the base package.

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
## Tabs (Lets you group fields under tabs for better UI)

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

***
[Tables ➜](https://github.com/laradium/laradium/wiki/Introduction-%7C-Tables)


***
[Input Fields with Relations ➜](https://github.com/laradium/laradium/wiki/Input-Fields-with-Relations)