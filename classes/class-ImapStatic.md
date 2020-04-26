`www/includes/imap.inc.php`

---

## ImapStatic




#### Package
Default





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[getMail()](#getMail) | [getMailStatus()](#getMailStatus) `deprecated` | [getNumnewmessages()](#getNumnewmessages) | [getOverview()](#getOverview) | [newMail()](#newMail) | [replyMail()](#replyMail) | [writeError()](#writeError) | 





### Methods

#### getMail()

Gibt eine Message aus


* Inherited from [\ImapStatic](class-ImapStatic)

`public` `getMail(int  $id, object  $imap) : string`


#### getMailStatus()

holt infis aus einem mail heraus

> subject
from - Absender
date - Sendedatum
message_id - Message-ID
references - bezieht sich auf Message-ID
size - Gr??e in Byte
uid - UID der Nachricht im Postfach
msgno - Index der Nachricht im Postfach
recent - Flag gesetzt
flagged - Flag gesetzt
answered - Flag gesetzt
deleted - Flag gesetzt
seen - Flag gesetzt
draft - Flag gesetzt
* Inherited from [\ImapStatic](class-ImapStatic)

`public` `getMailStatus(int  $uid, object  $imap) : object`
`deprecated` 

#### getNumnewmessages()




* Inherited from [\ImapStatic](class-ImapStatic)

`public` `getNumnewmessages(mixed  $user) : mixed`


#### getOverview()

Gibt die Mailboxübersicht zurück


* Inherited from [\ImapStatic](class-ImapStatic)

`public` `getOverview(object  $imap) : string`


#### newMail()

Gibt ein Form zum Message schreiben zurück


* Inherited from [\ImapStatic](class-ImapStatic)

`public` `newMail(mixed  $toid = &quot;&quot;) : string`


#### replyMail()

Gibt ein Form zum Message schreiben zurück


* Inherited from [\ImapStatic](class-ImapStatic)

`public` `replyMail(mixed  $imap, int  $message_id = &quot;&quot;) : string`


**Uses**
[\imap::getMessage()](\imap::getMessage())
#### writeError()

Speichert IMAP Errors in der DB ab.


* Inherited from [\ImapStatic](class-ImapStatic)

`public` `writeError() : void`







***
[\\](Home) » Classes » ImapStatic