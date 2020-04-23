`includes/g-recaptcha-src/ReCaptcha/RequestParameters.php`

---

## RequestParameters




#### Package
zorg





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [toArray()](#toArray) | [toQueryString()](#toQueryString) | 



### Properties

#### remoteIp

Remote user&#039;s IP address.


`private` `$remoteIp : string`

Array
#### response

Form response.


`private` `$response : string`

Array
#### secret

Site secret.


`private` `$secret : string`

Array
#### version

Client version.


`private` `$version : string`

Array


### Methods

#### __construct()

Initialise parameters.


* Inherited from [\ReCaptcha\RequestParameters](classes/ReCaptchaRequestParameters)

`public` `__construct(string  $secret, string  $response, string  $remoteIp = null, string  $version = null) : mixed`


#### toArray()

Array representation.


* Inherited from [\ReCaptcha\RequestParameters](classes/ReCaptchaRequestParameters)

`public` `toArray() : array`


#### toQueryString()

Query string representation for HTTP request.


* Inherited from [\ReCaptcha\RequestParameters](classes/ReCaptchaRequestParameters)

`public` `toQueryString() : string`







***
[\\](Home) » Classes » RequestParameters