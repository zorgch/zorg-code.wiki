`www/includes/mobilez/chat.inc.php`

---

## mobilezChat




#### Package
Chat\Mobilezorg




#### author
* IneX
#### date
* 16.01.2016
#### version
* `1.0` 

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[execChatMessageCommand()](#execChatMessageCommand) | [execPwReset()](#execPwReset) | [getAdditionalChatMessages()](#getAdditionalChatMessages) | [getChatMessages()](#getChatMessages) | [postChatMessage()](#postChatMessage) | [postGoogleMapsLocation()](#postGoogleMapsLocation) | [saveBug()](#saveBug) | [saveImage()](#saveImage) | 





### Methods

#### execChatMessageCommand()

Handle Chat Message Commands
Deals with various special Commands requested from the Chat Message


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `execChatMessageCommand(mixed  $user_id, mixed  $command, mixed  $parameters) : mixed`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
#### execPwReset()

User Password Reset
Resets a User&#039;s password and sends the new one by e-mail


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `execPwReset(mixed  $email) : mixed`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db Usersystem Object, contains all User methods
#### getAdditionalChatMessages()

Get additional Messages
Queries and returns additional Chat Messages from a specific starting point.

> This is required for something like a "Load more"-button.
* Inherited from [\mobilezChat](class-mobilezChat)

`public` `getAdditionalChatMessages(mixed  $start_date, mixed  $limit = 25, mixed  $order = &#039;date&#039;) : mixed`


##### Tags
- **ToDo**: combine this function into getChatMessages()
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### getChatMessages()

Chat Messages
Query and output chat messages


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `getChatMessages(mixed  $order = &#039;date&#039;, mixed  $limit = 25) : mixed`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
- **global**: object $smarty Smarty Class-object, the template engine
#### parseChatMessage()

Parses a Chat Message before saving
Does various magics to add fancy stuff to a Chat Message before saving it


* Inherited from [\mobilezChat](class-mobilezChat)

`private` `parseChatMessage(mixed  $message) : mixed`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### postAnfickMessage()

Anfick
Fickt einen User aufs übelste an


* Inherited from [\mobilezChat](class-mobilezChat)

`private` `postAnfickMessage(mixed  $from_user_id, mixed  $to_user) : mixed`


##### Tags
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### postChatMessage()

Save Chat Message
Saves a Chat Message to the Database


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `postChatMessage(mixed  $user_id, mixed  $message, mixed  $from_mobile) : mixed`


##### Tags
- **ToDo**: Parse for User @mentioning and generate Notification (e-mail?)
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### postGoogleMapsLocation()

Save Geolocation as Chat Message
Saves a Google Maps URL as Chat Message to the Database
additionally it triggers a download of a Google Maps Image file
Example URL: http://maps.googleapis.com/maps/api/staticmap?size=640x480&amp;scale=1&amp;zoom=15&amp;markers=color:red%7Csize:mid%7C47.39220630060216,9.366854022435746


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `postGoogleMapsLocation(mixed  $user_id, mixed  $latlng, mixed  $from_mobile) : mixed`


**See also**
- [Google Static Maps Developer Guide](https://developers.google.com/maps/documentation/static-maps/)
- [googleapis.inc.php, GOOGLE_API_KEY]()
##### Tags
- **ToDo**: Save Google Staticmap in 3 sizes: small, medium, large
- **author**: IneX
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` `27.08.2019` `IneX` included and added GOOGLE_API_KEY, maps.googleapis.com url and parameter adjustments
#### saveBug()

Save Bug
Saves a Bug Report to the Database


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `saveBug(mixed  $user_id, mixed  $title, mixed  $description, mixed  $from_mobile) : mixed`


##### Tags
- **ToDo**: Post new Bug Report as Chat message with link?
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### saveGoogleMapsImage()

Google Maps API - staticmap
Grab and save a Google Maps Snapshot and save image into user&#039;s file directory


* Inherited from [\mobilezChat](class-mobilezChat)

`private` `saveGoogleMapsImage(mixed  $user_id, mixed  $image_url) : mixed`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### saveImage()

Save Uploaded Image
Saves an uploaded image file into the user&#039;s file directory


* Inherited from [\mobilezChat](class-mobilezChat)

`public` `saveImage(mixed  $user_id, mixed  $image_path, mixed  $image_size, mixed  $image_type, mixed  $image_name = &#039;&#039;, mixed  $image_extension = &#039;&#039;, mixed  $from_mobile) : mixed`


##### Tags
- **author**: IneX
- **version**: `2.0` 
- **since**: `1.0` method added
- **since**: `2.0` `27.08.2019` `IneX` Added Telegram Notification
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### saveImageThumbnail()

Image Thumbnail Download
Download a small preview thumbnail of an image link within a Chat Message for linking


* Inherited from [\mobilezChat](class-mobilezChat)

`private` `saveImageThumbnail(mixed  $user_id, mixed  $image_url, mixed  $image_name = &#039;&#039;) : string`


##### Tags
- **author**: IneX
- **version**: `1.0` 
- **since**: `1.0` 
- **global**: object $pdo_db PDO-Database Object, active SQL-Connection
#### tagExtract()

RezaSeyf/twitterHashtags
Twitter-like Hashtag system with Unicode and Hashtag Exporting system Support


* Inherited from [\mobilezChat](class-mobilezChat)

`private` `tagExtract(string  $str, string  $outputType = null) : string`


##### Tags
- **author**: RezaSeyf <reza.safe@icloud.com>
- **license**: http://opensource.org/licenses/gpl-license.php GNU Public License
github: https://github.com/RezaSeyf
blog  : http://1reza.blogspot.com





***
[\\](Home) » Classes » mobilezChat