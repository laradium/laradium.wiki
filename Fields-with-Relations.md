## HasMany

1. First argument must be the name of the relation
2. Fields method should contain fields that are required for the relation
3. Add the sortable method to make your table items sortable and specify the column name by which to sort
4. You can remove create and/or delete actions for items by adding the actions method
```php
$set->hasMany('items')
    ->fields(function (FieldSet $set) {
        $set->boolean('is_active');
        $set->select('target')->options([
            '_self'   => 'Self',
            '_target' => 'Target',
        ])->rules('required');
        $set->text('name')->rules('required')->translatable();
        $set->text('url')->rules('required')->translatable();
    })
    ->sortable('sequence_no')
    ->actions([]); // This will remove both create/delete actions
```

## HasOne

1. First argument must be the name of the relation
2. Fields method should contain fields that are required for the relation
```php
$set->hasOne('author')
    ->fields(function (FieldSet $set) {
        $set->text('name');
    });
```

## BelongsTo

1. First argument must be the class of the relation to which the items will belong to
```php
$set->belongsTo(Article::class)
    ->hideIf(true) // optional if value is true, field will be hidden and value will be set from "default" method
    ->default(2);
```

## BelongsToMany

1. First argument must be the name of the relation in model
2. Second argument is the field label
```php
$set->belongsToMany('menuItems', 'Menu items');
```

***
[Available Methods for Fields ➜](https://github.com/laradium/laradium/wiki/Available-Methods-for-Fields)