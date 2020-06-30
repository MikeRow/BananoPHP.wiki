Class for interfacing to Nano node WebSocket

Read detailed WebSocket documentation at https://docs.nano.org/integration-guides/websockets/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [__destruct()](#__destruct)

[**Usage**](#usage)

- [subscribe()](#subscribe)
- [update()](#update)
- [unsubscribe()](#unsubscribe)
- [keepalive()](#keepalive)
- [listen()](#listen)

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoIPC object, encoding `4` (json over flatbuffers) is used
<pre>
Arguments:
(string)     $transport_type , 'unix_domain_socket'/'TCP'
(array)      $params
</pre>
<pre>
$params for 'unix_domain_socket' $transport_type
[
    'path_to_socket' => (string) $path_to_socket
]
</pre>
<pre>
$params for 'TCP' $transport_type
[
    'hostname' => (string) $hostname
    'port'     => (int)    $port
]
</pre>
```php
$nanoipc = new php4nano\NanoIPC($transport_type, $params);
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

The response type is a `string`
```php
$this->responseType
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