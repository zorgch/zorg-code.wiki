`includes/twitter-php/OAuth.php`

---

## Twitter_OAuthServer




#### Package
zorg





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[__construct()](#__construct) | [add_signature_method()](#add_signature_method) | [fetch_access_token()](#fetch_access_token) | [fetch_request_token()](#fetch_request_token) | [verify_request()](#verify_request) | 



### Properties

#### data_store




`protected` `$data_store`


#### signature_methods




`protected` `$signature_methods`


#### timestamp_threshold




`protected` `$timestamp_threshold`


#### version




`protected` `$version`




### Methods

#### __construct()




* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`public` `__construct(mixed  $data_store) : mixed`


#### add_signature_method()




* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`public` `add_signature_method(mixed  $signature_method) : mixed`


#### check_nonce()

check that the nonce is not repeated


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `check_nonce(mixed  $consumer, mixed  $token, mixed  $nonce, mixed  $timestamp) : mixed`


#### check_signature()

all-in-one function to check the signature on a request
should guess the signature method appropriately


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `check_signature(mixed  $request, mixed  $consumer, mixed  $token) : mixed`


#### check_timestamp()

check that the timestamp is new enough


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `check_timestamp(mixed  $timestamp) : mixed`


#### fetch_access_token()

process an access_token request
returns the access token on success


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`public` `fetch_access_token(mixed  $request) : mixed`


#### fetch_request_token()

process a request_token request
returns the request token on success


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`public` `fetch_request_token(mixed  $request) : mixed`


#### get_consumer()

try to find the consumer for the provided request&#039;s consumer key


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `get_consumer(mixed  $request) : mixed`


#### get_signature_method()

figure out the signature with some defaults


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `get_signature_method(mixed  $request) : mixed`


#### get_token()

try to find the token for the provided request&#039;s token key


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `get_token(mixed  $request, mixed  $consumer, mixed  $token_type = &#039;access&#039;) : mixed`


#### get_version()

version 1


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`private` `get_version(mixed  $request) : mixed`


#### verify_request()

verify an api call, checks all the parameters


* Inherited from [\Twitter_OAuthServer](classes/Twitter_OAuthServer)

`public` `verify_request(mixed  $request) : mixed`







***
[\\](Home) » Classes » Twitter_OAuthServer