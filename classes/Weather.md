`php-ircbot/Classes/Command/Weather.php`

---

## Weather
arguments[0] == Channel or User to say message to.
arguments[1] == Message text.



#### Package
IRCBot\Command




#### author
* Matej Velikonja <matej@velikonja.si>

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [command()](#command) | [executeCommand()](#executeCommand) | [getNick()](#getNick) | [setIRCBot()](#setIRCBot) | [setIRCConnection()](#setIRCConnection) | 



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
#### ipUri

API for getting location from IP


`private` `$ipUri : string`

Array
#### locationUri

Location URI API call


`private` `$locationUri : string`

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
#### weatherUri

Weather URI API call


`private` `$weatherUri : string`

Array
#### yahooKey

Yahoo API key.


`private` `$yahooKey : string`

Array


### Methods

#### __construct()




* Inherited from [\Command\Weather](classes/CommandWeather)

`public` `__construct(string  $yahooKey) : mixed`


#### command()

Sends the arguments to the channel. Weather for location that user requested.

> This method is called if the command get's executed.
* Inherited from [\Command\Weather](classes/CommandWeather)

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


#### getLocation()

Returns WOEid of $location


* Inherited from [\Command\Weather](classes/CommandWeather)

`protected` `getLocation(string  $location) : int|null`


#### getLocationNameFromIp()

Returns location name of $ip.


* Inherited from [\Command\Weather](classes/CommandWeather)

`protected` `getLocationNameFromIp(  $ip) : string`


#### getNick()

Returns a user&#039;s nickname


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`public` `getNick() : string`


#### getUserIp()

Returns requesting user IP


* Inherited from [\Library\IRC\Command\Base](classes/LibraryIRCCommandBase)

`protected` `getUserIp() : string`


#### getWeather()




* Inherited from [\Command\Weather](classes/CommandWeather)

`protected` `getWeather(mixed  $woeid) : mixed`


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
[\\](Home) » Classes » Weather