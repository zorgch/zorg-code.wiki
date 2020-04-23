`php-ircbot/Classes/Listener/Webchats.php`

---

## Webchats




#### Package
IRCBot\Listener




#### author
* Oliver Raduner <zorg@raduner.ch>
#### date
* 29.12.2014

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[execute()](#execute) | [getKeywords()](#getKeywords) | [setIRCBot()](#setIRCBot) | [setIRCConnection()](#setIRCConnection) | 



### Properties

#### bot

Reference to the IRC Bot


`protected` `$bot : \Library\IRC\Bot`
* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

Array
#### connection

Reference to the IRC Connection.


`protected` `$connection : \Library\IRC\Connection`
* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

Array


### Methods

#### execute()

Main function to execute when listen even occurs


* Inherited from [\Listener\Webchats](classes/ListenerWebchats)

`public` `execute(mixed  $data) : mixed`


#### getArguments()




* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`protected` `getArguments(string  $data) : array`


#### getKeywords()

Returns keywords that listener is listening to.


* Inherited from [\Listener\Webchats](classes/ListenerWebchats)

`public` `getKeywords() : array`


#### say()

Sends PRIVMSG to source with $msg


* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`protected` `say(string  $msg, mixed  $source) : mixed`


#### setIRCBot()

Set&#039;s the IRC Bot, so we can use it to send data to the server.


* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`public` `setIRCBot(\Library\IRCBot  $ircBot) : mixed`


#### setIRCConnection()

Set&#039;s the IRC Connection, so we can use it to send data to the server.


* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`public` `setIRCConnection(\Library\IRC\Connection  $ircConnection) : mixed`







***
[\\](Home) » Classes » Webchats