Class for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setSSL()](#setSSL)
- [unsetSSL()](#unsetSSL)
- [setBasicAuth()](#setBasicAuth)
- [unsetBasicAuth()](#unsetBasicAuth)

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
(dec_string) $port     , default '7076'
(string)     $url      , default null
</pre>

```php
$nanorpc = new php4nano\NanoRPC($hostname, $port, $url);
```

### setSSL()
> set SSL connection 
<pre>
Arguments:
(string) $path_to_certificate , default null
(bool)   $insecure            , default true
</pre>

```php
$nanorpc->setSSL();
```
Using optional CA certificate
```php
$nanorpc->setSSL($path_to_certificate);
```
Disabling cURL `--insecure`
```php
$nanorpc->setSSL($path_to_certificate, false);
```

### unsetSSL()
> unset SSL connection 

```php
$nanorpc->unsetSSL();
```

### setBasicAuth()
> set basic authentication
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

### unsetBasicAuth()
> unset basic authentication
```php
$nanorpc->unsetBasicAuth();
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
$nanorpc->account_balance(['account' => $account]);
```

The return `response` is an `array` and stored in 
```php
$this->response
```

The raw JSON `response` is stored in
```php
$this->responseRaw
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