`www/includes/twitter-php/OAuth.php`

---

## Twitter_OAuthSignatureMethod_PLAINTEXT
- Chapter 9.4 ("PLAINTEXT")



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

oauth_signature is set to the concatenated encoded values of the Consumer Secret and
Token Secret, separated by a &#039;&amp;&#039; character (ASCII code 38), even if either secret is
empty. The result MUST be encoded again.

> - Chapter 9.4.1 ("Generating Signatures")

Please note that the second encoding MUST NOT happen in the SignatureMethod, as
OAuthRequest handles this!
* Inherited from [\Twitter_OAuthSignatureMethod_PLAINTEXT](class-Twitter_OAuthSignatureMethod_PLAINTEXT)

`public` `build_signature(mixed  $request, mixed  $consumer, mixed  $token) : string`


#### check_signature()

Verifies that a given signature is correct


* Inherited from [\Twitter_OAuthSignatureMethod](class-Twitter_OAuthSignatureMethod)

`public` `check_signature(\Twitter_OAuthRequest  $request, \Twitter_OAuthConsumer  $consumer, \Twitter_OAuthToken  $token, string  $signature) : bool`


#### get_name()

Needs to return the name of the Signature Method (ie HMAC-SHA1)


* Inherited from [\Twitter_OAuthSignatureMethod_PLAINTEXT](class-Twitter_OAuthSignatureMethod_PLAINTEXT)

`public` `get_name() : string`







***
[\\](Home) » Classes » Twitter_OAuthSignatureMethod_PLAINTEXT