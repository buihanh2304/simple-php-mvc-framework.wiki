Loader is used to load model, view, controler or library.
```php
$load = Core::get('Loader');
```

In Controller or Model, you can call directly to loader
```php
$this->load;
```

Example
```php
$load->view();
$load->controller('Home');
$load->model('User');
$load->library('User');
```