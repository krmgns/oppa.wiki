First, you need to set `$db` that be working with.
```php
\Oppa\Orm::setDatabase($db);
```

Then, simple define a class that extends `Oppa\Orm`.
```php
class Users extends \Oppa\Orm {
    protected $table = 'users';
    protected $primaryKey = 'id';
    protected $selectFields = ['id', 'name', 'old'];
}

// init orm object
$usersObject = new Users();

// find one that id=1
$user = $usersObject->find(1);
var_dump($user);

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
var_dump($users);

foreach ($users as $user) {
    print $user->name;
}
$users = $usersObject->findAll([1111111111,2222222222,3333333333]);
var_dump($users->isFound()); // false
```

** Inserting an object.
```php
// insert a user
$user = $usersObject->entity();
$user->name = 'Ali';
$user->old  = 40;
var_dump($user->save());
// or
$user = $usersObject->save($user);
// here we will see "id" property filled with last insert id
var_dump($user);
```

** Updating an object.
```php
// update a user "id=1"
$user = $usersObject->entity();
$user->id  = 1;
$user->old = 55;
var_dump($usersObject->save($user));

// update a user that already exists "id=1"
$user = $usersObject->find(1);
$user->old = 100;
var_dump($user->save());
```

** Removing an object.
```php
// remove a user "id=1"
$result = $usersObject->remove(1);
var_dump($result);

// remove a user that already exists "id=1"
$user = $usersObject->find(1);
var_dump($user->remove());

// remove users "id=1,2,3"
$result = $usersObject->remove([1,2,3]);
var_dump($result);
```

**Working with relations**

You can work with related tables with `\Oppa\Orm` and all you need to fulfill `$relations` property in your ORM object.

Notice: For now, only `select` and `delete` options are valid. 

- In `select` options `join` and `left join` directives will trigger same statements in MySQL.
- It is recommended to set `group by` option to prevent join action conflicts.
- `delete` options will trigger a delete action on the child tables using foreign keys to delete row sets. 

```php
class Users extends \Oppa\Orm {
    protected $table = 'users';
    protected $primaryKey = 'id';
    protected $selectFields = ['id', 'name'];

    protected $relations = [
        'select' => [
            'left join' => [
                ['table' => 'users_score', 'foreign_key' => 'user_id', 'using' => false, 
                 'fields' => ['sum(score) as score']],
                ['table' => 'users_login', 'foreign_key' => 'user_id', 'using' => false,
                 'fields' => ['date_format(from_unixtime(login), "%Y-%m-%d %H:%i:%s") as login']],
            ],
            'group by' => 'users.id',
        ],
        'delete' => [
            ['table' => 'users_score', 'foreign_key' => 'user_id'],
            ['table' => 'users_login', 'foreign_key' => 'user_id']
        ]
    ];
}

$user = (new Users())->find(1);
print $user->score;
// result 30

print_r($user);
// result
// Oppa\Orm\Entity Object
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

```php
class Users extends \Oppa\Orm {
    protected $table = 'users';
    protected $primaryKey = 'id';
    protected $selectFields = ['id', 'first_name', 'last_name'];

    public function getFullName() {
        return sprintf('%s %s', $this->first_name, $this->last_name);
    }

    public function getUserLink() {
        return sprintf('<a href="user.php?id=%d">%s</a>', 
            $this->id, $this->getFullName());
    }
}

$user = (new Users())->find(1);
print $user->getFullName(); // Kerem Güneş
print $user->getUserLink(); // <a href="user.php?id=1">Kerem Güneş</a>
```