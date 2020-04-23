`includes/forum.inc.php`

---

## Comment
In dieser Klasse befinden sich alle Funktionen zum Commenting-System



#### Package
zorg\Forum




#### author
* [z]biko
#### version
* `1.0` 

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[compile_template()](#compile_template) | [formatPost()](#formatPost) | [getBoardlink()](#getBoardlink) | [getChildPostsFormFields()](#getChildPostsFormFields) | [getHTMLadditional()](#getHTMLadditional) | [getLink()](#getLink) | [getLinkComment()](#getLinkComment) | [getLinkThread()](#getLinkThread) | [getNumChildposts()](#getNumChildposts) | [getParentid()](#getParentid) | [getRecordset()](#getRecordset) | [getSummary()](#getSummary) | [getThreadid()](#getThreadid) | [getTitle()](#getTitle) | [highliteKeyword()](#highliteKeyword) | [isThread()](#isThread) | [markasread()](#markasread) | [markasunread()](#markasunread) | [post()](#post) | [update()](#update) | 





### Methods

#### compile_template()

Kompiliert ein Comment als Smarty-Template Resource


* Inherited from [\Comment](classes/Comment)

`public` `compile_template(int  $thread_id, int  $comment_id, string  $board = &#039;f&#039;) : bool`
`static` 

**See also**
- [comments.res.php]()
- [\smartyresource_comments_get_template()](../\smartyresource_comments_get_template())
##### Tags
- **author**: [z]biko
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` 05.11.2018 method ehnaced with code & query optimizations
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $smarty Globales Class-Object mit allen Smarty-Methoden
#### formatPost()

Macht Textformatierungen fürs Forum


* Inherited from [\Comment](classes/Comment)

`public` `formatPost(string  $text) : string`
`static` 

##### Tags
- **author**: [z]biko
- **version**: `1.0` 
- **since**: `1.0` method added
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
#### getBoardlink()

Get link for a Board


* Inherited from [\Comment](classes/Comment)

`public` `getBoardlink(string  $board) : object`
`static` 

##### Tags
- **author**: [z]biko
- **version**: `1.0` 
- **since**: `1.0` method added
#### getChildPostsFormFields()




* Inherited from [\Comment](classes/Comment)

`public` `getChildPostsFormFields(mixed  $id, mixed  $parent_id, mixed  $comment_id, mixed  $depth) : mixed`
`static` 

#### getHTMLadditional()




* Inherited from [\Comment](classes/Comment)

`public` `getHTMLadditional(object  $rs, array  $himages) : string`
`static` 

**See also**
- [HTML der &quot;Additional Posts&quot; Teile](../\smartyresource_comments_get_childposts)
##### Tags
- **DEPRECATED**: ??? 26.10.2018
- **author**: [z]biko
- **version**: `1.0` 
- **since**: `1.0` method added
#### getLink()

Link to a Comment


* Inherited from [\Comment](classes/Comment)

`public` `getLink(string  $board, int  $parent_id, int  $comment_id, int  $thread_id) : string`
`static` 

**See also**
- [.htaccess]()
##### Tags
- **author**: [z]biko, IneX
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` 26.10.2018 added $addUrlParameters to make Link work with routes (e.g. /thread/23/?parent_id=5 vs. /gallery.php?show=pic&picID=23)
#### getLinkComment()

Get link for a Comment


* Inherited from [\Comment](classes/Comment)

`public` `getLinkComment(int  $comment_id) : string`
`static` 

##### Tags
- **author**: [z]biko
- **version**: `1.0` 
- **since**: `1.0` method added
#### getLinkThread()

Link to a Thread


* Inherited from [\Comment](classes/Comment)

`public` `getLinkThread(mixed  $board, mixed  $thread_id, string  $output_html = true) : string`
`static` 

##### Tags
- **author**: [z]biko, IneX
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` 26.10.2018 added $output_html-Parameter & return only for Thread-URL
#### getNumChildposts()

Anzahl Kinder-Objekte zu beliebigem Post ermitteln


* Inherited from [\Comment](classes/Comment)

`public` `getNumChildposts(string  $board, int  $comment_id) : int`
`static` 

##### Tags
- **author**: [z]biko
- **version**: `1.0` 
- **since**: `1.0` method added
- **FIXME**: switch Reihenfolge der params (so wie sonst auch überall): $board <--> $comment_id
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
#### getParentid()

Get a Comment&#039;s Parent-Comment-ID


* Inherited from [\Comment](classes/Comment)

`public` `getParentid(int  $comment_id, int  $height = null) : int`
`static` 

##### Tags
- **author**: [z]biko
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` 27.11.2018 Fixed passing any $height integer to this method caused an eternal loop
#### getRecordset()

Fetches a Post and returns its Recordset


* Inherited from [\Comment](classes/Comment)

`public` `getRecordset(int  $id) : \arr|bool`
`static` 

##### Tags
- **author**: [z]biko
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` 06.11.2018 added parameter validation
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### getSummary()

Schnipsel/Auszug eines Kommentars holen.


* Inherited from [\Comment](classes/Comment)

`public` `getSummary(string  $text, int  $length = 20) : string`
`static` 

**See also**
- [remove_html(), text_width(), t()]()
##### Tags
- **version**: `1.1` 
- **since**: `1.0` <inex> 19.08.2019 method added
- **since**: `1.1` <inex> 15.01.2019 enhanced to also remove Smarty curly brackets { and }
#### getThreadid()




* Inherited from [\Comment](classes/Comment)

`public` `getThreadid(mixed  $board,   $id) : int`
`static` 

##### Tags
- **desc**: Holt den Thread-Id eines Posts oder Threads.

WICHTIG! UNBEDINGT SO LASSEN!
#### getTitle()

Den Titel eines Kommentars holen.


* Inherited from [\Comment](classes/Comment)

`public` `getTitle(string  $text, int  $length = 20, string  $if_empty_use_this = null) : string`
`static` 

**See also**
- [remove_html(), text_width()]()
##### Tags
- **author**: [z]biko, IneX
- **version**: `2.1` 
- **since**: `1.0` <biko> method added
- **since**: `2.0` <inex> 24.09.2018 method uses now text_width() util-function
- **since**: `2.1` <inex> 15.01.2019 enhanced to also remove Smarty curly brackets { and }
#### highliteKeyword()




* Inherited from [\Comment](classes/Comment)

`public` `highliteKeyword(mixed  $keyword, mixed  $text) : mixed`
`static` 

#### isThread()

Prüft, ob der Comment im therads-table eingetragen ist (= thread start)


* Inherited from [\Comment](classes/Comment)

`public` `isThread(  $board,   $id) : bool`
`static` 

##### Tags
- **author**: IneX
- **date**: 16.03.2008
- **desc**: Prüft ob der Comment ein Thread ist
#### markasread()

Mark Comment as &#039;read&#039;


* Inherited from [\Comment](classes/Comment)

`public` `markasread(mixed  $comment_id, mixed  $user_id) : mixed`
`static` 

#### markasunread()




* Inherited from [\Comment](classes/Comment)

`public` `markasunread(mixed  $comment_id) : mixed`
`static` 

#### post()

Post Comment to Board


* Inherited from [\Comment](classes/Comment)

`public` `post(mixed  $parent_id, mixed  $board, mixed  $user_id, mixed  $text, mixed  $msg_users = NULL) : mixed`
`static` 

##### Tags
- **version**: `3.2` 
- **since**: `1.0` <biko> method added
- **since**: `2.0` <inex> added Activities
- **since**: `3.0` <inex> various code optimizations, new notification class used
- **since**: `3.1` <inex> minor code optimizations, changed Forum Activity-Notification only if new Forum-Thread
- **since**: `3.2` <inex> 27.09.2019 changed INSERT to use $db->insert()
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
- **global**: object $notification Globales Class-Object mit allen Notification-Methoden
#### update()

Comment update

> Update contents of an existing Comment (e.g. via Comment Edit Form)
* Inherited from [\Comment](classes/Comment)

`public` `update(int  $comment_id, array  $comment_data_updated) : mixed`
`static` 

**See also**
- [/actions/comment_edit.php]()
##### Tags
- **author**: IneX
- **version**: `2.0` 
- **since**: `1.0` 26.11.2018 method moved to Comment-Class from /actions/comment_edit.php
- **since**: `2.0` 27.11.2018 updated to use new $notifcation Class & some code and query optimizations
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
- **global**: object $notification Globales Class-Object mit allen Notification-Methoden





***
[\\](Home) » Classes » Comment