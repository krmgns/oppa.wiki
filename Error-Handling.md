Oppa tries to keep it secure the development process throwing each error and gives options to handle errors on production. So, it is recommended to do everything in `try/catch` blocks but you can also define your exception handler and catch any thrown error.

```php
try {
    $agent->query("select * from `noneexists`");
} catch (\Throwable $e) {
    print $e->getMessage();
}
```

You can also define your query error handler in configuration that --used for only query errors-- instead of throwing them instantly if any fail occurs.

```php
$cfg.query_error_handler => function($e, $query, $queryParams) {
    print $e->getMessage();
    // throw $e;
}
```