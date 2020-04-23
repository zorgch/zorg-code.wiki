`includes/g-recaptcha-src/ReCaptcha/ReCaptcha.php`

---

## ReCaptcha




#### Package
zorg





### Overview

#### Public Properties
_No public properties found_
#### Constants
[VERSION()](#VERSION) | 
#### Public Methods
[__construct()](#__construct) | [verify()](#verify) | 

### Constants

#### VERSION
`VERSION = 'php_1.1.1' : `

Version of this client library.


[includes/g-recaptcha-src/ReCaptcha/ReCaptcha.php](files/ReCaptcha.php.md)
##### Tags
- **const**: string


### Properties

#### requestMethod

Method used to communicate  with service. Defaults to POST request.


`private` `$requestMethod : \ReCaptcha\RequestMethod`

Array
#### secret

Shared secret for the site.


`private` `$secret : \ReCaptcha\type`

Array: string


### Methods

#### __construct()

Create a configured instance to use the reCAPTCHA service.


* Inherited from [\ReCaptcha\ReCaptcha](classes/ReCaptchaReCaptcha)

`public` `__construct(string  $secret, \ReCaptcha\RequestMethod  $requestMethod = null) : mixed`


#### verify()

Calls the reCAPTCHA siteverify API to verify whether the user passes
CAPTCHA test.


* Inherited from [\ReCaptcha\ReCaptcha](classes/ReCaptchaReCaptcha)

`public` `verify(string  $response, string  $remoteIp = null) : \ReCaptcha\Response`







***
[\\](Home) » Classes » ReCaptcha