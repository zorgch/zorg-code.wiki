`includes/poll.inc.php`

---

## Polls




#### Package
zorg\Polls





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[show()](#show) | [user_has_vote_permission()](#user_has_vote_permission) | 





### Methods

#### show()

Poll anzeigen


* Inherited from [\Polls](classes/Polls)

`public` `show(  $id) : string`


**See also**
- [templates/layout/partials/polls/poll.tpl]()
- [\self::user_has_vote_permission()](\self::user_has_vote_permission())
##### Tags
- **author**: ?, IneX
- **version**: `3.0` 
- **since**: `1.0` function added
- **since**: `1.5` 04.02.2018 moved Strings used to Global Strings
- **since**: `2.0` 11.09.2018 fixed SQL-Query (Polls were broken for not-loggedin users)
- **since**: `3.0` 11.09.2018 fixed @TODO Extract HTML-View into Template-File and use $smarty->display()
- **since**: `3.1` 19.02.2019 code optimizations, moved function inside class
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
#### user_has_vote_permission()

Check User Vote-Permissions on Poll


* Inherited from [\Polls](classes/Polls)

`public` `user_has_vote_permission(string  $poll_type) : bool`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` function added
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen





***
[\\](Home) » Classes » Polls