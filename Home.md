**Oppa Workflow**

Oppa starts to work first with given configuration array and creates a fresh Database object using Database\Factory. Goes to Connector to get created a Connection object if not already connected to the same host even with master/slave directives (otherwise returns existing Connection object). Assigns an Agent object (actually that guy does all stuff) to work with target database.

In Agent object, you can find a few nice tools like Batch, Result, Logger and Profiler that make the things easy for you. You will be also able to use many useful methods of it. 
```shell
-> Configuration
-> Create a Database Object
   -> Create a Connector Object 
      -> Create a Connection Object 
         -> Assign an Agent Object
            -> Batch Object (auto-created)
               -> "handle transactions"
            -> Result Object (auto-created)
               -> "handle query results"
            -> Logger (optional)
               -> "handle connection/query/event/error logging"
            -> Profiler (optional)
               -> "handle connection and mostly query profiling"
```

If it sounds complicated and don't wanna use it as is, take a look at these examples.
 
**Simple OOP Implementation**
```php
use \Oppa\Configuration;
use \Oppa\Database\Factory;

// define a proxy class
class Db
{
    private static $instance;
    private $db;
    private $cfg = [
        'agent'    => 'mysqli',
        'database' => [
            'host'     => 'localhost',  'name'     => 'test',
            'username' => 'test',       'password' => '********',
            'charset'  => 'utf8',       'timezone' => '+00:00',
        ]
    ];

    // forbid idle actions
    private function __clone() {}
    private function __construct() {}

    // mighty singleton stuff
    public static function init() {
        if (self::$instance == null) {
            self::$instance = new self();
            self::$instance->db = 
                Factory::build(new Configuration(self::$instance->cfg));
            self::$instance->db->connect();
        }
        return self::$instance;
    }

    // proxy (shortcut) method
    public function query($sql, array $params = null) {
        return $this->db->getConnection()->getAgent()->query($sql, $params);
    }
}

// get database instance
$db = Db::init();

// make a regular query
$users = $db->query("select * from `users` limit 3");
foreach ($users as $user) {
    print $user->name;
}
```

**Simple Procedural Implementation**
```php
use \Oppa\Configuration;
use \Oppa\Database\Factory;

static $cfg = [
    'agent'    => 'mysqli',
    'database' => [
        'host'     => 'localhost',  'name'     => 'test',
        'username' => 'test',       'password' => '********',
        'charset'  => 'utf8',       'timezone' => '+00:00',
    ]
];

// singleton trick (?)
function db_init() {
    global $cfg;
    if (!isset($GLOBALS['@db'])) {
        $db = Factory::build(new Configuration($cfg));
        $db->connect();
        // store db object
        $GLOBALS['@db'] = $db;
    }
    return $GLOBALS['@db'];
}

// proxy (shortcut) function
function db_query($sql, array $params = null) {
    // get database instance
    $db = db_init();
    return $db->getConnection()->getAgent()->query($sql, $params);
}

// make a regular query
$users = db_query("select * from `users` limit 3");
foreach ($users as $user) {
    print $user->name;
}
```