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

## Raw
`->raw()` renders html tags in table columns. This method is useful to display a list of items, anchor tags etc. 

Use `->modify()` to return a custom blade template with the necessary html tags and add the `->render()` and `->raw() methods.
```php
$column->add('permissions')
        ->modify(function($role) {
            return view('admin.roles.permission-list', [
                'role' => $role
            ])->render();
        })
        ->raw();
```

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
    $column->add('country.name') // relation name.column from the country model
        ->modify(function ($municipality) {
            return $municipality->country->name;
        })->new();
})
    ->relations([
        'country'
    ]);
```

## Translatable
The `->translatable()` method allows users to add the same value in different languages.
```php
$column->add('title')->translatable();
```

NOTE: You need to add the `->relations(['translations'])` method to enable eager loading and improve performance.

## Not Searchable
By default all columns are searchable. If you wish to disable this feature on a column, add the `->notSearchable()` method.
```php
$column->add('image')->image()->notSearchable();
```
## Not Sortable
By default all table columns come with a button for sorting records. You can disable this button on a specific column by adding the `->notSortable()` method.
```php
$column->add('image')->image()->notSortable();
```


## Additional view which will be included above the table
```php
->additionalView('laradium-content::admin.pages.index-top', compact('channels'));
```

***
[Translations ➜](https://github.com/laradium/laradium/wiki/Usage-%7C-Translations)
