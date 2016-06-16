Batch object designed like other general transaction stuff, but also has a method named as `queue` to queue queries before `run` call. [Run](https://github.com/k-gun/oppa/blob/master/src/Batch/Mysqli.php#L76) will handle each query separately (e.g: setting last id or affected rows).

**Single Transaction**

```php
// get batch object
$batch = $agent->getBatch();

// set autocommit=0
$batch->lock();
try {
    // commit
    $batch->runQuery('insert into `users` values(null,?,?)', ['John', 25]);
} catch (\Throwable $e) {
    dump $e->getMessage();
    // rollback & set autocommit=1
    $batch->cancel();
}
// set autocommit=1
$batch->unlock();

// get insert id if success
$result = $batch->getResult();
if ($result) {
    dump $result->getId();
}

// remove query queue and empty result array
$batch->reset();
```

**Bulk Transaction**

```php
// get batch object
$batch = $agent->getBatch();

// set autocommit=0
$batch->lock();
try {
    $batch->queue('insert into `users` values(null,?,?)', ['John', 25]);
    $batch->queue('insert into `users` values(null,?,?)', ['Boby', 35]);
    $batch->queue('insert into `uzerz` values(null,?,?)', ['Eric', 15]); // boom!
    // commit
    $batch->run();
} catch (\Throwable $e) {
    dump $e->getMessage();
    // rollback & set autocommit=1
    $batch->cancel();
}
// set autocommit=1
$batch->unlock();

// get insert ids if success
foreach ($batch->getResults() as $result) {
    dump $result->getId();
}

// remove query queue and empty result array
$batch->reset();
```