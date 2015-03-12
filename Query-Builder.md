Query builder will help you if you don't like raw SQL queries.

**Using**
```php
// use and init with exists $db
use \Oppa\Database\Query\Builder as QueryBuilder;
$qb = new QueryBuilder($db->getConnection());

// set target table
$qb->setTable('users');
```

Simple using is;

```php
// SELECT * FROM users
$qb->select('*');                               
// SELECT * FROM users WHERE id=1
$qb->select('*')->where('id=?', [1]);           
// SELECT * FROM users WHERE id=1 LIMIT 1
$qb->select('*')->where('id=?', [1])->limit(1); 
// SELECT id, name FROM users WHERE name LIKE '%Ker\"em%'
$qb->select('id,name')->whereLike('name LIKE ?', ['%Ker"em%']);
// SELECT id, name FROM users WHERE (id LIKE '2%' OR name LIKE '%Ke\\_rem%')
$qb->select('id,name')->whereLike('(id LIKE ? OR name LIKE ?)', ['2%', '%Ke_rem%']);
```

Let's build some complex query.

```php
// set target table
$qb->setTable('users u');

// build query
$qb->select('u.*, us.score, ul.login')
    ->aggregate('sum', 'us.score', 'sum_score')
    ->join('users_score us', 'us.user_id=u.id')
    ->joinLeft('users_login ul', 'ul.user_id=u.id')
    ->where('u.id in(?,?,?)', [1,2,3])
    ->whereBetween('u.old', [30,50])
    ->whereNotNull('ul.login')
    ->groupBy('u.id')
    ->orderBy('old')
    ->having('sum_score <= ?', [30])
    ->limit(0,10)
;
```

Gives the result below.

```sql
SELECT 
    u.*
    , us.score
    , ul.login
    , sum(us.score) sum_score 
FROM users u 
JOIN users_score us ON us.user_id=u.id 
LEFT JOIN users_login ul ON ul.user_id=u.id 
WHERE u.id in(1,2,3) AND u.old BETWEEN 30 AND 50 AND ul.login IS NOT NULL 
GROUP BY u.id 
HAVING sum_score <= 30 
ORDER BY old 
LIMIT 0,10
```
