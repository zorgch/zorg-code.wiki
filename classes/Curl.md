`includes/g-recaptcha-src/ReCaptcha/RequestMethod/Curl.php`

---

## Curl




#### Package
zorg


### Implements
[\ReCaptcha\RequestMethod](../classes/ReCaptcha-RequestMethod.html)



### Overview

#### Public Properties
_No public properties found_
#### Constants
[SITE_VERIFY_URL()](#SITE_VERIFY_URL) | 
#### Public Methods
[submit()](#submit) | 

### Constants

#### SITE_VERIFY_URL
`SITE_VERIFY_URL = 'https://www.google.com/recaptcha/api/siteverify' : `

URL to which requests are sent via cURL.


[includes/g-recaptcha-src/ReCaptcha/RequestMethod/Curl.php](files/Curl.php.md)
##### Tags
- **const**: string




### Methods

#### submit()

Submit the cURL request with the specified parameters.


* Inherited from [\ReCaptcha\RequestMethod\Curl](classes/ReCaptchaRequestMethodCurl)

`public` `submit(\ReCaptcha\RequestParameters  $params) : string`







***
[\\](Home) » Classes » Curl