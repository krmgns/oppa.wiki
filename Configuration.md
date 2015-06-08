**Initializing**

```php
use \Oppa\Configuration;
$configuration = new Configuration($cfg);
```

**Simple configuration for single connections.**

```php
$cfg = [
    'agent'    => 'mysqli',
    'database' => [
        'host'     => 'localhost',  'name'     => 'test',
        'username' => 'test',       'password' => '********',
        'charset'  => 'utf8',       'timezone' => '+00:00',
    ]
];
```

**Master/slave configuration for multiple connections.**

```php
$cfg = [
    'agent'    => 'mysqli',
    'sharding' => true,
    'database' => [
        'username' => 'test', 'password' => '********',
        'charset'  => 'utf8', 'timezone' => '+00:00',
        'master'     => ['host' => 'master.mysql.local', 'name' => 'test', 'port' => 3307],
        'slaves'     => [
            ['host' => 'slave1.mysql.local', 'name' => 'test'],
            ['host' => 'slave2.mysql.local', 'name' => 'test'],
            ['host' => 'slave3.mysql.local', 'name' => 'test'],
        ],
    ]
];
```

**Extra options**

```php
// change fetch type
$cfg.database.fetch_type => 'object @default', 'array_assoc', 'array_num', 'array_both'

// port & socket
$cfg.database.port => 'port number'
$cfg.database.socket => '/path/to.sock'
// use can define different port, socket, username, password for each master/slave directives
$cfg.database.master.port => 'port number'

// connect options
// see supported constants for mysqli: http://php.net/mysqli.real_connect
// notice: each option key must be valid mysqli contant name --as string--
$cfg.database.connect_options => ['mysqli_opt_connect_timeout' => 5, ...]

// activate profiling
$cfg.profiling => true

// type converting on result data
// implemented for only (all)int's and float|double|decimal|real
$cfg.map_result = true
// this needs option above and notice that
// works only if field tinyint(1) and field value === 1|0 (please use carefully!)
$cfg.map_result_tiny2bool = true|false

// activate query logging
// notice: oppa tries to secure your log directory, but also it is your responsibility
$cfg.query_log => true
$cfg.query_log_level => \Oppa\Logger::ALL
// or 
$cfg.query_log_level => \Oppa\Logger::INFO | \Oppa\Logger::FAIL
$cfg.query_log_directory => '/path/to/.logs/db' // @required if query_log=true
$cfg.query_log_filename_format => 'Y-m-d'

// error handler options (used for only query errors)
// this options special for error handling, you can throw error
// or do something else you want
$cfg.query_error_handler => function($exception, $query, $queryParams) {
    print $exception->getMessage();
}
```

**Using methods**

```php
$configuration->set('foo', 1);
var_dump($configuration->get('foo')); // int(1)
var_dump($configuration->get('noneexists')); // NULL
var_dump($configuration->get('noneexists', 0)); // int(0)
// or
$configuration->foo = 1;
var_dump($configuration->foo); // int(1)
var_dump($configuration->noneexists); // NULL

// get all options as array
$configuration->toArray();
```