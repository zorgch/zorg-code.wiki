`includes/twitter-php/OAuth.php`

---

## Twitter_OAuthSignatureMethod_RSA_SHA1
- Chapter 9.3 ("RSA-SHA1")

`abstract`

#### Package
zorg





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
* Inherited from [\Twitter_OAuthSignatureMethod_RSA_SHA1](classes/Twitter_OAuthSignatureMethod_RSA_SHA1)

`public` `build_signature(mixed  $request, mixed  $consumer, mixed  $token) : string`


#### check_signature()

Verifies that a given signature is correct


* Inherited from [\Twitter_OAuthSignatureMethod_RSA_SHA1](classes/Twitter_OAuthSignatureMethod_RSA_SHA1)

`public` `check_signature(mixed  $request, mixed  $consumer, mixed  $token, mixed  $signature) : bool`


#### fetch_private_cert()




* Inherited from [\Twitter_OAuthSignatureMethod_RSA_SHA1](classes/Twitter_OAuthSignatureMethod_RSA_SHA1)

`protected` `fetch_private_cert(mixed  $request) : mixed`
`abstract` 

#### fetch_public_cert()




* Inherited from [\Twitter_OAuthSignatureMethod_RSA_SHA1](classes/Twitter_OAuthSignatureMethod_RSA_SHA1)

`protected` `fetch_public_cert(mixed  $request) : mixed`
`abstract` 

#### get_name()

Needs to return the name of the Signature Method (ie HMAC-SHA1)


* Inherited from [\Twitter_OAuthSignatureMethod_RSA_SHA1](classes/Twitter_OAuthSignatureMethod_RSA_SHA1)

`public` `get_name() : string`







***
[\\](Home) » Classes » Twitter_OAuthSignatureMethod_RSA_SHA1