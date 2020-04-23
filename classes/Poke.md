`php-ircbot/Classes/Command/Poke.php`

---

## Poke
arguments[0] == Channel or User to send Poke to.
arguments[1] == Poke Victim.



#### Package
IRCBot\Command




#### author
* Super3 <admin@wildphp.com>

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[command()](#command) | [executeCommand()](#executeCommand) | [getNick()](#getNick) | [setIRCBot()](#setIRCBot) | [setIRCConnection()](#setIRCConnection) | 



### Properties

#### arguments

Contains all given arguments.


`protected` `$arguments : array`
* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

Array
#### bot

Reference to the IRC Bot


`protected` `$bot : \Lirary\IRC\Bot`
* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

Array
#### connection

Reference to the IRC Connection.


`protected` `$connection : \Library\IRC\Connection`
* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

Array
#### data

Original request from server


`private` `$data : string`
* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

Array
#### help

The command&#039;s help text.

> You have to define this in the command.
`protected` `$help : string`

Array
#### numberOfArguments

The number of arguments the command needs.

> You have to define this in the command.
`protected` `$numberOfArguments : int`

Array
#### source

Contains channel or user name


`protected` `$source : string`
* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

Array


### Methods

#### command()

Sends the arguments to the channel, like say from a user.

> IRC-Syntax: PRIVMSG [#channel]or[user] :0x01Action pokes [User]0x01
0x01 or the chr(1) represents "Start of Heading" which is a
control charater. This is needed to send the ACTION command, but
it not needed when sending a regular text message.
* Inherited from [\Command\Poke](classes/CommandPoke)

`public` `command() : mixed`


#### executeCommand()

Executes the command.


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`public` `executeCommand(array  $arguments, string  $source, string  $data) : mixed`


#### fetch()

Fetches data from $uri


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`protected` `fetch(string  $uri) : string`


#### getHelp()




* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`private` `getHelp() : mixed`


#### getNick()

Returns a user&#039;s nickname


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`public` `getNick() : string`


#### getUserIp()

Returns requesting user IP


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`protected` `getUserIp() : string`


#### say()

Sends PRIVMSG to source with $msg


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`protected` `say(string  $msg) : mixed`


##### Tags
- **version**: `2.0` 
#### setIRCBot()

Set&#039;s the IRC Bot, so we can use it to send data to the server.


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`public` `setIRCBot(\Library\IRCBot  $ircBot) : mixed`


#### setIRCConnection()

Set&#039;s the IRC Connection, so we can use it to send data to the server.


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`public` `setIRCConnection(\Library\IRC\Connection  $ircConnection) : mixed`







***
[\\](Home) » Classes » Poke