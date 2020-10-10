Class for interfacing to Banano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setBananoApi()](#setbananoapi)
- [setBananoApiKey()](#setbananoapikey)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [responseType](#responsetype)
- [responseTime](#responsetime)
- [status](#status)
- [error](#error)
- [errorCode](#errorcode)

---

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize BananoRPC object
<pre>
Arguments:
(string) $protocol , default 'http' , 'http'/'https' 
(string) $hostname , default 'localhost'
(int)    $port     , default 7076
(string) $url      , default null
(array)  $options  , default null   , format at https://www.php.net/manual/en/function.curl-setopt.php
</pre>

```php
$bananorpc = new MikeRow\BananoPHP\BananoRPC($protocol, $hostname, $port, $url, $options);
```

### setBananoApi()
> set Banano API version

> ℹ️ This setting is `1` by default

<pre>
Arguments:
(int) $banano_api_version , 1/2
</pre>

```php
$bananorpc->setBananoApi($banano_api_version);
```

### setBananoApiKey()
> set Banano API key

> ⚠️ Valid only for Banano API version `2`

<pre>
Arguments:
(string) $banano_api_key
</pre>

```php
$bananorpc->setBananoApiKey($banano_api_key);
```
		
<br/>
	
## Usage

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
if error (bool)  false
if ok    (array) response
</pre>

Using Banano API version `1`

```php
$bananorpc->account_weight(['account' => $account]);
```

Using Banano API version `2`

```php
$bananorpc->AccountWeight(['account' => $account]);
```

<br/>

## Properties

### response
> last response
<pre>
Return:
(array) response
</pre>
```php
$bananorpc->response
```

### responseRaw
> last raw response
<pre>
Return:
(string) raw response
</pre>
```php
$bananorpc->responseRaw
```

### responseType
> last response message type

> ⚠️ Available only for Banano API version `2`

<pre>
Return:
(string) response type
</pre>
```php
$bananorpc->responseType
```

### responseTime
> last response timestamp (ms)

> ⚠️ Available only for Banano API version `2`

<pre>
Return:
(int) timestamp
</pre>
```php
$bananorpc->responseTime
```

### status
> last HTTP status code
<pre>
Return:
(int) HTTP status
</pre>
```php
$bananorpc->status
```

### error
> last node/cURL error
<pre>
Return:
(string) error
</pre>
```php
$bananorpc->error
```

### errorCode
> last node error code

> ⚠️ Available only for Banano API version `2`

<pre>
Return:
(int) error code
</pre>
```php
$bananorpc->errorCode
```