
ActiveRecord aims to simplify CRUD operations providing entity objects.

Simple define a class that extends `Oppa\ActiveRecord`.
```php
use Oppa\ActiveRecord\ActiveRecord;

class Users extends ActiveRecord {
    protected $table = 'users';
    protected $tablePrimary = 'id';

    public function __construct() {
        parent::__construct($db);
    }
}

// init ar object
$usersObject = new Users();

// find one that id=1
$user = $usersObject->find(1);
dump $user;

// check user found?
if ($user->isFound()) {
    print $user->name;
}
```

** Fetching objects.
```php
// find all
$users = $usersObject->findAll();
// find many that id=1,2,3
$users = $usersObject->findAll([1,2,3]);
$users = $usersObject->findAll('id in(?)', [[1,2,3]]);
$users = $usersObject->findAll('id in(?,?,?)', [1,2,3]);
dump $users;

foreach ($users as $user) {
    print $user->name;
}

$users = $usersObject->findAll([1111111111,2222222222,3333333333]);
dump $users->isEmpty(); // true
```

** Inserting an object.
```php
// insert a user
$user = $usersObject->entity();
$user->name = 'Ali';
$user->old  = 40;
dump $user->save();
// or
$user = $usersObject->save($user);
// here we will see "id" property filled with last insert id
dump $user;
```

** Updating an object.
```php
// update a user "id=1"
$user = $usersObject->entity();
$user->id  = 1;
$user->old = 55;
dump $usersObject->save($user);

// update a user that already exists "id=1"
$user = $usersObject->find(1);
$user->old = 100;
dump $user->save();
```

** Deleting an object.
```php
// delete a user "id=1"
$result = $usersObject->delete(1);
dump $result;

// delete a user that already exists "id=1"
$user = $usersObject->find(1);
dump $user->delete();

// delete users "id=1,2,3"
$result = $usersObject->delete([1,2,3]);
dump $result;
```

**Working with `on` helpers**

You can also work with helper methods like `onFind`, `onSave` and `onDelete`.

```php
class Users extends ActiveRecord {
    protected $table = 'users';
    protected $tablePrimary = 'id';

    public function __construct() {
        parent::__construct($db);
    }

    public function onFind(Oppa\Query\Builder $query) {
        // do something with query builder object
        return $query->joinLeft('user_score', 'user_score.user_id = user.id')
            ->selectMore('sum(user_score) score');
    }
}

$user = (new Users())->find(1);
print $user->score; 

print_r($user);
// Oppa\ActiveRecord\Entity Object
// (
//     [data:private] => Array
//         (
//             [id] => 1
//             [name] => Kerem
//             [score] => 30
//             [login] => 2015-01-12 20:00:52
//         )
//     ...
```

**Defining object methods**

You can define helper (shorcut) methods in your objects and all these methods will be bound returning entity objects.

```php
class Users extends ActiveRecord {
    protected $table = 'users';
    protected $tablePrimary = 'id';

    public function getFullName() {
        return sprintf('%s %s', $this->first_name, $this->last_name);
    }

    public function getUserLink() {
        return sprintf('<a href="user.php?id=%s">%s</a>', 
            $this->id, $this->getFullName());
    }
}

$user = (new Users())->find(1);
print $user->getFullName(); // Kerem Güneş
print $user->getUserLink(); // <a href="user.php?id=1">Kerem Güneş</a>
```

**Create new entity**
```php
$user = $usersObject->entity();
$user = $usersObject->entity(['id' => 1, ...]);
```

**Add data to entity**
```php
$user->id = 1;
$user->fromArray(['id' => 1, ...]);
$user->fromArray(['id' => 1, ...], bool 'reset all data before?');
```

**Get entity data as array**
```php
$data = $user->toArray();
```