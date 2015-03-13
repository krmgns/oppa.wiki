**Oppa Workflow**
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
               -> "handle query results"
            -> Profiler (optional)
               -> "handle connection and mostly query profiling"
```

**Simple OOP Implementation**
```php
use \Oppa\Configuration;
use \Oppa\Database\Factory;

// set a worker class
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

    private function __clone() {}
    private function __construct() {}

    public static function init() {
        if (self::$instance == null) {
            self::$instance = new self();
            self::$instance->db = 
                Factory::build(new Configuration(self::$instance->cfg));
            self::$instance->db->connect();
        }

        return self::$instance;
    }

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

function db_init() {
    global $cfg;
    if (!isset($GLOBALS['$db'])) {
        $db = Factory::build(new Configuration($cfg));
        $db->connect();
        // store db
        $GLOBALS['$db'] = $db;
    }

    return $GLOBALS['$db'];
}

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