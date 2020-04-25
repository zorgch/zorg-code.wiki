`www/php-ircbot/Classes/Library/IRC/Command/Manager.php`

---

## Manager
The execution of commands, and dependencies.



#### Package
IRCBot\Library




#### author
* Daniel Siepmann <coding.layne@me.com>

### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[activateCommand()](#activateCommand) | [activatePackage()](#activatePackage) | [executeCommand()](#executeCommand) | 



### Properties

#### activeCommands




`protected` `$activeCommands`


#### activePackages




`protected` `$activePackages`


#### availableCommands




`protected` `$availableCommands`


#### availablePackages




`protected` `$availablePackages`


#### directoryOfCommands

Replace this by configuration in version


`protected` `$directoryOfCommands : string`

Array


### Methods

#### activateCommand()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`public` `activateCommand(mixed  $commandName, mixed  $packageName) : mixed`


#### activatePackage()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`public` `activatePackage(mixed  $packageName) : mixed`


#### checkDependencies()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`private` `checkDependencies(mixed  $commandName, mixed  $packageName) : mixed`


#### executeCommand()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`public` `executeCommand(mixed  $commandName, mixed  $packageName) : mixed`


#### getAvailablePackagesAndCommands()

Read the directory recursive and get all available packages (folders) and commands (files).

> Saves them in the properties and a cache file.
If the cache file already exists, use this instad.
* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`private` `getAvailablePackagesAndCommands() : bool`


##### Tags
- **author**: Daniel Siepmann <coding.layne@me.com>
#### laodPackages()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`private` `laodPackages() : mixed`


#### loadCommands()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`private` `loadCommands() : mixed`


#### readCache()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`private` `readCache() : mixed`


#### readEntireDirectory()




* Inherited from [\Library\IRC\Command\Manager](class-Manager)

`private` `readEntireDirectory() : mixed`







***
[\\](Home) » Classes » Manager