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
