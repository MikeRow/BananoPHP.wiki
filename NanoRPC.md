Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setAPI()](#setAPI)
- [setSSL()](#setSSL)
- [unsetSSL()](#unsetSSL)
- [setBasicAuth()](#setBasicAuth)
- [setNanoAuth()](#setNanoAuth)
- [unsetAuth()](#unsetAuth)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [status](#status)
- [error](#error)
- [responseId](#responseid)
- [responseType](#responsetype)
- [responseTime](#responsetime)
- [errorCode](#errorcode)

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoRPC object
<pre>
Arguments:
(string)     $hostname , default 'localhost'
(int)        $port     , default 7076
(string)     $url      , default null
</pre>

```php
$nanorpc = new php4nano\NanoRPC($hostname, $port, $url);
```

### setAPI()
> set API version

> ℹ️ This setting is 1 by default

<pre>
Arguments:
(int) $version , 1/2
</pre>

```php
$nanorpc->setAPI(2);
```

### setSSL()
> set secure connection 
<pre>
Arguments:
(string) $path_to_CACertificate , default null
</pre>

```php
$nanorpc->setSSL();
```
Using optional CA certificate
```php
$nanorpc->setSSL($path_to_CACertificate);
```

### unsetSSL()
> unset secure connection 

```php
$nanorpc->unsetSSL();
```

### setBasicAuth()
> set Basic authentication
<pre>
Arguments:
(string) $username
(string) $password , default null
</pre>

```php
$nanorpc->setBasicAuth($username);
```
```php
$nanorpc->setBasicAuth($username, $password);
```

### setNanoAuth()
> set Nano authentication

> ⚠️ This setting is valid only for API v2

<pre>
Arguments:
(string) $nano_api_key
</pre>

```php
$nanorpc->setNanoAuth($nano_api_key);
```

### unsetAuth()
> unset authentication
```php
$nanorpc->unsetAuth();
```
		
<br/>
	
## Usage

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

> ℹ️ Method as CamelCase format for API v2

<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
(bool/array) false if an error occurs / response if OK
</pre>

```php
$nanorpc->AccountWeight(['account' => $account]);
```

<br/>

## Properties

### response
> last call response
<pre>
Return:
(array) response
</pre>
```php
$nanorpc->response
```

### responseRaw
> last call raw response
<pre>
Return:
(array) raw response
</pre>
```php
$nanorpc->responseRaw
```

### status
> last call HTTP status code
<pre>
Return:
(int) HTTP status
</pre>
```php
$nanorpc->status
```

### error
> last call node or cURL error
<pre>
Return:
(string) error
</pre>
```php
$nanorpc->error
```

### responseId
> last call response id

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(int) response id
</pre>
```php
$nanorpc->responseId
```

### responseType
> last call response `message_type`

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(string) response type
</pre>
```php
$nanorpc->responseType
```

### responseTime
> last call response `time`

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(int) response time
</pre>
```php
$nanorpc->responseTime
```

### errorCode
> last call error `code`

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(int) response error code
</pre>
```php
$nanorpc->erroCode
```