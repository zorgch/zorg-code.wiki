`models/gallery.php`

---

## Gallery




#### Package
zorg\Gallery





### Overview

#### Public Properties
[#menus()](menus) | [#meta_description()](meta_description) | [#page_image()](page_image) | [#page_link()](page_link) | [#page_title()](page_title) | [#sidebar()](sidebar) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [assign_model_to_smarty()](#assign_model_to_smarty) | [setAlbumId()](#setAlbumId) | [showAlbum()](#showAlbum) | [showAlbumedit()](#showAlbumedit) | [showFacetagging()](#showFacetagging) | [showOverview()](#showOverview) | [showPic()](#showPic) | 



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




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `__construct() : mixed`


#### assign_model_to_smarty()

Assign Model to $smarty Object


* Inherited from [\MVC\Model](classes/MVCModel)

`public` `assign_model_to_smarty(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### setAlbumId()




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `setAlbumId(int  $album_id = null, int  $pic_id = null) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showAlbum()




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `showAlbum(object  $smarty, mixed  $album_id) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showAlbumedit()




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `showAlbumedit(object  $smarty, mixed  $album_id) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showFacetagging()




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `showFacetagging(mixed  $page_index = null) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 15.12.2019 method added
- **global**: object $smarty Smarty Class-Object
#### showOverview()




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `showOverview(object  $smarty) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added
#### showPic()




* Inherited from [\MVC\Gallery](classes/MVCGallery)

`public` `showPic(object  $smarty, mixed  $user, mixed  $pic_id, mixed  $album_id = null) : mixed`


##### Tags
- **version**: `1.0` 
- **since**: `1.0` <inex> 29.08.2019 method added





***
[\\](Home) » Classes » Gallery