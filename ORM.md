```php
// set orm database
\Oppa\Orm::setDatabase($db);

// simple define a class that extends Oppa\Orm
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
    print($user->name);
}

// find all
$users = $usersObject->findAll();
// find many that id=1,2,3
$users = $usersObject->findAll([1,2,3]);
$users = $usersObject->findAll('id in(?)', [[1,2,3]]);
$users = $usersObject->findAll('id in(?,?,?)', [1,2,3]);
var_dump($users);
foreach ($users as $user) {
    print($user->name);
}
$users = $usersObject->findAll([1111111111,2222222222,3333333333]);
var_dump($users->isFound()); // false

// insert a user
$user = $usersObject->entity();
$user->name = 'Ali';
$user->old  = 40;
var_dump($user->save());
// or
$user = $usersObject->save($user);
// here we see "id" will be filled with last insert id
var_dump($user);

// update a user "id=1"
$user = $usersObject->entity();
$user->id   = 1;
$user->name = 'Ali';
$user->old  = 55;
var_dump($usersObject->save($user));

// update a user that already exists "id=1"
$user = $usersObject->find(1);
$user->old = 100;
var_dump($user->save());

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