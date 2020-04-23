`includes/imap.inc.php`

---

## imap




#### Package
zorg




#### DEPRECATED
* 

### Overview

#### Public Properties
[#box()](box) | [#conn()](conn) | [#data()](data) | [#mail_order()](mail_order) | [#server()](server) | [#status()](status) | 
#### Constants
_No constants found_
#### Public Methods
[close()](#close) | [deleteAllFlagged()](#deleteAllFlagged) | [getMailboxStatus()](#getMailboxStatus) | [getMails()](#getMails) | [getMessage()](#getMessage) | [imap()](#imap) | [sendMail()](#sendMail) | [setFlag()](#setFlag) | 



### Properties

#### box




`public` `$box`


#### conn




`public` `$conn`


#### data




`public` `$data`


#### mail_order




`public` `$mail_order`


#### server




`public` `$server`


#### status




`public` `$status`




### Methods

#### close()




* Inherited from [\imap](classes/imap)

`public` `close() : void`


##### Tags
- **desc**: Schliesst die zugeh?rige IMAP Verbindung einer Klassen instanz
#### deleteAllFlagged()




* Inherited from [\imap](classes/imap)

`public` `deleteAllFlagged() : void`


##### Tags
- **desc**: L?scht alle zum l?schen gemerkte Mails einer imap instanz
#### getMailboxStatus()




* Inherited from [\imap](classes/imap)

`public` `getMailboxStatus() : void`


##### Tags
- **desc**: Gibt den Status der Aktiven Mailbox zur?ck (Anzahl Messages, Ungelesen, Neu)
#### getMails()




* Inherited from [\imap](classes/imap)

`public` `getMails(  $oder) : void`


##### Tags
- **desc**: Schreibt s?mtliche Mailheader einer Mailbox in imap::data
#### getMessage()




* Inherited from [\imap](classes/imap)

`public` `getMessage(  $uid) : void`


##### Tags
- **desc**: Schreibt ein Mail einer aktiven Mailbox in imap::data, wobei $uid die Message ID ist
#### imap()




* Inherited from [\imap](classes/imap)

`public` `imap(  $user,   $pw) : \imap`


##### Tags
- **desc**: Klassenkonstruktor, erstellt eine Verbindung zu einer Mailbox
#### sendMail()




* Inherited from [\imap](classes/imap)

`public` `sendMail(mixed  $mailto, mixed  $subject, mixed  $message, mixed  $from) : mixed`


#### setFlag()




* Inherited from [\imap](classes/imap)

`public` `setFlag(  $uid,   $flag) : void`


##### Tags
- **desc**: Setzt IMAP Flags auf eine Message





***
[\\](Home) » Classes » imap