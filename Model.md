### Create model file

Model file is stored in `app/models` folder

Example:
```php
class UserModel extends Model
{
    public function getUser($id)
    {
        $this->db->prepare('...');
    }
}
```

`$this->db` is a PDO instance, so you can use all PDO method here.