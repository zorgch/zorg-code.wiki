`www/includes/forum.inc.php`

---

## Thread
In dieser Klasse befinden sich alle Funktionen zum Thread-System



#### Package
zorg\Forum




#### author
* [z]milamber
* IneX
#### version
* `1.0` 

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[adjustThreadRecord()](#adjustThreadRecord) | [getLastComment()](#getLastComment) | [getLastUnreadComment()](#getLastUnreadComment) | [getNavigation()](#getNavigation) | [getNumPosts()](#getNumPosts) | [getNumUnread()](#getNumUnread) | [getRecordset()](#getRecordset) | [hasRecords()](#hasRecords) | [hasRights()](#hasRights) | [printChildPosts()](#printChildPosts) `deprecated` | [setLastSeen()](#setLastSeen) | [setRights()](#setRights) | 





### Methods

#### adjustThreadRecord()




* Inherited from [\Thread](class-Thread)

`public` `adjustThreadRecord(mixed  $board, mixed  $thread_id) : mixed`
`static` 

#### getLastComment()

Holt den letzten Kommentar eines Threads


* Inherited from [\Thread](class-Thread)

`public` `getLastComment(string  $board, int  $thread_id) : array`
`static` 

#### getLastUnreadComment()

Holt den letzten ungelesenen Kommentar


* Inherited from [\Thread](class-Thread)

`public` `getLastUnreadComment(mixed  $board, int  $thread_id, mixed  $user_id) : array`
`static` 

#### getNavigation()

returns the Thread-Title and its navigation-bar


* Inherited from [\Thread](class-Thread)

`public` `getNavigation(mixed  $board, mixed  $id, int  $thread_id) : string`
`static` 

#### getNumPosts()

Get count of total comments per Thread


* Inherited from [\Thread](class-Thread)

`public` `getNumPosts(string  $board, int  $thread_id) : int|bool`
`static` 

##### Tags
- **version**: `1.1` 
- **since**: `1.0` method added
- **since**: `1.1` `29.08.2019` `IneX` try-catch didn't catch a failed mysql-query, changed it therefore
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### getNumUnread()

Get count of total comment unreads per Thread for a specific user


* Inherited from [\Thread](class-Thread)

`public` `getNumUnread(string  $board, int  $thread_id, int  $user_id = null) : int|bool`
`static` 

##### Tags
- **version**: `1.0` 
- **since**: `1.0` method added
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### getRecordset()

Fetches a Thread and returns its Recordset


* Inherited from [\Thread](class-Thread)

`public` `getRecordset(string  $board, int  $thread_id) : \arr|bool`
`static` 

##### Tags
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` `06.11.2018` added parameter validation
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### hasRecords()




* Inherited from [\Thread](class-Thread)

`public` `hasRecords(mixed  $board, mixed  $thread_id) : mixed`
`static` 

#### hasRights()




* Inherited from [\Thread](class-Thread)

`public` `hasRights(mixed  $board, mixed  $thread_id, mixed  $user_id) : mixed`
`static` 

#### printChildPosts()

Post-Recursion Function.


* Inherited from [\Thread](class-Thread)

`public` `printChildPosts(mixed  $board, int  $parent_id, array  $depth = array(&quot;space&quot;)) : void`
`deprecated` see smartyresource_comments_get_childposts??? (26.10.2018)`static` 

#### setLastSeen()




* Inherited from [\Thread](class-Thread)

`public` `setLastSeen(mixed  $board, mixed  $thread_id) : mixed`
`static` 

#### setRights()




* Inherited from [\Thread](class-Thread)

`public` `setRights(mixed  $board, mixed  $thread_id, mixed  $rights) : mixed`
`static` 






***
[\\](Home) » Classes » Thread