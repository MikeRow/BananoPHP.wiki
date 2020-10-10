Class for interfacing to Banano node IPC

Read detailed IPC documentation at https://docs.nano.org/integration-guides/ipc-integration/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setBananoEncoding()](#setbananoencoding)
- [setBananoApiKey()](#setbananoapikey)
- [open()](#open)
- [close()](#close)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [responseType](#responsetype)
- [responseTime](#responsetime)
- [error](#error)
- [errorCode](#errorcode)

---

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize BananoIPC object

<pre>
Arguments:
(string) $transport_type , 'unix'/'tcp'
(array)  $parameters     , default null
(array)  $options        , default null
</pre>
<pre>
if $transport_type == 'unix'

$parameters
[
    (string) $path_to_socket , default '/tmp/banano'
]
$options
[
    'timeout' => (float) $timeout , default 15
    'flags'   => (int)   $flags   , default STREAM_CLIENT_CONNECT , format at https://www.php.net/manual/en/function.stream-socket-client.php
    'context' => (array) $context , default null                  , format at https://www.php.net/manual/en/context.php
]
</pre>
<pre>
if $transport_type == 'tcp'

$parameters
[
    (string) $hostname , default 'localhost'
    (int)    $port     , default 7077
]
$options
[
    'timeout' => (float) $timeout , default 15
    'flags'   => (int)   $flags   , default STREAM_CLIENT_CONNECT , format at https://www.php.net/manual/en/function.stream-socket-client.php
    'context' => (array) $context , default null                  , format at https://www.php.net/manual/en/context.php
]
</pre>
```php
$bananoipc = new MikeRow\BananoPHP\BananoIPC($transport_type, $parameters, $options);
```

### setBananoEncoding()
> set Banano encoding

> ℹ️ This setting is `2` by default

<pre>
Arguments:
(int) $banano_encoding, 1/2/3/4
</pre>

```php
$bananoipc->setBananoEncoding($banano_encoding);
```

### setBananoApiKey()
> set Banano API key

> ⚠️ Valid only for Banano encoding `3` `4`

<pre>
Arguments:
(string) $banano_api_key
</pre>

```php
$bananoipc->setBananoApiKey($banano_api_key);
```

### open()
> open transport connection
<pre>
Return:
if error (bool) false
if ok    (bool) true
</pre>
```php
$bananoipc->open();
```

### close()
> close transport connection
```php
$bananoipc->close();
```

<br/>
	
## Usage

### __call()
> method as action: [actions list](https://docs.nano.org/commands/rpc-protocol/)

<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
if error (bool)  false
if ok    (array) response
</pre>

Using Banano encoding `3` `4`

```php
$bananoipc->AccountWeight(['account' => $account]);
```

Using Banano encoding `1` `2`

```php
$bananoipc->account_weight(['account' => $account]);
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
$bananoipc->response
```

### responseRaw
> last raw response
<pre>
Return:
(string) raw response
</pre>
```php
$bananoipc->responseRaw
```

### responseType
> last response message type

> ⚠️ Available only for Banano encoding `3` `4`

<pre>
Return:
(string) response type
</pre>
```php
$bananoipc->responseType
```

### responseTime
> last response timestamp (ms)

> ⚠️ Available only for Banano encoding `3` `4`

<pre>
Return:
(int) timestamp
</pre>
```php
$bananoipc->responseTime
```

### error
> last node/socket error
<pre>
Return:
(string) error
</pre>
```php
$bananoipc->error
```

### errorCode
> last node error code

> ⚠️ Available only for Banano encoding `3` `4`

<pre>
Return:
(int) error code
</pre>
```php
$bananoipc->errorCode
```