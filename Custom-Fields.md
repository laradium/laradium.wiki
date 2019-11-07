**Custom Laradium fields can be easily created by extending the Laradium Field class.**

1. Create a class in the `App\Laradium\Fields` namespace. This class should extend Laradium Field class.
```php
<?php

namespace App\Laradium\Fields;

use Laradium\Laradium\Base\Field;


class MyCustomField extends Field
{
    //
}
```

2. Create a Vue component file in the `resources\js\components\` directory.
Add `field` as a propery to access Field data.
```vue
<script>
    export default {
        props: ['field']
        //
```

3. In your `resources\js\app.js` add these lines. Make sure to import the new component with the same name as the field class.
```js
if (typeof window.laradiumFields === 'undefined') {
    window.laradiumFields = {};
}

window.laradiumFields['ChildSelect'] = require('./components/MyCustomField.vue').default;
```

4. Add your custom Laradium field in your resources. Note that the name of the field is the same as the class name except for the first letter which is lowercase.
```php
$set->myCustomField('title');
```