`includes/stats.inc.php`

---

## ZorgStatistics




#### Package
zorg\System




#### author
* IneX
#### date
* 03.09.2018
#### version
* `1.0` 
#### since
* `1.0` Class added with first version of methods

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[bugs_created()](#bugs_created) | [comments_created()](#comments_created) | [threads_created()](#threads_created) | 





### Methods

#### bugs_created()

Bugtracker reported Bugs statistic


* Inherited from [\ZorgStatistics](classes/ZorgStatistics)

`public` `bugs_created(\date  $from, \date  $to) : array|bool`


##### Tags
- **author**: IneX
- **date**: 03.09.2018
- **version**: `1.0` 
- **since**: `1.0` method added
- **global**: object	$db		Globales Class-Object mit allen MySQL-Methoden
#### comments_created()

Comments created statistics


* Inherited from [\ZorgStatistics](classes/ZorgStatistics)

`public` `comments_created(\date  $from, \date  $to, bool  $include_comments_threads = FALSE) : int|bool`


**See also**
- [forum.inc.php]()
##### Tags
- **author**: IneX
- **date**: 03.09.2018
- **version**: `1.0` 
- **since**: `1.0` method added
- **global**: object	$db		Globales Class-Object mit allen MySQL-Methoden
#### threads_created()

Threads created statistics


* Inherited from [\ZorgStatistics](classes/ZorgStatistics)

`public` `threads_created(\date  $from, \date  $to) : int|bool`


**See also**
- [forum.inc.php]()
##### Tags
- **author**: IneX
- **date**: 03.09.2018
- **version**: `1.0` 
- **since**: `1.0` method added
- **global**: object	$db		Globales Class-Object mit allen MySQL-Methoden





***
[\\](Home) » Classes » ZorgStatistics