Query result should be two types after query actions. Let's see these examples.

In this example, result will be `Oppa\Database\Query\Result`;
```php
$result = $agent->query('select * from `users`');
// or
$agent->query('select * from `users`');
$result = $agent->getResult();

// result comes with a bunch of useful methods
if ($result->count()) ..
if ($result->getRowsCount()) ..
// or 
if ($agent->rowsCount()) ..

// iterable
foreach ($result as $user) {
    print $user->name;
}

// more useful methods for selects
$users = $result->getData();
$firstUser = $result->getData(0);
$firstUser = $result->first();
$lastUser = $result->last();
```

But, in here will be array or object or null;
```php
$user = $agent->get('select * from `users`');
print $user->name;
```

And here, will be array
```php
$users = $agent->getAll('select * from `users`');
// or
$users = $agent->select('users');
if (!empty($users)) {
    foreach ($users as $user) {
        print $user->name;
    }
}
```

**After affected rows**
```php
// single insert results
$result = $agent->query("insert into `users` values(null,?,?)", ['Bob',30]);
$agent->insert('users', ['name' => 'Bob', 'old' => 30]);
// print last id
print $agent->id();
print $result->getId();

// multi insert results
$agent->insert('users', [['name' => 'Bob', 'old' => 30], ['name' => 'Kerem', 'old' => 30]]);
// print last id
print $agent->id();
print $result->getId();
// print all ids
print_r($agent->id(true));
print_r($result->getId(true));

// update results
$result = $agent->query('update `users` set old = 30 where id = ?', [1]);
print $result->getrRowsAffected();                            // int 1
print $agent->update('users', ['old' => 30], 'id = ?', [1]);  // int 1
print $agent->rowsAffected();                                 // int 1

// delete results
$result = $agent->query('delete from `users` where id = ?', [1]);
print $result->getrRowsAffected();                            // int 1
print $agent->delete('users', 'id = ?', [1]);                 // int 1
print $agent->rowsAffected();                                 // int 1
```

Reset `Oppa\Database\Query\Result` results;
```php 
$result->reset(); 
```