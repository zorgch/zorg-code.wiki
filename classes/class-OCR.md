`www/includes/ocr.inc.php`

---

## OCR
Schrifterkennung aus bildern, welche mit php generiert wurden.
requires: gdlib



#### Package
Default




#### author
* [z]biko
#### date
* 11.10.2004

### Overview

#### Public Properties
[_font_height()](#_font_height) | [_font_width()](#_font_width) | [font()](#font) | 
#### Constants
_No constants found_
#### Public Methods
[_bitmap_eq()](#_bitmap_eq) | [_font_bitmap()](#_font_bitmap) | [_scan()](#_scan) | [OCR()](#OCR) | [scan_image()](#scan_image) | [scan_url()](#scan_url) | 



### Properties

#### _font_height




`public` `$_font_height`


#### _font_width




`public` `$_font_width`


#### font




`public` `$font`




### Methods

#### _bitmap_eq()




* Inherited from [\OCR](class-OCR)

`public` `_bitmap_eq(mixed  $bitmap1, mixed  $bitmap2, mixed  $tolerance) : mixed`


#### _font_bitmap()




* Inherited from [\OCR](class-OCR)

`public` `_font_bitmap(mixed  $img, mixed  $fontcolor, mixed  $x, mixed  $y) : mixed`


#### _scan()




* Inherited from [\OCR](class-OCR)

`public` `_scan(mixed  $img, mixed  $fontcolor, mixed  $char, mixed  $x, mixed  $y, mixed  $tolerance) : mixed`


#### OCR()

Klassenkonstruktor - $fonttype als int-Kennung der gdlib


* Inherited from [\OCR](class-OCR)

`public` `OCR(mixed  $fonttype, mixed  $fontset = array()) : mixed`


##### Tags
- **params**: int $fonttype
#### scan_image()




* Inherited from [\OCR](class-OCR)

`public` `scan_image(mixed  $img, mixed  $fontcolor, mixed  $x, mixed  $y, mixed  $wdt, mixed  $hgt, mixed  $tolerance) : mixed`


#### scan_url()




* Inherited from [\OCR](class-OCR)

`public` `scan_url(mixed  $url, mixed  $mime, mixed  $fontcolor, mixed  $x, mixed  $y, mixed  $wdt, mixed  $hgt, mixed  $tolerance) : mixed`







***
[\\](Home) » Classes » OCR