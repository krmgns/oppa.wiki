Agent is your worker on database (aka adapter or something like that).

**Work with agent**
```php
// get agent
$agent = $db->getConnection()->getAgent();

// do work and get worker Result object 
// that can be iterated after each "select" command
$result = $agent->query('select * from `users`');
foreach ($result as $user) {
    print $user->name;
}

// or
$agent->query('select * from `users`');
$result = $agent->getResult();
...

var_dump($result);
var_dump($result->getData());
```

**CRUD operations with agent**
```php
// result is iterable
$result = $agent->query('select * from `users`');
if ($result->count()) foreach ($result ...)
// or 
if ($agent->rowsCount()) foreach ($agent->getResult() ...)

// result has LAST_INSERT_ID
$result = $agent->query('insert into `users`(name,old) values(?,?)', ['Bob', 30]);
print $result->getId();
// or
print $agent->id();

// result has AFFECTED_ROWS info
$result = $agent->query('update `users` set old = ?', [35]);
print $result->getRowsAffected();
// or 
print $agent->rowsAffected();
```