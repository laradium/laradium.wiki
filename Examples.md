Available fields for table columns:

## Add
```php
$column->add('column_name', 'Column Title');
```

## Editable
Allows you to edit database column from index view
```php
$column->add('column_name', 'Column Title')->editable();
```

## Modify
Allows you to modify column data output
```php
$column->add('is_active', 'Is Record Visible?')
    ->modify(function ($item) {
        return $item->is_active ? 'Yes' : 'No';
    });
```

## Title
```php
$column->add('column_name')->title('Column title');
```

## Translatable
```php
$column->add('title')->translatable();
```

NOTE: You need to specify additional method for Table relations(['translations']) to enable eager loading and improve performance.

***

## Available methods for Tables

## Actions
create, edit, delete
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
