Class for interfacing to Pippin wallet CLI

Read detailed CLI documentation at https://github.com/appditto/pippin_nano_wallet#cli-documentation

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
> initialize PippinCLI object
<pre>
Arguments:
(string) $path_to_app , default '/home/nano/.local/bin/pippin-cli'
</pre>

```php
$pippincli = new php4nano\PippinCLI($path_to_app);
```

<br/>

## Usage

### __call()
> method as command: [commands list](https://github.com/appditto/pippin_nano_wallet#cli-documentation)
<pre>
Arguments:
(array) $arguments
</pre>
<pre>
Return:
if error     (null)
if no output (null)
if ok        (array) response
</pre>
	
```php
$pippincli->wallet_create(['seed' => 'D1352D4794EFBC666CBFC461AAB7EF4B989A11B5BA9E3C3A4473539155E06612']);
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
$pippincli->response
```

### responseRaw
> last raw response
<pre>
Return:
(string) raw response
</pre>
```php
$pippincli->responseRaw
```