Manage routes on `configs/autoload/routes.php`

```php
return [
    'routes' => [
        ['/', 'Home@index'], // Call to method index in HomeController
        ['home', function () { // Call to Closure
            return 'test';
        }],
    ]
];
```