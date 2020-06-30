Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setVersion()](#setVersion)
- [setSSL()](#setSSL)
- [unsetSSL()](#unsetSSL)
- [setBasicAuth()](#setBasicAuth)
- [setNanoAuth()](#setNanoAuth)
- [unsetAuth()](#unsetAuth)

[**Usage**](#usage)

- [__call()](#__call)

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
(string)     $url      , default 'api/v2'
</pre>

```php
$nanorpc = new php4nano\NanoRPC($hostname, $port, $url);
```

### setVersion()
> set API version

> ℹ️ This setting is 1 by default

<pre>
Arguments:
(int) $version , 1/2
</pre>

```php
$nanorpc->setVersion(2);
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
> set Nano authentication, valid only for API v2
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
> method (CamelCase) as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)
<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
(array) response
</pre>

```php
$nanorpc->AccountWeight(['account' => $account]);
```

#### API v1 and v2

The return response is an `array` and stored in
```php
$this->response
```

The raw JSON response is a `string` and stored in
```php
$this->responseRaw
```

The HTTP status code is an `integer` and stored in<br/>
It will either be a valid HTTP status code or will be `0` if cURL was unable to connect
```php
$this->status
```

When cURL or node call fails for any reason, it will return `false` and put an error message<br/>
The error message is a `string` and stored in
```php
$this->error
```

#### API v2 only

The response ID is an `integer` and stored in
```php
$this->responseId
```

The response type is a `string`and stored in
```php
$this->responseType
```

The response timestamp (ms) is an `integer` and stored in
```php
$this->responseTime
```

The error code is an `integer` and stored in
```php
$this->errorCode
```