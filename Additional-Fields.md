## Save Buttons
Renders `Save` and `Save and Return` buttons.
```php
$set->saveButtons();
```

## Form Submit
Adds a save button to a Laradium form.

```php
$set->formSubmit('report-form')->attributes([
    'class' => 'btn btn-primary'
]);
```

## Form
```php
private function reportsForm($model): Form
{
    $url = $route('reports.store');
    $method = 'post';

    return (new Form('report-form'))
        ->model($model)
        ->returnUrl($this->getAction())
        ->fields(function (FieldSet $set) {
            $set->select('report')->rules('required|max:191')->col(4);
            $set->time('time')->rules('required')->col(4);
            $set->textarea('recipients')->attr([
                'rows' => 5
            ])->rules('required');

            $set->formSubmit('report-form')->attributes([
                'class' => 'btn btn-primary'
            ]);
        })
        ->url($url)
        ->method($method);
}
```

## Tree
Takes one arguments - name of the model relation.
```php
$set->tree('items')->fields(function (FieldSet $set) {
    $set->text('name')->col(6);
});
```

## Charts
`->charts()` displays given data in a chart.

Available chart types: `bar`, `bubble`, `doughnut`, `line`, `pie`, `polarArea`, `radar` and `scatter`

```php
$set->charts()
    ->attributes([
        'style' => [
            'height' => '200px'
        ],
        'class' => 'align-items-center mb-4'
    ])
    ->doughnut([
        'label'           => 'Colors',
        'backgroundColor' => [
            '#e06666',
            '#19AB8A',
            '#f3e165'
        ]
    ])
    ->data([12, 45, 32])
    ->labels([
        'Red',
        'Green',
        'Yellow'
    ]);
```

## Breadcrumbs
Allows you to set custom breadcrumbs. 
```php
$set->block(12)->fields(function (FieldSet $set) use ($model) {
    $set->breadcrumbs([
        [
            'name' => 'Admin',
            'url'  => route('admin.index')
        ],
        [
            'name' => 'Posts',
            'url'  => route('admin.posts.index')
        ],
        [
            'name' => $model->post->title,
            'url'  => route('admin.posts.edit', $model->post->id)
        ],
        [
            'name' => 'Edit'
        ]
    ]);
```

## Custom content
Custom content takes two arguments - a blade view and an array of data to send to the view.
```php
$set->customContent(view('admin.users.badge', [
    'user' => $this->getModel()
])->render());
```
## Language select
Creates a select field with all the languages saved with the Laradium admin dashboard.
```php
$set->languageSelect();
```
## Map Position
Embeds a gooogle map with given coordinates.
```php
$set->mapPosition('map')->attr([
    'latitude' => 55.59,
    'longitude' => 16.8
] );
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

## Table
```php
/**
* @return Table
*/
public function table()
    {
        return (new Table)->make(function (ColumnSet $column) {
            $column->add('name');
            $column->add('is_default')->modify(function ($country) {
                return $country->is_default ? 'Yes' : 'No';
        });
    });
}
```
```php
return (new Resource)->make(function (FieldSet $set) {
    $set->table($this->table()
        ->url($this->getAction('data-table'))
    );
```

***
[Tables ➜](https://github.com/laradium/laradium/wiki/Introduction-%7C-Tables)

