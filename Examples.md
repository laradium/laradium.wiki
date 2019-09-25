## Add
The `->add()` method creates table columns and it takes in two arguments - a column name which corresponds to the resource model column and an optional column title.
```php
$column->add('email', 'Email address');
```

## Title
A column title can also be specified with the `->title()` method.
```php
$column->add('email')->title('Email address');
```

## Editable
The `->editable()` method allows users to edit column values directly from the table.
```php
$column->add('title', 'Post Title')->editable();
```

## New
Adds a custom table column. Needs to be used with `->modify()` in order to return custom data.
```php
$column->add('info', 'Additional Info')->new();
```

## Modify
Allows you to modify column data output or return custom data.
```php
$column->add('is_active', 'Is Post Published?')
    ->modify(function ($item) {
        return $item->is_active ? 'Yes' : 'No';
    })->new();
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
To add data from a model relation, use the `->relations()` method along with `->modify()` and `->new()`.

The `->new()` method needs to be applied to create a custom table column.

The `->modify()` method needs to be added in order to return custom data.
```php
return (new Table)->make(function (ColumnSet $column) {
    $column->add('country.name') // country = relation name, name = column from the country model
        ->modify(function ($municipality) {
            return $municipality->country->name;
        })->new();
})
    ->relations([
        'country'
    ]);
```

## Additional view which will be included above the table
```php
->additionalView('laradium-content::admin.pages.index-top', compact('channels'));
```
