## Telegram Integration
Mittels der Telegram Integration können Nachrichten bzw.
Daten (Bilder, Video, Files, Locations, etc.) mittels
einem Telegram-Bot entweder an einzelne Telegram-User
oder an Telegram-Gruppenchats übermittelt werden. Dies
erfolgt durch die Übergabe der jeweiligen Chat-ID oder
des Namens (z.B. @telegramuser).

Diese Klasee benutzt folgende Tabellen aus der DB:
	messages_telegram_queue
#### Package
\zorg\Messagesystem
#### author
IneX







### Classes
* [send](classes/send): _Pseudo Sub-Class for Telegram Class
Used for properly preparing new Telegram Bot API Method Calls_
* [Telegram](classes/Telegram): _Telegram Messaging Class_






***
[\\](Home) » Files » `www/includes/telegrambot.inc.php`