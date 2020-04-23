`includes/notifications.inc.php`

---

## Notification
In dieser Klasse befinden sich alle Funktionen zum Senden von Notifications an User



#### Package
zorg\Usersystem




#### author
* IneX
#### version
* `1.0` 
#### since
* `1.0` <inex> 21.10.2018 Class added

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[send()](#send) | 





### Methods

#### check()

Check if a User&#039;s Notification type setting is set to TRUE


* Inherited from [\Notification](classes/Notification)

`private` `check(string  $notification_source, string  $notification_type, int  $user_id) : bool`


##### Tags
- **author**: IneX
- **since**: `1.0` 
- **version**: `1.0` <inex> 04.10.2018 method added
- **version**: `2.0` <inex> 21.10.2018 method moved from class usersystem() to class Notification()
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### get()

Get a User&#039;s ENABLED Notification types


* Inherited from [\Notification](classes/Notification)

`private` `get(int  $user_id) : array`


**See also**
- [usersystem::$default_notifications, usersystem::$notifications]()
##### Tags
- **author**: IneX
- **since**: `1.0` 
- **version**: `1.0` <inex> 21.10.2018 method added
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
#### send()

Send a Notification to a User
Schickt eine Notification an einen User über die aktivierten Kanäle


* Inherited from [\Notification](classes/Notification)

`public` `send(int  $user_id, string  $notification_source, array  $content) : bool`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` <inex> 21.10.2018 method added
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
- **global**: object $telegram Globales Class-Object mit den Telegram-Methoden
#### sendEmailNotification()

E-Mail Hinweis über neue Nachricht senden

> Generiert eine E-Mail um einen Benutzer auf eine neue persönliche Nachricht hinzuweisen
* Inherited from [\Notification](classes/Notification)

`private` `sendEmailNotification(int  $from_user_id, int  $to_user_id, string  $titel, string  $text) : bool`


##### Tags
- **author**: IneX
- **version**: `2.0` 
- **version**: `2.0` <inex> 21.10.2018 method moved from class Messagesystem() to class Notification()
- **since**: `1.0` <inex> 15.05.2009 method added
- **global**: object	$db				Globales Class-Object mit allen MySQL-Methoden
- **global**: object	$user			Globales Class-Object mit den User-Methoden & Variablen





***
[\\](Home) » Classes » Notification