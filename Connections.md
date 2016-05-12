**Initializing**
```php
use Oppa\Database;

$db = new Database($cfg);
dump $db->connect()->getConnection();
```

**Simple connection for single database**
```php
// open connection
$db->connect();

// get connection
$db->getConnection();
$db->getConnection('localhost'); // assuming $cfg.database.host = localhost

// close connection
$db->disconnect();
$db->disconnect('localhost');

// null (after disconnect call)
$db->getConnection();
$db->getConnection('localhost'); 
```

**Master/slave connection for multiple databases**
```php
// for master connection
$db->connect();
$db->connect('master');
$db->connect('master.mysql.local');

// for slaves connection
// - if empty, then connects to master
// - so must be indicated as "slaves" or "slave.host.XYZ"
$db->connect('slave'); // random
$db->connect('slave1.mysql.local');
$db->connect('slave2.mysql.local');
$db->connect('slave3.mysql.local');
$db->connect('slave3.mysql.local'); // no more try to connect for slave3, return exists
$db->connect('slave3.mysql.local'); // no more try to connect for slave3, return exists
$db->connect('slave3.mysql.local'); // no more try to connect for slave3, return exists

// get master connection
$db->getConnection();
$db->getConnection('master');
$db->getConnection('master.mysql.local');

// get slave connection(s)
$db->getConnection('slave'); // random
$db->getConnection('slave1.mysql.local');
$db->getConnection('slave2.mysql.local');
$db->getConnection('slave3.mysql.local');

// close connection(s)
$db->disconnect('master');
$db->disconnect('slave');
// close all connections
$db->disconnect();
$db->disconnect('*');
```