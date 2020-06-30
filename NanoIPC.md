> ℹ️  Encoding `4` (json over flatbuffers) is used

<br/>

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
(array)      $parameters
</pre>
<pre>
$parameters for 'unix_domain_socket' $transport_type
[
    'path_to_socket' => (string) $path_to_socket
]
</pre>
<pre>
$parameters for 'TCP' $transport_type
[
    'hostname' => (string) $hostname
    'port'     => (int)    $port
]
</pre>
```php
$nanoipc = new php4nano\NanoIPC($transport_type, $parameters);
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
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

> ℹ️ Method as CamelCase format

<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
(array) response
</pre>

```php
$nanoipc->AccountWeight(['account' => $account]);
```

The return message is an `array` and stored in
```php
$this->response
```

The raw JSON response is a `string` and stored in
```php
$this->responseRaw
```

The response id is an `integer` and stored in
```php
$this->responseId
```

The message type is a `string` and stored in
```php
$this->responseType
```

The response timestamp (ms) is an `integer` and stored in
```php
$this->responseTime
```

The HTTP status code is an `integer` and stored in
```php
$this->status
```

The error is a `string` and stored in
```php
$this->error
```

The error code is an `integer` and stored in
```php
$this->errorCode
```