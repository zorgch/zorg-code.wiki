`www/includes/sunrise.inc.php`

---

## Astro_Sunrise




#### Package
zorg\Layout




#### author
* Bolli <bbolli@ewanet.ch>
#### version
* $Id: sunrise.inc.php 208 2004-05-08 17:12:27Z bb $
#### date
* 14.12.2003
#### var
* `Array` 
* `Array` 
* `Array` 
* `Array` 
* `Array` 
* `Array` 
* `Array` 
* `Array` 
* `Array` 

### Overview

#### Public Properties
[last_utc()](#last_utc) | [lat()](#lat) | [lon()](#lon) | [mday()](#mday) | [month()](#month) | [R()](#R) | [twilight()](#twilight) | [tz()](#tz) | [yday()](#yday) | [year()](#year) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [calcSunrise()](#calcSunrise) | [getCoords()](#getCoords) | [getDate()](#getDate) | [getLastSwatchBeat()](#getLastSwatchBeat) | [getSunrise()](#getSunrise) | [getSunset()](#getSunset) | [getTimezone()](#getTimezone) | [setCoords()](#setCoords) | [setDate()](#setDate) | [setTimestamp()](#setTimestamp) | [setTimezone()](#setTimezone) | [setTwilight()](#setTwilight) | 



### Properties

#### last_utc

time calculation


`public` `$last_utc : int`

Array: UNIX timestamp of last calculation
#### lat

coordinates to calculate sunrise/sunset for


`public` `$lat : int`

Array: -90..+90; &gt; 0 is north of the equator
#### lon

coordinates to calculate sunrise/sunset for


`public` `$lon : int`

Array: -180..+180; &gt; 0 is east of Greenwich
#### mday

date


`public` `$mday : int`

Array: day of the month
#### month

date


`public` `$month : int`

Array
#### R

Twilight calculation


`public` `$R : int`

Array: radius used for twilight calculation
#### twilight

Twilight values


`public` `$twilight : array`

Array: Array containing sunrise/sunset, civil twilight, nautical twilight, astronomical twilight
#### tz

date


`public` `$tz : int`

Array: timezone offset in hours, &gt; 0 is east of GMT, &lt; 0 is west
#### yday

date


`public` `$yday : int`

Array: day of the year
#### year

date


`public` `$year : int`

Array: 4 digits, please


### Methods

#### __construct()

Astro Sunrise Twilight setzen


* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `__construct() : mixed`


#### calcSunrise()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `calcSunrise(mixed  $isRise) : mixed`


#### getCoords()

Get coordinates


* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `getCoords() : mixed`


**See also**
- [\self::setCoords()](\self::setCoords())
#### getDate()

Get date


* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `getDate() : mixed`


**See also**
- [\self::setDate()](\self::setDate())
#### getLastSwatchBeat()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `getLastSwatchBeat() : mixed`


#### getSunrise()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `getSunrise() : mixed`


#### getSunset()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `getSunset() : mixed`


#### getTimezone()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `getTimezone() : mixed`


#### setCoords()

Set coordinates


* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `setCoords(int  $lat, int  $lon) : mixed`


##### Tags
- **var**: `Array` Store current Latitude Value
- **var**: `Array` Store current Longitude Value
#### setDate()

Set date


* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `setDate(int  $year, int  $month, int  $mday) : mixed`


##### Tags
- **var**: `Array` 
- **var**: `Array` 
- **var**: `Array` 
#### setTimestamp()

Set timestamp


* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `setTimestamp(int  $time) : mixed`


**See also**
- [\self::setDate()](\self::setDate())
#### setTimezone()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `setTimezone(mixed  $tz) : mixed`


#### setTwilight()




* Inherited from [\Astro_Sunrise](class-Astro_Sunrise)

`public` `setTwilight(mixed  $type) : mixed`







***
[\\](Home) » Classes » Astro_Sunrise