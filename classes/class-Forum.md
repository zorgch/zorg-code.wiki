`www/models/forum.php`

---

## Forum




#### Package
zorg\Forum





### Overview

#### Public Properties
[menus()](#menus) | [meta_description()](#meta_description) | [page_image()](#page_image) | [page_link()](#page_link) | [page_title()](#page_title) | [sidebar()](#sidebar) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [assign_model_to_smarty()](#assign_model_to_smarty) | [editComment()](#editComment) | [showOverview()](#showOverview) | [showSearch()](#showSearch) | [showThread()](#showThread) | [threadNotFound()](#threadNotFound) | 



### Properties

#### menus




`public` `$menus`
* Inherited from [\MVC\Model](class-Model)


#### meta_description




`public` `$meta_description`
* Inherited from [\MVC\Model](class-Model)


#### page_image




`public` `$page_image`
* Inherited from [\MVC\Model](class-Model)


#### page_link




`public` `$page_link`
* Inherited from [\MVC\Model](class-Model)


#### page_title




`public` `$page_title`
* Inherited from [\MVC\Model](class-Model)


#### sidebar




`public` `$sidebar`
* Inherited from [\MVC\Model](class-Model)




### Methods

#### __construct()




* Inherited from [\MVC\Forum](class-Forum)

`public` `__construct() : mixed`


#### assign_model_to_smarty()

Assign Model to $smarty Object


* Inherited from [\MVC\Model](class-Model)

`public` `assign_model_to_smarty(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` `29.08.2019` `inex` method added
#### editComment()

Edit Comment


* Inherited from [\MVC\Forum](class-Forum)

`public` `editComment(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` `29.08.2019` `inex` method added
#### showOverview()

Forum Overview


* Inherited from [\MVC\Forum](class-Forum)

`public` `showOverview(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` `29.08.2019` `inex` method added
#### showSearch()

Comment Searchresults


* Inherited from [\MVC\Forum](class-Forum)

`public` `showSearch(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` `29.08.2019` `inex` method added
#### showThread()

Forum Thread


* Inherited from [\MVC\Forum](class-Forum)

`public` `showThread(object  $smarty, mixed  $thread_id, mixed  $thread_title = null) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` `29.08.2019` `inex` method added
#### threadNotFound()

Forum Thread not found


* Inherited from [\MVC\Forum](class-Forum)

`public` `threadNotFound(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` `29.08.2019` `inex` method added





***
[\\](Home) » Classes » Forum