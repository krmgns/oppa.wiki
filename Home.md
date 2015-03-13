**Oppa Workflow**

```shell
Configuration
-> Create a Database Object
   -> Create a Connector Object 
      -> Create a Connection Object 
         -> Create an Agent Object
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
class Database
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

    public static function getInstance() {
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
$db = Database::getInstance();

// make a regular query
$users = $db->query("select * from `users` limit 3");
foreach ($users as $user) {
    print $user->name;
}
```