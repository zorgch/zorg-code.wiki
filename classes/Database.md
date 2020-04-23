`includes/pdo.inc.example.php`

---

## Database




#### Package
zorg





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [beginTransaction()](#beginTransaction) | [bind()](#bind) | [cancelTransaction()](#cancelTransaction) | [debugDumpParams()](#debugDumpParams) | [endTransaction()](#endTransaction) | [execute()](#execute) | [lastInsertId()](#lastInsertId) | [query()](#query) | [resultset()](#resultset) | [rowCount()](#rowCount) | [single()](#single) | 



### Properties

#### dbh




`private` `$dbh`


#### dbname




`private` `$dbname`


#### error




`private` `$error`


#### host




`private` `$host`


#### pass




`private` `$pass`


#### stmt




`private` `$stmt`


#### user




`private` `$user`




### Methods

#### __construct()




* Inherited from [\Database](classes/Database)

`public` `__construct() : mixed`


#### beginTransaction()

Transactions allow multiple changes to a database all in one batch.


* Inherited from [\Database](classes/Database)

`public` `beginTransaction() : mixed`


#### bind()




* Inherited from [\Database](classes/Database)

`public` `bind(mixed  $param, mixed  $value, mixed  $type = null) : mixed`


#### cancelTransaction()




* Inherited from [\Database](classes/Database)

`public` `cancelTransaction() : mixed`


#### debugDumpParams()




* Inherited from [\Database](classes/Database)

`public` `debugDumpParams() : mixed`


#### endTransaction()




* Inherited from [\Database](classes/Database)

`public` `endTransaction() : mixed`


#### execute()




* Inherited from [\Database](classes/Database)

`public` `execute() : mixed`


#### lastInsertId()




* Inherited from [\Database](classes/Database)

`public` `lastInsertId() : mixed`


#### query()




* Inherited from [\Database](classes/Database)

`public` `query(mixed  $query) : mixed`


#### resultset()




* Inherited from [\Database](classes/Database)

`public` `resultset() : mixed`


#### rowCount()




* Inherited from [\Database](classes/Database)

`public` `rowCount() : mixed`


#### single()




* Inherited from [\Database](classes/Database)

`public` `single() : mixed`







***
[\\](Home) » Classes » Database