Class for interfacing to Nano node RPC 2.0

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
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
> initialize NanoRPC2 object
<pre>
Arguments:
(string)     $hostname , default 'localhost'
(dec_string) $port     , default '7076'
(string)     $url      , default 'api/v2'
</pre>

```php
$nanorpc2 = new php4nano\NanoRPC2($hostname, $port, $url);
```

### setSSL()
> set secure connection 
<pre>
Arguments:
(string) $path_to_CACertificate , default null
</pre>

```php
$nanorpc2->setSSL();
```
Using optional CA certificate
```php
$nanorpc2->setSSL($path_to_CACertificate);
```

### unsetSSL()
> unset secure connection 

```php
$nanorpc2->unsetSSL();
```

### setBasicAuth()
> set Basic authentication
<pre>
Arguments:
(string) $username
(string) $password , default null
</pre>

```php
$nanorpc2->setBasicAuth($username);
```
```php
$nanorpc2->setBasicAuth($username, $password);
```

### setNanoAuth()
> set Nano authentication
<pre>
Arguments:
(string) $nano_api_key
</pre>

```php
$nanorpc2->setNanoAuth($nano_api_key);
```

### unsetAuth()
> unset authentication
```php
$nanorpc2->unsetAuth();
```
		
<br/>
	
## Usage

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)
<pre>
Arguments:
(array)
</pre>
<pre>
Return:
(array)
</pre>

```php
$nanorpc2->AccountWeight(['account' => $account]);
```

The return response is an `array` and stored in 
```php
$this->response
```

The raw JSON response is a `string` and stored in
```php
$this->responseRaw
```

The response timestamp (ms) is a `string` and is stored in
```php
$this->responseTime
```

The response code is a `string` and stored in
```php
$this->responseCode
```

When cURL or node call fails for any reason, it will return `false` and put the error message in 
```php
$this->error
```

The HTTP status code is an `integer` and can be found in
```php
$this->status
```
It will either be a valid HTTP status code or will be `0` if cURL was unable to connect