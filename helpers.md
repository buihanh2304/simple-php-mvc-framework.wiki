# config(string $path)
Example: `configs/autoload/system.php`
```php
return [
    'system' => [
        'app' => [
            'name' => 'K-MVC',
        ],
    ],
];

```
Then you can get value in config file with:
```php
config('system.app.name'); // K-MVC
```

# url($path = '', $absulute = true)
Get url on application
```php
url('/home'); // http://example.com/home
url('/home', false); // /home
```
# captchaSrc()
Get src of captcha image;

# redirect($uri = '/')
Redirect to new uri
```php
redirect('/'); // redirect to home page
```