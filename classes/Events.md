`includes/events.inc.php`

---

## Events
In dieser Klasse befinden sich alle Funktionen für die Events



#### Package
zorg\Events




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
[getEvent()](#getEvent) | [getEventExcerpt()](#getEventExcerpt) | [getEventLink()](#getEventLink) | [getEventName()](#getEventName) | [getEventNewest()](#getEventNewest) | [getEvents()](#getEvents) | [getNext()](#getNext) | [getNumNewEvents()](#getNumNewEvents) | [getVisitors()](#getVisitors) | [getYears()](#getYears) | [hasJoined()](#hasJoined) | 





### Methods

#### getEvent()




* Inherited from [\Events](classes/Events)

`public` `getEvent(mixed  $event_id) : mixed`
`static` 

#### getEventExcerpt()

Returns a specific amount of the Description of an Event


* Inherited from [\Events](classes/Events)

`public` `getEventExcerpt(  $text,   $length = 50) : string`
`static` 

##### Tags
- **author**: IneX
- **date**: 18.08.2012
#### getEventLink()

Returns the Link to an Event based on a given ID
URL Format: /event/[year]/[month]/[day]/[event-id|eventname]


* Inherited from [\Events](classes/Events)

`public` `getEventLink(int  $event_id) : string|bool`
`static` 

**See also**
- [index.php]()
##### Tags
- **author**: IneX
- **date**: 20.09.2018
- **version**: `1.0` 
- **since**: `1.0` function added
#### getEventName()

Returns the Title of an Event based on a given ID


* Inherited from [\Events](classes/Events)

`public` `getEventName(  $event_id) : string`
`static` 

##### Tags
- **author**: IneX
- **date**: 18.08.2012
#### getEventNewest()




* Inherited from [\Events](classes/Events)

`public` `getEventNewest() : mixed`
`static` 

#### getEvents()




* Inherited from [\Events](classes/Events)

`public` `getEvents(mixed  $year) : mixed`
`static` 

#### getNext()

Bevorstehende Events suchen
Findet alle Events der nächsten 7 Tagen und gibt diese als PHP-Array zurück


* Inherited from [\Events](classes/Events)

`public` `getNext() : array`
`static` 

**See also**
- [/includes/smarty.fnc.php]()
##### Tags
- **version**: `1.1` 
- **since**: `1.0` Method added
- **since**: `1.1` <inex> 17.04.2020 SQL Slow-Query optimization
- **global**: object $user Globales Class-Object mit den User-Methoden & Variablen
- **global**: object $db Globales Class-Object mit allen MySQL-Methoden
#### getNumNewEvents()




* Inherited from [\Events](classes/Events)

`public` `getNumNewEvents() : mixed`
`static` 

#### getVisitors()




* Inherited from [\Events](classes/Events)

`public` `getVisitors(mixed  $event_id) : mixed`
`static` 

#### getYears()




* Inherited from [\Events](classes/Events)

`public` `getYears() : mixed`
`static` 

#### hasJoined()




* Inherited from [\Events](classes/Events)

`public` `hasJoined(mixed  $user_id, mixed  $event_id) : mixed`
`static` 






***
[\\](Home) » Classes » Events