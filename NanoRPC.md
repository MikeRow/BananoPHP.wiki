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

## Properties

The return response / `message` is stored in
```php
$this->response
```

#### API v1 / v2

The raw JSON response is stored in
```php
$this->responseRaw
```

The HTTP status code is stored in
```php
$this->status
```

The error is stored in
```php
$this->error
```

#### API v2 only

The response `id` is stored in
```php
$this->responseId
```

The `message_type` is stored in
```php
$this->responseType
```

The response `time` (ms) is stored in
```php
$this->responseTime
```

The error `code` is stored in
```php
$this->errorCode
```