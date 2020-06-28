Class for interfacing to Nano node IPC

Read detailed IPC documentation at https://docs.nano.org/integration-guides/ipc-integration/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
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
> initialize NanoIPC object
<pre>
Arguments:
(string)     $transport_type , 'unix_domain_socket'/'TCP'
(array)      $params
</pre>

```php
$nanoipc = new php4nano\NanoIPC($hostname, $port, $url);
```

### setNanoAuth()
> set Nano authentication
<pre>
Arguments:
(string) $nano_api_key
</pre>

```php
$nanoipc->setNanoAuth($nano_api_key);
```

### unsetAuth()
> unset authentication
```php
$nanoipc->unsetAuth();
```
		
<br/>
	
## Usage

### __call()
> method (CamelCase) as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)
<pre>
Arguments:
(array)
</pre>
<pre>
Return:
(array)
</pre>

```php
$nanoipc->AccountWeight(['account' => $account]);
```

The return response is an `array`
```php
$this->response
```

The raw JSON response is a `string`
```php
$this->responseRaw
```

The response timestamp (ms) is an `integer`
```php
$this->responseTime
```

When socket or node call fails for any reason, it will return `false` and put an error message<br/>
The error message is a `string`
```php
$this->error
```

The error code is an `integer`
```php
$this->errorCode
```