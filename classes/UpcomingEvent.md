`includes/events.inc.php`

---

## UpcomingEvent




#### Package
zorg\Events




#### author
* IneX
#### date
* 12.06.2018
#### version
* `1.0` 
#### since
* `1.0` 

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[notify()](#notify) | 





### Methods

#### getUpcomingEvent()

Check &amp; return Data of upcoming Event


* Inherited from [\UpcomingEvent](classes/UpcomingEvent)

`private` `getUpcomingEvent(int  $hours_until_start) : array|null`


**See also**
- [\GoogleMapsApi::geocode()](\GoogleMapsApi::geocode())
##### Tags
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
- **global**: object $googleMapsApi Globales Class-Object mit den Google Maps API-Methoden
#### notify()

Telegram Notification for an upcoming Event


* Inherited from [\UpcomingEvent](classes/UpcomingEvent)

`public` `notify(int  $starts_in_hours = null) : bool`


**See also**
- [Telegram::send::event()]()
- [\UpcomingEvent::getUpcomingEvent()](\UpcomingEvent::getUpcomingEvent())
##### Tags
- **global**: object $telegram Globales Class-Object mit den Telegram-Methoden





***
[\\](Home) » Classes » UpcomingEvent