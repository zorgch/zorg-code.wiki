`includes/imap.inc.php`

---

## ImapStatic




#### Package
zorg





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[getMail()](#getMail) | [getMailStatus()](#getMailStatus) | [getNumnewmessages()](#getNumnewmessages) | [getOverview()](#getOverview) | [newMail()](#newMail) | [replyMail()](#replyMail) | [writeError()](#writeError) | 





### Methods

#### getMail()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `getMail(  $id,   $imap) : string`


##### Tags
- **desc**: Gibt eine Message aus
#### getMailStatus()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `getMailStatus(  $uid,   $imap) : object`


##### Tags
- **desc**: holt infis aus einem mail heraus
subject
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
#### getNumnewmessages()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `getNumnewmessages(mixed  $user) : mixed`


#### getOverview()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `getOverview(  $imap) : string`


##### Tags
- **desc**: Gibt die Mailbox?bersicht zur?ck
#### newMail()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `newMail(mixed  $toid = &quot;&quot;) : string`


##### Tags
- **desc**: Gibt ein Form zum Message schreiben zur?ck
#### replyMail()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `replyMail(mixed  $imap,   $message_id = &quot;&quot;) : string`


##### Tags
- **desc**: Gibt ein Form zum Message schreiben zur?ck
#### writeError()




* Inherited from [\ImapStatic](classes/ImapStatic)

`public` `writeError() : void`


##### Tags
- **desc**: Speichert IMAP Errors in der DB ab.





***
[\\](Home) » Classes » ImapStatic