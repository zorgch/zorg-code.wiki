`includes/mysql.inc.php`

---

## dbconn




#### Package
Database\MySQL





### Overview

#### Public Properties
[#conn()](conn) | [#display_error()](display_error) | [#nolog()](nolog) | [#noquerys()](noquerys) | [#noquerytracks()](noquerytracks) | [#query_track()](query_track) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [dbconn()](#dbconn) | [fetch()](#fetch) | [insert()](#insert) | [lastid()](#lastid) | [msg()](#msg) | [num()](#num) | [numfields()](#numfields) | [query()](#query) | [saveerror()](#saveerror) | [seek()](#seek) | [tables()](#tables) | [update()](#update) | 



### Properties

#### conn




`public` `$conn`


#### display_error




`public` `$display_error`


#### nolog




`public` `$nolog`


#### noquerys




`public` `$noquerys`


#### noquerytracks




`public` `$noquerytracks`


#### query_track




`public` `$query_track`




### Methods

#### __construct()

dbconn constructor.


* Inherited from [\dbconn](classes/dbconn)

`public` `__construct(  $database) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <kassiopaia> 03.11.2019 method added
#### dbconn()

MySQL DB Verbindungsaufbau


* Inherited from [\dbconn](classes/dbconn)

`public` `dbconn(mixed  $database) : mixed`


##### Tags
- **version**: `3.0` 
- **since**: `3.0` <inex> 10.11.2017 method code optimized
- **TODO**: kassiopaia: mysql_select_charset() & $this->conn() müssen noch => php7.x ready gemacht werden?
#### fetch()

Fetcht ein SQL-Resultat in ein Array


* Inherited from [\dbconn](classes/dbconn)

`public` `fetch(  $result) : array`


##### Tags
- **TODO**: add 2nd param for MYSQLI_ASSOC feature? See e.g. /js/ajax/get-userpic.php
#### insert()

Fügt eine neue Row anhand eines assoziativen Arrays in eine DB-Table. Die Keys des Arrays entsprechen den Feldnamen


* Inherited from [\dbconn](classes/dbconn)

`public` `insert(string  $table, array  $values, string  $file = &#039;&#039;, int  $line, string  $funktion = null) : \Primärschlüssel`


##### Tags
- **author**: [z]biko
- **version**: `2.5` 
- **since**: `1.0` method added
- **since**: `2.0` <inex> 26.05.2019 improved code, additional parameter and logging
- **since**: `2.5` <inex> 27.09.2019 added fix for "NOW()" instead of NOW()
#### lastid()

gibt die letzte Autoincrement ID zurück


* Inherited from [\dbconn](classes/dbconn)

`public` `lastid() : int`


#### msg()

Gibt die Errormeldungen formatiert zurück


* Inherited from [\dbconn](classes/dbconn)

`public` `msg(  $sql = &#039;&#039;,   $file = &#039;&#039;,   $line = &#039;&#039;, mixed  $funktion = &#039;&#039;) : string`


#### num()

Gibt die Anzahl betroffener Datensätze zurück


* Inherited from [\dbconn](classes/dbconn)

`public` `num(  $result, mixed  $errorchk = TRUE) : int`


#### numfields()

Gibt die Anzahl betroffener Felder zurück


* Inherited from [\dbconn](classes/dbconn)

`public` `numfields(  $result) : int`


#### query()

Führt ein SQL-Query aus


* Inherited from [\dbconn](classes/dbconn)

`public` `query(  $sql,   $file = &#039;&#039;,   $line, mixed  $funktion = &#039;&#039;) : object|int`


##### Tags
- **version**: `2.1` 
- **since**: `1.0` method added
- **since**: `2.0` <inex> 06.11.2018 added mysql_affected_rows()-result for UPDATE-queries
- **since**: `2.1` <inex> 07.08.2019 changed return mysql_insert_id() & mysql_affected_rows() to return row-id or true
#### saveerror()

Speichert SQL-Errors in der DB


* Inherited from [\dbconn](classes/dbconn)

`public` `saveerror(  $msg,   $sql,   $file = &#039;&#039;,   $line, mixed  $funktion = &#039;&#039;) : void`


#### seek()

Setzt den Zeiger auf einen Datensatz


* Inherited from [\dbconn](classes/dbconn)

`public` `seek(  $result,   $rownum) : object`


#### tables()

Gibt s?mtliche Tabellennamen einer DB als Array zurück


* Inherited from [\dbconn](classes/dbconn)

`public` `tables() : array`


#### update()

Ändert eine Row ein einer DB-Table, ähnlich insert


* Inherited from [\dbconn](classes/dbconn)

`public` `update(string  $table, array|int  $id, array  $values, string  $file = &#039;&#039;, int  $line = &#039;&#039;, string  $funktion = &#039;&#039;) : int|bool`


##### Tags
- **author**: [z]biko
- **version**: `3.0` 
- **since**: `1.0` method added
- **since**: `1.1` 10.11.2017 added 3rd optional parameter $funktion for better logging
- **since**: `2.0` 20.08.2018 added return as mysql_affected_rows()
- **since**: `3.0` 05.11.2018 fixed iteration for $id (WHERE x=y) building, depending if array or integer is provided
- **FIXME**: nicht PHP7.x-kompatibel
- **FIXME**: array($id) soll nicht key,value-Pairs parsen, sondern direkt der Vergleich (z.B. "id>2"), aktuell kann nur auf 1 name & mehrere exakte values geprüft werden: "a=b OR a=c"
- **TODO**: change all usages of $db->update to pass associative array elements, like 'name'=>'Barbara Harris'.





***
[\\](Home) » Classes » dbconn