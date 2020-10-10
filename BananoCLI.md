Class for interfacing to Banano node CLI

Read detailed CLI documentation at https://docs.nano.org/commands/command-line-interface/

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
> initialize BananoCLI object
<pre>
Arguments:
(string) $path_to_app , default '/home/banano/banano_node'
</pre>

```php
$bananocli = new MikeRow\BananoPHP\BananoCLI($path_to_app);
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
if error (bool)  false
if ok    (array) response
</pre>
	
```php
$bananocli->account_key(['account' => $account]);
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
$bananocli->response
```

### status
> last program exit code
<pre>
Return:
(int) program exit code
</pre>
```php
$bananocli->status
```

### error
> last error
<pre>
Return:
(string) error
</pre>
```php
$bananocli->error
```