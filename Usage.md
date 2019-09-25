## Creating a new resource

Laradium provides a custom command to help you quickly create new Laradium resource:
```console
php artisan laradium:resource Task
```

This will create a new resource under `App\Laradium\Resources`:

```php
<?php

namespace App\Laradium\Resources;

use Laradium\Laradium\Base\AbstractResource;
use Laradium\Laradium\Base\FieldSet;
use Laradium\Laradium\Base\ColumnSet;
use App\Models\Task;

Class TaskResource extends AbstractResource
{

    /**
     * @var string
     */
    protected $resource = Task::class;

    /**
     * @return \Laradium\Laradium\Base\Resource
     */
    public function resource()
    {
        return laradium()->resource(function (FieldSet $set) {
            $set->text('type')->rules('required|min:3');
        });
    }

     /**
     * @return \Laradium\Laradium\Base\Table
     */
    public function table()
    {
        return laradium()->table(function (ColumnSet $column) {
            $column->add('id', '#ID');
        });
    }
}
```

Two methods will be created for you: `resource()` and `table()`.


***
[Examples ➜](https://github.com/laradium/laradium/wiki/Basic-Fields)