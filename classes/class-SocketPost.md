`www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/SocketPost.php`

---

## SocketPost




#### Package
Default


### Implements
[\ReCaptcha\RequestMethod](../classes/ReCaptcha-RequestMethod.html)



### Overview

#### Public Properties
_No public properties found_
#### Constants
[BAD_REQUEST()](#BAD_REQUEST) | [BAD_RESPONSE()](#BAD_RESPONSE) | [RECAPTCHA_HOST()](#RECAPTCHA_HOST) | [SITE_VERIFY_PATH()](#SITE_VERIFY_PATH) | 
#### Public Methods
[__construct()](#__construct) | [submit()](#submit) | 

### Constants

#### BAD_REQUEST
`BAD_REQUEST = '{"success": false, "error-codes": ["invalid-request"]}' : `




[www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/SocketPost.php](file-SocketPost.php.md)
##### Tags
- **const**: string Bad request error
#### BAD_RESPONSE
`BAD_RESPONSE = '{"success": false, "error-codes": ["invalid-response"]}' : `




[www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/SocketPost.php](file-SocketPost.php.md)
##### Tags
- **const**: string Bad response error
#### RECAPTCHA_HOST
`RECAPTCHA_HOST = 'www.google.com' : `

reCAPTCHA service host.


[www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/SocketPost.php](file-SocketPost.php.md)
##### Tags
- **const**: string
#### SITE_VERIFY_PATH
`SITE_VERIFY_PATH = '/recaptcha/api/siteverify' : `




[www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/SocketPost.php](file-SocketPost.php.md)
##### Tags
- **const**: string reCAPTCHA service path


### Properties

#### socket

Socket to the reCAPTCHA service


`private` `$socket : \ReCaptcha\RequestMethod\Socket`

Array


### Methods

#### __construct()

Constructor


* Inherited from [\ReCaptcha\RequestMethod\SocketPost](class-SocketPost)

`public` `__construct(\ReCaptcha\RequestMethod\Socket  $socket = null) : mixed`


#### submit()

Submit the POST request with the specified parameters.


* Inherited from [\ReCaptcha\RequestMethod\SocketPost](class-SocketPost)

`public` `submit(\ReCaptcha\RequestParameters  $params) : string`







***
[\\](Home) » Classes » SocketPost