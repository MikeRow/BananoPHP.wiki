Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setProtocol()](#setProtocol)
- [setOptions()](#setOptions)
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
- [responseType](#responsetype)
- [responseTime](#responsetime)
- [status](#status)
- [error](#error)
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

### setProtocol()
> set connection protocol

> ℹ️ This setting is `http` by default

<pre>
Arguments:
(string) $protocol , 'http'|'https'
</pre>
```php
$nanorpc->setProtocol($protocol);
```

### setOptions()
> set cURL options

<pre>
Arguments:
(array) $options (format at https://www.php.net/manual/en/function.curl-setopt.php)
</pre>
```php
$nanorpc->setOptions($options);
```

### setAPI()
> set API version

> ℹ️ This setting is `1` by default

<pre>
Arguments:
(int) $version , 1|2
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

> ⚠️ Valid only for API `v2`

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
if ERROR (bool)  false
if OK    (array) response
</pre>

```php
$nanorpc->AccountWeight(['account' => $account]);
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
$nanorpc->response
```

### responseRaw
> last raw response
<pre>
Return:
(string) raw response
</pre>
```php
$nanorpc->responseRaw
```

### responseType
> last response message type

> ⚠️ Available only for API `v2`

<pre>
Return:
(string) response type
</pre>
```php
$nanorpc->responseType
```

### responseTime
> last response timestamp (ms)

> ⚠️ Available only for API `v2`

<pre>
Return:
(int) timestamp
</pre>
```php
$nanorpc->responseTime
```

### status
> last HTTP status code
<pre>
Return:
(int) HTTP status
</pre>
```php
$nanorpc->status
```

### error
> last node or cURL error
<pre>
Return:
(string) error
</pre>
```php
$nanorpc->error
```

### errorCode
> last node error code

> ⚠️ Available only for API `v2`

<pre>
Return:
(int) error code
</pre>
```php
$nanorpc->errorCode
```