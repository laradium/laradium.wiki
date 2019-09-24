```php
/**
 * @var array
 */
protected $customRoutes = [
    'markAsPaid' => [
        'method'     => 'GET',
        'params'     => '{id}',
        'middleware' => ['web'],
        'name'       => 'admin.resource.mark-as-paid'
    ],
];

public function markAsPaid($id)
{
    //
}
```