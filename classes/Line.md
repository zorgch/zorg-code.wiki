`includes/graph.inc.php`

---

## Line
Copyright (C) 2003 Ashish Kasturia (ashish at 123ashish.com)

The Line Graph generator is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License
as published by the Free Software Foundation; either version 2
of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place - Suite 330, Boston, MA  02111-1307,
USA.



#### Package
zorg\Vendor
**See also**
- [](http://developers-heaven.net/display_source_code.php?id=117)
- [](http://www.123ashish.com/)




#### author
* [z]cylander
#### version
* `2.0` 
#### since
* `1.0` <cylander> File added
* `1.5` <cylander> zorg customizing
* `2.0` <inex> Fixed __construct, added Jahreszahlen

### Overview

#### Public Properties
[#axesCol()](axesCol) | [#barCol()](barCol) | [#bgCol()](bgCol) | [#dataSeriesLabels()](dataSeriesLabels) | [#dataValues()](dataValues) | [#dataXLabels()](dataXLabels) | [#dataXLabels2()](dataXLabels2) | [#height()](height) | [#image()](image) | [#title()](title) | [#titleCol()](titleCol) | [#width()](width) | 
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [AddValue()](#AddValue) | [InitializeColors()](#InitializeColors) | [SetAxesColor()](#SetAxesColor) | [SetBarColor()](#SetBarColor) | [SetBGColor()](#SetBGColor) | [SetBGGifImage()](#SetBGGifImage) | [SetBGJPEGImage()](#SetBGJPEGImage) | [SetBGPngImage()](#SetBGPngImage) | [SetDimensions()](#SetDimensions) | [SetSeriesLabels()](#SetSeriesLabels) | [SetTitle()](#SetTitle) | [SetTitleColor()](#SetTitleColor) | [spit()](#spit) | 



### Properties

#### axesCol




`public` `$axesCol`


#### barCol




`public` `$barCol`


#### bgCol




`public` `$bgCol`


#### dataSeriesLabels




`public` `$dataSeriesLabels`


#### dataValues




`public` `$dataValues`


#### dataXLabels




`public` `$dataXLabels`


#### dataXLabels2




`public` `$dataXLabels2`


#### height




`public` `$height`


#### image




`public` `$image`


#### title




`public` `$title`


#### titleCol




`public` `$titleCol`


#### width




`public` `$width`




### Methods

#### __construct()




* Inherited from [\Line](classes/Line)

`public` `__construct(mixed  $imgWidth = 600, mixed  $imgHeight = 300) : mixed`


##### Tags
- **version**: `2.0` 
- **since**: `1.0` <ashish> Original Method
- **since**: `2.0` <inex> 09.12.2019 Fixed Class constructor from "function Line()" => __construct(), added option to pass imgage width & height
#### AddValue()




* Inherited from [\Line](classes/Line)

`public` `AddValue(mixed  $xVal, mixed  $yVal, mixed  $xVal2) : mixed`


#### InitializeColors()




* Inherited from [\Line](classes/Line)

`public` `InitializeColors() : mixed`


#### SetAxesColor()




* Inherited from [\Line](classes/Line)

`public` `SetAxesColor(mixed  $bgR, mixed  $bgG, mixed  $bgB) : mixed`


#### SetBarColor()




* Inherited from [\Line](classes/Line)

`public` `SetBarColor(mixed  $bgR, mixed  $bgG, mixed  $bgB) : mixed`


#### SetBGColor()




* Inherited from [\Line](classes/Line)

`public` `SetBGColor(mixed  $bgR, mixed  $bgG, mixed  $bgB) : mixed`


#### SetBGGifImage()




* Inherited from [\Line](classes/Line)

`public` `SetBGGifImage(mixed  $file) : mixed`


#### SetBGJPEGImage()




* Inherited from [\Line](classes/Line)

`public` `SetBGJPEGImage(mixed  $file) : mixed`


#### SetBGPngImage()




* Inherited from [\Line](classes/Line)

`public` `SetBGPngImage(mixed  $file) : mixed`


#### SetDimensions()




* Inherited from [\Line](classes/Line)

`public` `SetDimensions(mixed  $width, mixed  $height) : mixed`


#### SetSeriesLabels()




* Inherited from [\Line](classes/Line)

`public` `SetSeriesLabels(mixed  $labels) : mixed`


#### SetTitle()




* Inherited from [\Line](classes/Line)

`public` `SetTitle(mixed  $title) : mixed`


#### SetTitleColor()




* Inherited from [\Line](classes/Line)

`public` `SetTitleColor(mixed  $bgR, mixed  $bgG, mixed  $bgB) : mixed`


#### spit()

Spit out the graph


* Inherited from [\Line](classes/Line)

`public` `spit(mixed  $type) : mixed`


##### Tags
- **version**: `3.0` 
- **since**: `1.0` <ashish> Original Method
- **since**: `2.0` <cylander> zorg customizing, disabled some defaults
- **since**: `2.5` <cylander> added option for 2nd x-axis label bar (Jahreszahlen)
- **since**: `3.0` <inex> 09.12.2019 Enabled 2nd x-axis label by [z]cylander, some Styling improvement





***
[\\](Home) » Classes » Line