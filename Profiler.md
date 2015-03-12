Profiler tracks all processes for each query and profile them.

```php
// some some work
$agent->query("delete from `users` where `id` > ?", [10]);

// get profiler
$profiler = $agent->getProfiler();

// last query
print $profiler->lastQuery;
print $profiler->getLastQuery();

// query count on one process
print $profiler->queryCount;
print $profiler->getQueryCount();

// connection process time
print_r($profiler->getProfile($profiler::CONNECTION));
Array
(
    [start] => 1426188283.9543
    [stop]  => 1426188283.955
    [total] => 0.0007150173
)

// last query pprocess time @return array
print_r($profiler->getProfile($profiler::LAST_QUERY));
Array
(
    [start] => 1426188283.9571
    [stop]  => 1426188283.9575
    [total] => 0.0004620552
)

// get all profiles
$profiler->getProfileAll();

// reset all data on profiler
$profiler->reset();
```