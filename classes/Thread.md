`includes/forum.inc.php`

---

## Thread
In dieser Klasse befinden sich alle Funktionen zum Thread-System



#### Package
zorg\Forum




#### author
* [z]milamber, IneX
#### version
* `1.0` 

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[adjustThreadRecord()](#adjustThreadRecord) | [getLastComment()](#getLastComment) | [getLastUnreadComment()](#getLastUnreadComment) | [getNavigation()](#getNavigation) | [getNumPosts()](#getNumPosts) | [getNumUnread()](#getNumUnread) | [getRecordset()](#getRecordset) | [hasRecords()](#hasRecords) | [hasRights()](#hasRights) | [printChildPosts()](#printChildPosts) | [setLastSeen()](#setLastSeen) | [setRights()](#setRights) | 





### Methods

#### adjustThreadRecord()




* Inherited from [\Thread](classes/Thread)

`public` `adjustThreadRecord(mixed  $board, mixed  $thread_id) : mixed`
`static` 

#### getLastComment()




* Inherited from [\Thread](classes/Thread)

`public` `getLastComment(  $board,   $thread_id) : array`
`static` 

##### Tags
- **desc**: Holt den letzten Kommentar eines Threads
#### getLastUnreadComment()




* Inherited from [\Thread](classes/Thread)

`public` `getLastUnreadComment(mixed  $board,   $thread_id, mixed  $user_id) : array`
`static` 

##### Tags
- **desc**: Holt den letzten ungelesenen Kommentar
#### getNavigation()




* Inherited from [\Thread](classes/Thread)

`public` `getNavigation(mixed  $board, mixed  $id,   $thread_id) : string`
`static` 

##### Tags
- **desc**: returns the Thread-Title and its navigation-bar
#### getNumPosts()

Get count of total comments per Thread


* Inherited from [\Thread](classes/Thread)

`public` `getNumPosts(string  $board, int  $thread_id) : int|bool`
`static` 

##### Tags
- **version**: `1.1` 
- **since**: `1.0` method added
- **since**: `1.1` <inex> 29.08.2019 try-catch didn't catch a failed mysql-query, changed it therefore
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### getNumUnread()

Get count of total comment unreads per Thread for a specific user


* Inherited from [\Thread](classes/Thread)

`public` `getNumUnread(string  $board, int  $thread_id, int  $user_id = null) : int|bool`
`static` 

##### Tags
- **version**: `1.0` 
- **since**: `1.0` method added
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### getRecordset()

Fetches a Thread and returns its Recordset


* Inherited from [\Thread](classes/Thread)

`public` `getRecordset(string  $board, int  $thread_id) : \arr|bool`
`static` 

##### Tags
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` 06.11.2018 added parameter validation
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### hasRecords()




* Inherited from [\Thread](classes/Thread)

`public` `hasRecords(mixed  $board, mixed  $thread_id) : mixed`
`static` 

#### hasRights()




* Inherited from [\Thread](classes/Thread)

`public` `hasRights(mixed  $board, mixed  $thread_id, mixed  $user_id) : mixed`
`static` 

#### printChildPosts()




* Inherited from [\Thread](classes/Thread)

`public` `printChildPosts(mixed  $board,   $parent_id,   $depth = array(&quot;space&quot;)) : void`
`static` 

**See also**
- [\smartyresource_comments_get_childposts](../\smartyresource_comments_get_childposts)
##### Tags
- **DEPRECATED**: ??? 26.10.2018
- **desc**: Post-Recursion Function.
#### setLastSeen()




* Inherited from [\Thread](classes/Thread)

`public` `setLastSeen(mixed  $board, mixed  $thread_id) : mixed`
`static` 

#### setRights()




* Inherited from [\Thread](classes/Thread)

`public` `setRights(mixed  $board, mixed  $thread_id, mixed  $rights) : mixed`
`static` 






***
[\\](Home) » Classes » Thread