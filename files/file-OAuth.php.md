## 

#### Package
\Default







### Classes
* [Twitter_OAuthConsumer](classes/Twitter_OAuthConsumer)
* [Twitter_OAuthDataStore](classes/Twitter_OAuthDataStore)
* [Twitter_OAuthException](classes/Twitter_OAuthException)
* [Twitter_OAuthRequest](classes/Twitter_OAuthRequest)
* [Twitter_OAuthServer](classes/Twitter_OAuthServer)
* [Twitter_OAuthSignatureMethod](classes/Twitter_OAuthSignatureMethod): _A class for implementing a Signature Method
See section 9 (&quot;Signing Requests&quot;) in the spec_
* [Twitter_OAuthSignatureMethod_HMAC_SHA1](classes/Twitter_OAuthSignatureMethod_HMAC_SHA1): _The HMAC-SHA1 signature method uses the HMAC-SHA1 signature algorithm as defined in [RFC2104]
where the Signature Base String is the text and the key is the concatenated values (each first
encoded per Parameter Encoding) of the Consumer Secret and Token Secret, separated by an &#039;&amp;&#039;
character (ASCII code 38) even if empty._
* [Twitter_OAuthSignatureMethod_PLAINTEXT](classes/Twitter_OAuthSignatureMethod_PLAINTEXT): _The PLAINTEXT method does not provide any security protection and SHOULD only be used
over a secure channel such as HTTPS. It does not use the Signature Base String._
* [Twitter_OAuthSignatureMethod_RSA_SHA1](classes/Twitter_OAuthSignatureMethod_RSA_SHA1): _The RSA-SHA1 signature method uses the RSASSA-PKCS1-v1_5 signature algorithm as defined in
[RFC3447] section 8.2 (more simply known as PKCS#1), using SHA-1 as the hash function for
EMSA-PKCS1-v1_5. It is assumed that the Consumer has provided its RSA public key in a
verified way to the Service Provider, in a manner which is beyond the scope of this
specification._
* [Twitter_OAuthToken](classes/Twitter_OAuthToken)
* [Twitter_OAuthUtil](classes/Twitter_OAuthUtil)






***
[\\](Home) » Files » `www/includes/twitter-php/OAuth.php`