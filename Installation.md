## For local development

Add this to your project repositories list in `composer.json` file:

```json
"repositories": [
    {
        "type": "path",
        "url": "../packages/laradium"
    }
]
```

Directory structure should look like this:
```
-Project
-packages
    --laradium
    --laradium-content
```

## For global use

1. Add this to your project repositories list in `composer.json` file:
```json
 "repositories": [
        {
            "type": "git",
            "url": "https://github.com/laradium/laradium.git"
        }
    ]
```
2. Run `composer require laradium/laradium dev-master`
3. Run `php artisan vendor:publish --tag=laradium`
4. Configure `config/laradium.php` file with your preferences
5. Comment out `Illuminate\Translation\TranslationServiceProvider::class` in `config/app.php` in order to enable translations
6. Run `php artisan migrate`

You should be up and running.

## Access
**Admin panel url:** 

    http://your-domain.com/admin

**Default credentials** 
(can be changed in `config/laradium.php`):

    email:    admin@laradium.com
    password: laradium2018


***
[Configuration ➜](https://github.com/laradium/laradium/wiki/Configuration)