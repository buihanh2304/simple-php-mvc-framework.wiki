Configurations of the application is placed in `configs/autoload/` folder.

All configurations will be merged together in `Config` class.

config1.php
```php
return [
  'system' => [
    'app' => [
      'name' => 'K-MVC',
    ],
  ],
];
```

config2.php
```php
return [
  'posts' => [
    'comment' => [
      'max_length' => 100,
    ],
  ],
];
```

Then, the configs in Config class will be:
```php
$configs = [
  'system' => [
    'app' => [
      'name' => 'K-MVC',
    ],
  ],
  'posts' => [
    'comment' => [
      'max_length' => 100,
    ],
  ],
];
```

You can get config from Config class by two ways:
```php
config('system.app.name');

// or

Container::get(Config::class)->posts('comment.max_length');
```