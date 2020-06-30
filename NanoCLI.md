Class for interfacing to Nano node CLI

Read detailed CLI documentation at https://docs.nano.org/commands/command-line-interface/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Usage**](#usage)

- [__call()](#__call)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoCLI object
<pre>
Arguments:
(string) $path_to_nano_node , default '/home/nano/nano_node'
</pre>

```php
$nanocli = new php4nano\NanoCLI($path_to_nano_node);
```

<br/>

## Usage

### __call()
> method as command: [commands list](https://docs.nano.org/commands/command-line-interface/)
<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
(null/array) null if an error occurs or no output / response if OK
</pre>
	
```php
$nanocli->account_key(['account' => $account]);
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
$nanocli->response
```

### responseRaw
> last call raw response
<pre>
Return:
(string) raw response
</pre>
```php
$nanocli->responseRaw
```