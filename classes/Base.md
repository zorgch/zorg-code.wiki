`php-ircbot/Classes/Library/IRC/Listener/Base.php`

---

## Base


`abstract`

#### Package
zorg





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

Array
#### connection

Reference to the IRC Connection.


`protected` `$connection : \Library\IRC\Connection`

Array


### Methods

#### execute()




* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`public` `execute(mixed  $data) : mixed`
`abstract` 

#### getArguments()




* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`protected` `getArguments(string  $data) : array`


#### getKeywords()

Returns keywords that listener is listening to.


* Inherited from [\Library\IRC\Listener\Base](classes/LibraryIRCListenerBase)

`public` `getKeywords() : array`
`abstract` 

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
[\\](Home) » Classes » Base