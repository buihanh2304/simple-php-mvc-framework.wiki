### Create controller file

Controller file is stored in `app/controllers` folder

Example:
```php
return [
    'routes' => [
        ['/', 'Home@index'], // Call to method index in HomeController
    ]
];
```
To handle route above, you must create a file named `Home.php` in `app/controllers` folder.
```php
class HomeController extends Controller
{
    public function index()
    {
        return $this->view->render('home/main');
    }
}
```

With route parameters
```php
class PostController extends Controller
{
    public function show($id)
    {
        return $id;
    }
}
```