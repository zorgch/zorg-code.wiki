`www/includes/imap.inc.php`

---

## imap




#### Package
Default




#### deprecated
* IMAP wird nicht mehr genutzt

### Overview

#### Public Properties
[box()](#box) | [conn()](#conn) | [data()](#data) | [mail_order()](#mail_order) | [server()](#server) | [status()](#status) | 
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

Schliesst die zugeh?rige IMAP Verbindung einer Klassen instanz


* Inherited from [\imap](class-imap)

`public` `close() : void`


#### deleteAllFlagged()

Löscht alle zum l?schen gemerkte Mails einer imap instanz


* Inherited from [\imap](class-imap)

`public` `deleteAllFlagged() : void`


#### getMailboxStatus()

Gibt den Status der Aktiven Mailbox zur?ck (Anzahl Messages, Ungelesen, Neu)


* Inherited from [\imap](class-imap)

`public` `getMailboxStatus() : void`


#### getMails()

Schreibt sämtliche Mailheader einer Mailbox in imap::data


* Inherited from [\imap](class-imap)

`public` `getMails(int  $oder) : void`


#### getMessage()

Schreibt ein Mail einer aktiven Mailbox in imap::data, wobei $uid die Message ID ist


* Inherited from [\imap](class-imap)

`public` `getMessage(int  $uid) : void`


#### imap()

Klassenkonstruktor, erstellt eine Verbindung zu einer Mailbox


* Inherited from [\imap](class-imap)

`public` `imap(string  $user, string  $pw) : \imap`


#### sendMail()




* Inherited from [\imap](class-imap)

`public` `sendMail(mixed  $mailto, mixed  $subject, mixed  $message, mixed  $from) : mixed`


#### setFlag()

Setzt IMAP Flags auf eine Message


* Inherited from [\imap](class-imap)

`public` `setFlag(int  $uid, int  $flag) : void`







***
[\\](Home) » Classes » imap