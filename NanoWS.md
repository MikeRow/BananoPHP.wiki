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

### subscribe()
> subscribe to topic

> ℹ️ Acknowledgement `ack` is always set `true`

<pre>
Arguments:
(string) $topic
(array)  $options , default []
</pre>
<pre>
Return:
(int) response ID
</pre>
```php
$nanows->subscribe($topic, $options);
```

### update()
> update topic

> ℹ️ Acknowledgement `ack` is always set `true`

<pre>
Arguments:
(string) $topic
(array)  $options , default []
</pre>
<pre>
Return:
(int) response ID
</pre>
```php
$nanows->update($topic, $options);
```

### unsubscribe()
> unsubscribe to topic

> ℹ️ Acknowledgement `ack` is always set `true`

<pre>
Arguments:
(string) $topic
</pre>
<pre>
Return:
(int) response ID
</pre>
```php
$nanows->unsubscribe($topic);
```

### keepalive()
> keepalive
<pre>
Return:
(int) action ID
</pre>
```php
$nanows->keepalive();
```

### listen()
> listen to WebSocket
<pre>
Return:
(array) response
</pre>
```php
$nanows->listen();
```