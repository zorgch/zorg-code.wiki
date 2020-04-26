`www/includes/activities.inc.php`

---

## Activities
In dieser Klasse befinden sich alle Funktionen zur Steuerung der Activities



#### Package
zorg\Activities




#### author
* IneX
#### date
* 13.09.2009
#### version
* `3.0` 
#### since
* `1.0` `13.09.2009` initial release
* `2.0` `18.08.2012` added RSS-Feed for Activities
* `3.0` `16.05.2018` added Twitter-Notifications for new Activities

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[addActivity()](#addActivity) | [checkAllowActivities()](#checkAllowActivities) | [countActivities()](#countActivities) | [getActivities()](#getActivities) | [getActivitiesDaily()](#getActivitiesDaily) | [getActivitiesRSS()](#getActivitiesRSS) | [getActivityOwner()](#getActivityOwner) | [hasRated()](#hasRated) | [notify()](#notify) | [rate()](#rate) | [remove()](#remove) | [unrate()](#unrate) | [update()](#update) | 





### Methods

#### addActivity()

Activity hinzufügen


* Inherited from [\Activities](class-Activities)

`public` `addActivity(int  $fromUser, int  $forUser, string  $activity, string  $activityArea = NULL, mixed  $values = NULL) : bool`
`static` 

**Uses**
[\Activities::checkAllowActivities()](\Activities::checkAllowActivities())
[Telegram::send::message()]()
##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `4.0` 
- **since**: `1.0` `13.09.2009` initial release
- **since**: `2.0` `16.05.2018` added Telegram Notification for new Activities
- **since**: `2.1` `16.05.2018` Changed to new Telegram Notification-Method
- **since**: `3.0` `02.09.2018` Added exception handling & boolean return, changed Activities to support Placeholders from strings.array.php
- **since**: `4.0` `30.10.2018` Enabled self::checkAllowActivities() for User-ID, if "activities_allowed" is set to "ON"
- **global**: object	$db				Globales Class-Object mit allen MySQL-Methoden
- **global**: object	$user			Globales Class-Object mit den User-Methoden & Variablen
- **global**: object	$telegram		Globales Class-Object mit den Telegram-Methoden
#### checkAllowActivities()

Activity darf geloggt werden

> Prüft ob der User in seinem Profil das loggen von Activities deaktiviert hat
Wichtig: prüft auf passable $user_id, weil Activities nicht immer per se für
den aktiven / auslösenden User sind! Deshalb nicht $user->id verwendet.
* Inherited from [\Activities](class-Activities)

`public` `checkAllowActivities(int  $user_id) : bool`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `2.0` 
- **since**: `1.0` `13.09.2009` initial release
- **since**: `2.0` `30.10.2018` method updated
- **global**: object	$db 	Globales Class-Object mit allen MySQL-Methoden
#### countActivities()

Activities zählen


* Inherited from [\Activities](class-Activities)

`public` `countActivities(int  $user_id) : int`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `1.0` 
- **since**: `1.0` initial release
- **global**: object	$db 	Globales Class-Object mit allen MySQL-Methoden
#### getActivities()

Activities Log


* Inherited from [\Activities](class-Activities)

`public` `getActivities(int  $owner, int  $start, int  $limit = 23, \date  $date = &#039;&#039;) : array|bool`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `2.1` 
- **since**: `1.0` `13.09.2009` initial release
- **since**: `2.0` `04.09.2018` Added exception handling & boolean return, added support for Activity-Placeholders from strings.array.php
- **since**: `2.1` `05.12.2018` fixed wrong usage of t() causing a lot of log errors and broken activity-stream
- **TODO**: Activity-Area wurde entfernt... ev. doch nötig?
- **global**: object	$db				Globales Class-Object mit allen MySQL-Methoden
#### getActivitiesDaily()

Daily Activities Summary
Gibt alle Activities eines Tages zusammengefasst aus


* Inherited from [\Activities](class-Activities)

`public` `getActivitiesDaily(\date  $date, int  $num = 5, string  $format = &#039;html&#039;) : string`
`static` 

##### Tags
- **author**: IneX
- **date**: 26.05.2018
- **version**: `1.0` 
- **since**: `1.0` initial release
- **FIXME**: Not yet implemented, finish method
- **global**: object	$db 	Globales Class-Object mit allen MySQL-Methoden
#### getActivitiesRSS()

Activities als RSS ausgeben
(kann mit RSS Readern abonniert werden)


* Inherited from [\Activities](class-Activities)

`public` `getActivitiesRSS(int  $num) : string`
`static` 

##### Tags
- **author**: IneX
- **date**: 18.08.2012
- **version**: `1.0` 
- **since**: `1.0` `18.08.2012` initial release
- **global**: object	$db 	Globales Class-Object mit allen MySQL-Methoden
#### getActivityOwner()

Activity Owner
(Gibt die User ID des Activity Owners zurück)


* Inherited from [\Activities](class-Activities)

`public` `getActivityOwner(int  $activity_id) : int`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `1.0` 
- **since**: `1.0` initial release
- **global**: object	$db 		Globales Class-Object mit allen MySQL-Methoden
#### hasRated()

Activity durch User bereits bewertet


* Inherited from [\Activities](class-Activities)

`public` `hasRated(int  $activity_id, int  $user_id) : mixed`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `1.0` 
- **since**: `1.0` initial release
- **global**: object	$db			Globales Class-Object mit allen MySQL-Methoden
#### notify()

Activity notifications
Triggers Telegram-Messenger updates for an Activity


* Inherited from [\Activities](class-Activities)

`public` `notify(int  $fromUser, int  $forUser, string  $activity, string  $activityArea = NULL, mixed  $values = NULL) : bool`
`static` 

**See also**
- [\checkAllowActivities()](\checkAllowActivities())
##### Tags
- **author**: IneX
- **date**: 18.09.2018
- **version**: `1.0` 
- **since**: `1.0` `13.09.2009` method added
- **global**: object	$user			Globales Class-Object mit den User-Methoden & Variablen
- **global**: object	$telegram		Globales Class-Object mit den Telegram-Methoden
#### rate()

Activity bewerten


* Inherited from [\Activities](class-Activities)

`public` `rate(int  $activity_id, string  $rating) : mixed`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `1.0` 
- **since**: `1.0` initial release
- **FIXME**: Modifier addslahes() für $rating könnte zu Problemen führen wegen der 20 Zeichen Begrenzung!
- **FIXME**: Eventuell muss noch ein header("Location: URL") hinzugefügt werden, weil man sonst im Leeren landet?
- **TODO**: Kein Rating von 1-5, sondern nur ein Like / Disklike machen
- **global**: object	$db			Globales Class-Object mit allen MySQL-Methoden
- **global**: object	$user		Globales Class-Object mit den User-Methoden & Variablen
#### remove()

Activity entfernen


* Inherited from [\Activities](class-Activities)

`public` `remove(int  $activity_id) : bool`
`static` 

**See also**
- [\Activities::getActivityOwner()](\Activities::getActivityOwner())
- [AJAX-Action in delete-activity](https://github.com/zorgch/zorg-code/blob/master/www/js/ajax/activities/delete-activity.php)
##### Tags
- **author**: IneX
- **date**: 24.07.2018
- **version**: `2.0` 
- **since**: `1.0` `13.09.2009` initial release
- **since**: `2.0` `24.07.2018` minor update to work with AJAX-Request
- **global**: object	$user		Globales Class-Object mit den User-Methoden & Variablen
- **global**: object	$db 		Globales Class-Object mit allen MySQL-Methoden
#### unrate()

Activity Bewertung entfernen


* Inherited from [\Activities](class-Activities)

`public` `unrate(int  $activity_id) : mixed`
`static` 

##### Tags
- **author**: IneX
- **date**: 13.09.2009
- **version**: `1.0` 
- **since**: `1.0` initial release
- **TODO**: Eventuell muss noch ein header("Location: URL") hinzugefügt werden, weil man sonst im Leeren landet?
- **global**: object	$db			Globales Class-Object mit allen MySQL-Methoden
- **global**: object	$user		Globales Class-Object mit den User-Methoden & Variablen
#### update()

Activity aktualisieren


* Inherited from [\Activities](class-Activities)

`public` `update(int  $activity_id, array  $newValues) : bool`
`static` 

##### Tags
- **author**: IneX
- **date**: 16.05.2018
- **version**: `2.0` 
- **since**: `1.0` `16.05.2018` initial release
- **since**: `2.0` `04.09.2018` enhanced method to work with updating new values
- **global**: object	$user		Globales Class-Object mit den User-Methoden & Variablen
- **global**: object	$db 		Globales Class-Object mit allen MySQL-Methoden





***
[\\](Home) » Classes » Activities