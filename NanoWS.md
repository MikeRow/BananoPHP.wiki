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
<pre>
Arguments:
(string) $topic
(array)  $options , default []
</pre>
<pre>
Return:
(int) action id
</pre>
```php
$nanows->subscribe($topic, $options);
```
Acknowledgement is always set

### update()
> update topic
<pre>
Arguments:
(string) $topic
(array)  $options , default []
</pre>
<pre>
Return:
(int) action id
</pre>
```php
$nanows->update($topic, $options);
```
Acknowledgement is always set

### unsubscribe()
> unsubscribe to topic
<pre>
Arguments:
(string) $topic
(array)  $options , default []
</pre>
<pre>
Return:
(int) action id
</pre>
```php
$nanows->unsubscribe($topic);
```
Acknowledgement is always set

### keepalive()
> keepalive
<pre>
Return:
(int) action id
</pre>
```php
$nanows->keepalive();
```

### listen()
> listen to WebSocket
<pre>
Return:
(array)
</pre>
```php
$nanows->listen();
```