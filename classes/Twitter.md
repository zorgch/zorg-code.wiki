`includes/twitter-php/Twitter.php`

---

## Twitter




#### Package
zorg





### Overview

#### Public Properties
[#cacheDir()](cacheDir) | [#cacheExpire()](cacheExpire) | [#httpOptions()](httpOptions) | 
#### Constants
[API_URL()](#API_URL) | [ME()](#ME) | [ME_AND_FRIENDS()](#ME_AND_FRIENDS) | [REPLIES()](#REPLIES) | [RETWEETS()](#RETWEETS) | 
#### Public Methods
[__construct()](#__construct) | [authenticate()](#authenticate) | [cachedRequest()](#cachedRequest) | [clickable()](#clickable) | [destroy()](#destroy) | [follow()](#follow) | [load()](#load) | [loadUserFollowers()](#loadUserFollowers) | [loadUserFollowersList()](#loadUserFollowersList) | [loadUserInfo()](#loadUserInfo) | [loadUserInfoById()](#loadUserInfoById) | [request()](#request) | [search()](#search) | [send()](#send) | [sendDirectMessage()](#sendDirectMessage) | 

### Constants

#### API_URL
`API_URL = 'https://api.twitter.com/1.1/' : `




[includes/twitter-php/Twitter.php](files/Twitter.php.md)
#### ME
`ME = 1 : `




[includes/twitter-php/Twitter.php](files/Twitter.php.md)
#### ME_AND_FRIENDS
`ME_AND_FRIENDS = 2 : `




[includes/twitter-php/Twitter.php](files/Twitter.php.md)
#### REPLIES
`REPLIES = 3 : `




[includes/twitter-php/Twitter.php](files/Twitter.php.md)
#### RETWEETS
`RETWEETS = 128 : `




[includes/twitter-php/Twitter.php](files/Twitter.php.md)


### Properties

#### cacheDir




`public` `$cacheDir : string`

Array
#### cacheExpire




`public` `$cacheExpire : int`

Array
#### consumer




`private` `$consumer : \Twitter_OAuthConsumer`

Array
#### httpOptions




`public` `$httpOptions : array`

Array
#### token




`private` `$token : \Twitter_OAuthConsumer`

Array


### Methods

#### __construct()

Creates object using consumer and access keys.


* Inherited from [\Twitter](classes/Twitter)

`public` `__construct(mixed  $consumerKey, mixed  $consumerSecret, mixed  $accessToken = null, mixed  $accessTokenSecret = null) : mixed`


#### authenticate()

Tests if user credentials are valid.


* Inherited from [\Twitter](classes/Twitter)

`public` `authenticate() : bool`


#### cachedRequest()

Cached HTTP request.


* Inherited from [\Twitter](classes/Twitter)

`public` `cachedRequest(mixed  $resource, array  $data = null, mixed  $cacheExpire = null) : \stdClass|\stdClass[]`


#### clickable()

Makes twitter links, @usernames and #hashtags clickable.


* Inherited from [\Twitter](classes/Twitter)

`public` `clickable(\stdClass  $status) : string`
`static` 

#### destroy()

Destroys status.


* Inherited from [\Twitter](classes/Twitter)

`public` `destroy(mixed  $id) : mixed`


#### follow()

Follows a user on Twitter.


* Inherited from [\Twitter](classes/Twitter)

`public` `follow(mixed  $username) : \stdClass`


#### load()

Returns the most recent statuses.


* Inherited from [\Twitter](classes/Twitter)

`public` `load(mixed  $flags = self::ME, mixed  $count = 20, array  $data = null) : \stdClass[]`


#### loadUserFollowers()

Returns IDs of followers of a given user.


* Inherited from [\Twitter](classes/Twitter)

`public` `loadUserFollowers(mixed  $username, mixed  $count = 5000, mixed  $cursor = -1, mixed  $cacheExpiry = null) : \stdClass`


#### loadUserFollowersList()

Returns list of followers of a given user.


* Inherited from [\Twitter](classes/Twitter)

`public` `loadUserFollowersList(mixed  $username, mixed  $count = 200, mixed  $cursor = -1, mixed  $cacheExpiry = null) : \stdClass`


#### loadUserInfo()

Returns information of a given user.


* Inherited from [\Twitter](classes/Twitter)

`public` `loadUserInfo(mixed  $username) : \stdClass`


#### loadUserInfoById()

Returns information of a given user by id.


* Inherited from [\Twitter](classes/Twitter)

`public` `loadUserInfoById(mixed  $id) : \stdClass`


#### request()

Process HTTP request.


* Inherited from [\Twitter](classes/Twitter)

`public` `request(mixed  $resource, mixed  $method, array  $data = null, array  $files = null) : \stdClass|\stdClass[]`


#### search()

Returns tweets that match a specified query.


* Inherited from [\Twitter](classes/Twitter)

`public` `search(mixed  $query, mixed  $full = false) : \stdClass`


#### send()

Sends message to the Twitter.


* Inherited from [\Twitter](classes/Twitter)

`public` `send(mixed  $message, mixed  $media = null, mixed  $options = []) : \stdClass`


#### sendDirectMessage()

Sends a direct message to the specified user.


* Inherited from [\Twitter](classes/Twitter)

`public` `sendDirectMessage(mixed  $username, mixed  $message) : \stdClass`







***
[\\](Home) » Classes » Twitter