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