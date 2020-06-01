Class for interfacing to Nano node command line interface

Read detailed CLI documentation at https://docs.nano.org/commands/command-line-interface/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Usage**](#usage)

- [__call()](#__call)

<br/>

## Configuration

Include NanoCLI.php
	
```php
require_once 'path/to/php4nano/lib/NanoCLI.php';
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
(array)
</pre>
<pre>
Return:
(array)
</pre>
	
```php
$nanocli->account_key(['account' => $account]);
```

The return `response` is an `array`, in which each element represents a row of the output, and stored in 
```php
$this->response
```

The return raw `response` is a `string` and stored in
```php
$this->responseRaw
```

The return is `null` if there is no ouput or an error occurs