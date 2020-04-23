`models/forum.php`

---

## Forum




#### Package
zorg\Forum





### Overview

#### Public Properties
[#menus()](menus) | [#meta_description()](meta_description) | [#page_image()](page_image) | [#page_link()](page_link) | [#page_title()](page_title) | [#sidebar()](sidebar) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [assign_model_to_smarty()](#assign_model_to_smarty) | [editComment()](#editComment) | [showOverview()](#showOverview) | [showSearch()](#showSearch) | [showThread()](#showThread) | [threadNotFound()](#threadNotFound) | 



### Properties

#### menus




`public` `$menus`
* Inherited from [\MVC\Model](classes/MVCModel)


#### meta_description




`public` `$meta_description`
* Inherited from [\MVC\Model](classes/MVCModel)


#### page_image




`public` `$page_image`
* Inherited from [\MVC\Model](classes/MVCModel)


#### page_link




`public` `$page_link`
* Inherited from [\MVC\Model](classes/MVCModel)


#### page_title




`public` `$page_title`
* Inherited from [\MVC\Model](classes/MVCModel)


#### sidebar




`public` `$sidebar`
* Inherited from [\MVC\Model](classes/MVCModel)




### Methods

#### __construct()




* Inherited from [\MVC\Forum](classes/MVCForum)

`public` `__construct() : mixed`


#### assign_model_to_smarty()

Assign Model to $smarty Object


* Inherited from [\MVC\Model](classes/MVCModel)

`public` `assign_model_to_smarty(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### editComment()

Edit Comment


* Inherited from [\MVC\Forum](classes/MVCForum)

`public` `editComment(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showOverview()

Forum Overview


* Inherited from [\MVC\Forum](classes/MVCForum)

`public` `showOverview(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showSearch()

Comment Searchresults


* Inherited from [\MVC\Forum](classes/MVCForum)

`public` `showSearch(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showThread()

Forum Thread


* Inherited from [\MVC\Forum](classes/MVCForum)

`public` `showThread(object  $smarty, mixed  $thread_id, mixed  $thread_title = null) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### threadNotFound()

Forum Thread not found


* Inherited from [\MVC\Forum](classes/MVCForum)

`public` `threadNotFound(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added





***
[\\](Home) » Classes » Forum