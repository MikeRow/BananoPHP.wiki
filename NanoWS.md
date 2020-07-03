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
(array)      $options  , default [] (format at https://github.com/Textalk/websocket-php#constructor-options)
</pre>

```php
$nanows = new php4nano\NanoWS($hostname, $port, $url, $options);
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
<pre>
Arguments:
(string) $topic
(array)  $options , default []
(bool)   $ack     , default false
</pre>
<pre>
Return:
(int) request ID
</pre>
```php
$nanows->subscribe($topic, $options, $ack);
```

### update()
> update topic
<pre>
Arguments:
(string) $topic
(array)  $options , default []
(bool)   $ack     , default false
</pre>
<pre>
Return:
(int) request ID
</pre>
```php
$nanows->update($topic, $options, $ack);
```

### unsubscribe()
> unsubscribe to topic
<pre>
Arguments:
(string) $topic
(bool)   $ack   , default false
</pre>
<pre>
Return:
(int) request ID
</pre>
```php
$nanows->unsubscribe($topic, $ack);
```

### keepalive()
> keepalive
<pre>
Return:
(int) request ID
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