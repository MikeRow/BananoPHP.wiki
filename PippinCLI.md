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
- [status](#status)
- [error](#error)

---

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize PippinCLI object
<pre>
Arguments:
(string) $path_to_app , default '/home/pippin/.local/bin/pippin-cli'
</pre>

```php
$pippincli = new MikeRow\Bandano\PippinCLI($path_to_app);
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
if error (bool)  false
if ok    (array) response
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

### status
> last program exit code
<pre>
Return:
(int) program exit code
</pre>
```php
$pippincli->status
```


### error
> last error
<pre>
Return:
(string) error
</pre>
```php
$pippincli->error
```