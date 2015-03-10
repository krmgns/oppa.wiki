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