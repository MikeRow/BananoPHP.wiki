Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [SSL_set()](#ssl_set)
- [auth_set()](#auth_set)

[**Usage**](#usage)

- [__call()](#__call)

<br/>

## Configuration

Include NanoRPC.php

```php
require_once 'path/to/php4nano/lib/NanoRPC.php';
```

### __construct()
> initialize NanoRPC object
<pre>
Arguments:
(string)     hostname , default 'localhost'
(dec_string) port     , default '7076'
(string)     url      , default null
</pre>

```php
$nanorpc = new php4nano\lib\NanoRPC\NanoRPC( 'hostname', 'port', 'url' );
```

### SSL_set()
> set SSL connection 
<pre>
Arguments:
(string) path to certificate , default null
</pre>

```php
$nanorpc->SSL_set();
```
Using optional CA certificate
```php
$nanorpc->SSL_set( 'path/to/mycertificate.cert' );
```

### auth_set()
> set authentication
<pre>
Arguments:
(string) username
(string) password , default null
</pre>

```php
$nanorpc->auth_set( 'username' );
```
```php
$nanorpc->auth_set( 'username', 'password' );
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
$nanorpc->account_balance( ['account'=>'account_id'] );
```

The return response is an `array` and stored in 
```php
$this->response
```

The raw JSON response is stored in
```php
$this->response_raw
```

When cURL or node call fails for any reason, it will return `false` and put the error message in 
```php
$this->error
```

The HTTP `status` code can be found in
```php
$this->status
```
It will either be a valid HTTP status code or will be `0` if cURL was unable to connect