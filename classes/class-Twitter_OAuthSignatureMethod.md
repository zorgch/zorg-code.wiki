`www/includes/twitter-php/OAuth.php`

---

## Twitter_OAuthSignatureMethod


`abstract`

#### Package
Default





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[build_signature()](#build_signature) | [check_signature()](#check_signature) | [get_name()](#get_name) | 





### Methods

#### build_signature()

Build up the signature
NOTE: The output of this function MUST NOT be urlencoded.

> the encoding is handled in OAuthRequest when the final
request is serialized
* Inherited from [\Twitter_OAuthSignatureMethod](class-Twitter_OAuthSignatureMethod)

`public` `build_signature(\Twitter_OAuthRequest  $request, \Twitter_OAuthConsumer  $consumer, \Twitter_OAuthToken  $token) : string`
`abstract` 

#### check_signature()

Verifies that a given signature is correct


* Inherited from [\Twitter_OAuthSignatureMethod](class-Twitter_OAuthSignatureMethod)

`public` `check_signature(\Twitter_OAuthRequest  $request, \Twitter_OAuthConsumer  $consumer, \Twitter_OAuthToken  $token, string  $signature) : bool`


#### get_name()

Needs to return the name of the Signature Method (ie HMAC-SHA1)


* Inherited from [\Twitter_OAuthSignatureMethod](class-Twitter_OAuthSignatureMethod)

`public` `get_name() : string`
`abstract` 






***
[\\](Home) » Classes » Twitter_OAuthSignatureMethod