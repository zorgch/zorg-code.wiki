`includes/g-recaptcha-src/ReCaptcha/Response.php`

---

## Response




#### Package
zorg





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [fromJson()](#fromJson) | [getErrorCodes()](#getErrorCodes) | [isSuccess()](#isSuccess) | 



### Properties

#### errorCodes

Error code strings.


`private` `$errorCodes : array`

Array
#### success

Succes or failure.


`private` `$success : bool`

Array


### Methods

#### __construct()

Constructor.


* Inherited from [\ReCaptcha\Response](classes/ReCaptchaResponse)

`public` `__construct(bool  $success, array  $errorCodes = array()) : mixed`


#### fromJson()

Build the response from the expected JSON returned by the service.


* Inherited from [\ReCaptcha\Response](classes/ReCaptchaResponse)

`public` `fromJson(string  $json) : \ReCaptcha\Response`
`static` 

#### getErrorCodes()

Get error codes.


* Inherited from [\ReCaptcha\Response](classes/ReCaptchaResponse)

`public` `getErrorCodes() : array`


#### isSuccess()

Is success?


* Inherited from [\ReCaptcha\Response](classes/ReCaptchaResponse)

`public` `isSuccess() : bool`







***
[\\](Home) » Classes » Response