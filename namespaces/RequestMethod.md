## RequestMethod




### Classes
#### [Curl](..%2F%5CReCaptcha%5CRequestMethod%5CCurl)
> *Sends cURL request to the reCAPTCHA service.*
#### [Post](..%2F%5CReCaptcha%5CRequestMethod%5CPost)
> *Sends POST requests to the reCAPTCHA service.*
#### [Socket](..%2F%5CReCaptcha%5CRequestMethod%5CSocket)
> *Convenience wrapper around native socket and file functions to allow for
mocking.*
#### [SocketPost](..%2F%5CReCaptcha%5CRequestMethod%5CSocketPost)
> *Sends a POST request to the reCAPTCHA service, but makes use of fsockopen()
instead of get_file_contents(). This is to account for people who may be on
servers where allow_furl_open is disabled.*




***
[\\](Home) » [Namespaces](Namespaces) » [ReCaptcha](namespaces/ReCaptcha)