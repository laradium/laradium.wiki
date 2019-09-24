## `add()`
To add columns to the table use the `add()` method.

The `->add()` method takes in two arguments - column name which corresponds to the resource model column and an optional column title.
```
$column->add('email', 'User\'s email address');
```

## `title()`
A column title can also be specified with the `->title()` method.
```
$column->add('column_name_in_table')->title('Nice column name');
```

## `editable()`
The `->editable()` method allows users to edit column values directly from the table.
```
$column->add('title', 'Post Title')->editable();
```

## `modify()`
```
$column->add('is_active', 'Is Post Visible?')
    ->modify(function ($item) {
        return $item->is_active ? 'Yes' : 'No';
    });
```

