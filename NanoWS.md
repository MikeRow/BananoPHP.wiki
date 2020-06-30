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
> initialize NanoWS object
<pre>
Arguments:
(string)     $hostname , default 'localhost'
(int)        $port     , default 7078
(string)     $url      , default null
</pre>

```php
$nanows = new php4nano\NanoWS($hostname, $port, $url);
```

### __destruct()
> close WebSocket connection
```php
unset($nanows);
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