Class for interfacing to Nano node IPC

Read detailed IPC documentation at https://docs.nano.org/integration-guides/ipc-integration/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setEncoding()](#setEncoding)
- [setNanoAuth()](#setNanoAuth)
- [unsetAuth()](#unsetAuth)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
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

### setEncoding()
> set encoding

> ℹ️ This setting is 1 by default

<pre>
Arguments:
(int) $encoding, 1/2/4 (3 not supported)
</pre>

```php
$nanoipc->setEncoding($encoding);
```

### setNanoAuth()
> set Nano authentication

> ⚠️ This setting is valid only for encoding 4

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

<br/>

## Properties

### response
> last call response
<pre>
Return:
(array) response
</pre>
```php
$nanoipc->response
```

### responseRaw
> last call raw response
<pre>
Return:
(array) raw response
</pre>
```php
$nanoipc->responseRaw
```

### error
> last call node or cURL error
<pre>
Return:
(string) error
</pre>
```php
$nanoipc->error
```

### responseId
> last call response ID

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(int) response ID
</pre>
```php
$nanoipc->responseId
```

### responseType
> last call response `message_type`

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(string) response type
</pre>
```php
$nanoipc->responseType
```

### responseTime
> last call response `time`

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(int) response time
</pre>
```php
$nanoipc->responseTime
```

### errorCode
> last call error `code`

> ⚠️ Available only for encoding 3 / 4

<pre>
Return:
(int) response error code
</pre>
```php
$nanoipc->erroCode
```