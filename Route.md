## Basic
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

### Use parameter in route
```php
return [
    'routes' => [
        ['posts/{id}', function ($id) {
            return $id;
        }],
    ]
];
```
Example: access to `example.com/posts/10`, it will print `10` on screen.


### Validate route parameter
```php
return [
    'routes' => [
        ['posts/{postId:id}', function ($postId) { // Post ID will validate as ID
            return $postId;
        }],
    ]
];
```

Available rules:
- number: only numbers
- id: only numbers, but not start with 0
- word: only alphabet characters
- slug: number, alphabet characters and -

If the parameter name same as validation rule, you can leave the parameter name empty.
```php
return [
    'routes' => [
        ['posts/{:id}', function ($id) { // Post ID will validate as ID
            return $id;
        }],
    ]
];
```

You can add custom validate regex to route:
```php
return [
    'routes' => [
        ['posts/{id:[a-z]+}', function ($id) {
            return $id;
        }],
    ]
];
```
## Request method
The third parameter in route config is allowed request method.
As example bellow, only GET and POST method is allowed.
```php
return [
    'routes' => [
        ['/', 'Home@index', 'GET|POST'],
    ]
];
```

All allowed request methods are POST, GET, DELETE, PUT, HEAD.