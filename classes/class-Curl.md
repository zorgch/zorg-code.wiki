`www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/Curl.php`

---

## Curl




#### Package
Default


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


[www/includes/g-recaptcha-src/ReCaptcha/RequestMethod/Curl.php](file-Curl.php.md)
##### Tags
- **const**: string




### Methods

#### submit()

Submit the cURL request with the specified parameters.


* Inherited from [\ReCaptcha\RequestMethod\Curl](class-Curl)

`public` `submit(\ReCaptcha\RequestParameters  $params) : string`







***
[\\](Home) » Classes » Curl