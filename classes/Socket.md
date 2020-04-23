`php-ircbot/Classes/Library/IRC/Connection/Socket.php`

---

## Socket




#### Package
IRCBot\Library


### Implements
[\Library\IRC\Connection](../classes/Library-IRC-Connection.html)


#### author
* Daniel Siepmann <Daniel.Siepmann@wfp2.com>

### Overview

#### Public Properties
[#server()](server) | 
#### Constants
_No constants found_
#### Public Methods
[__destruct()](#__destruct) | [connect()](#connect) | [disconnect()](#disconnect) | [getData()](#getData) | [isConnected()](#isConnected) | [sendData()](#sendData) | [setPort()](#setPort) | [setServer()](#setServer) | 



### Properties

#### port

The port of the server you want to connect to.


`private` `$port : int`

Array
#### server

The server you want to connect to.


`public` `$server : string`

Array
#### socket

The TCP/IP connection.


`private` `$socket : \Library\IRC\Connection\type`

Array


### Methods

#### __destruct()

Close the connection.


* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `__destruct() : mixed`


#### connect()

Establishs the connection to the server.


* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `connect() : mixed`


#### disconnect()

Disconnects from the server.


* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `disconnect() : bool`


#### getData()

Returns data from the server.


* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `getData() : string|bool`


#### isConnected()

Check wether the connection exists.


* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `isConnected() : bool`


#### sendData()

Interaction with the server.

> For example, send commands or some other data to the server.
* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `sendData(mixed  $data) : int|bool`


#### setPort()

Sets the port.

> E.g. 6667
* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `setPort(int  $port) : mixed`


#### setServer()

Sets the server.

> E.g. irc.quakenet.org or irc.freenode.org
* Inherited from [\Library\IRC\Connection\Socket](classes/LibraryIRCConnectionSocket)

`public` `setServer(string  $server) : mixed`







***
[\\](Home) » Classes » Socket