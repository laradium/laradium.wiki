## Add
The `->add()` method creates table columns and it takes in two arguments - a column name which corresponds to the resource model column and an optional column title.
```php
$column->add('email', 'User\'s email address');
```

## Title
A column title can also be specified with the `->title()` method.
```
$column->add('email')->title('User\'s email address');
```

## Editable
The `->editable()` method allows users to edit column values directly from the table.
```
$column->add('title', 'Post Title')->editable();
```

## Modify
Allows you to modify column data output.
```php
$column->add('is_active', 'Is Record Visible?')
    ->modify(function ($item) {
        return $item->is_active ? 'Yes' : 'No';
    });
```

## Translatable
The `->translatable()` method allows users to add the same value in different languages.
```php
$column->add('title')->translatable();
```

NOTE: You need to specify an additional method for Table relations(['translations']) to enable eager loading and improve performance.

***

## Available methods for Tables

## Actions
The `->actions()` method takes in an array of actions that are displayed as buttons in an action column.
Available actions: `create`, `edit` and `delete`.
```php
->actions(['edit', 'delete'])
```

## Relations
```php
->relations(['translations'])
```

## Additional view which will be included above the table
```php
->additionalView('laradium-content::admin.pages.index-top', compact('channels'));
```
