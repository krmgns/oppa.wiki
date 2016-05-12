Logger is designed for logging any event not only query events but will be logging query events if activated and if given level is proper to log target event. 

Notice: Oppa tries to secure your log directory, but also it is your responsibility.

Available level flags: `ALL, WARN, FAIL, INFO, DEBUG`.

```php
// activate query logging
$cfg.query_log => true

// set level
// log all events
$cfg.query_log_level => \Oppa\Logger::ALL
// or log only warnings and fails
$cfg.query_log_level => \Oppa\Logger::WARN | \Oppa\Logger::FAIL

// this option is required if query_log=true
$cfg.query_log_directory => '/path/to/.logs/db'
```

Logger designed for internal purposes, but could be used for others as well.

```php
$logger->log(\Oppa\Logger::WARN, 'Something is weird.. *_*');
```