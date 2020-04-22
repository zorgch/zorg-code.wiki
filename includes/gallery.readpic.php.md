`includes/gallery.readpic.phpgallery.readpic.php`

## Gallery-Pic holen
This script reads a gallery-pic (they aren't in a public directory).
It uses the standard session of the User.

### Package
\zorg\Gallery
### author
<p>[z]biko</p>
<p>IneX</p>
### version
`3.0` 
### since
`1.0` <p>file &amp; functions added initially</p>
`2.0` <p>added check for valid GET-Parameters, refactored Caching &amp; HTTP-Headers, added Movie-File output variations</p>
`3.0` <inex> 14.11.2019 GV Beschluss 2018: added check if User is logged-in & Vereinsmitglied
### param
<p>Passed integer &gt; 0 of an existing Gallery Pic ID</p>
### return
<p>Media resource with correct MIME-Type and HTTP Headers</p>







