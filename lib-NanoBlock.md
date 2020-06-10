Class for building Nano blocks

Read detailed usage examples at https://github.com/mikerow/php4nano/wiki/tutorial-Build-blocks

<br/>

## Index

[**Data type**](#data-type)

- [block](#block)

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Usage**](#usage)

- [setPrev()](#setPrev)
- [autoPrev()](#autoPrev)
- [setWork()](#setWork)
- [open()](#open)
- [receive()](#receive)
- [send()](#send)
- [change()](#change)

[**Examples**](#examples)

<br/>

## Data type

### block

<pre>
[
    'type'           => 'state'
    'account'        => (string)
    'previous'       => (hex_string)
    'representative' => (string)
    'balance'        => (string)
    'link'           => (string)
    'signature'      => (hex_string)
    'work'           => (hex_string)
]
</pre>

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoBlock object

<pre>
Arguments:
(hex_string) $owner_private_key
</pre>

```php
$nanoblock = new php4nano\NanoBlock($owner_private_key);
```

<br/>

## Usage

### setPrev()
> Set previous block

> ⚠️ Previous block informations are required to build all block types, except for the open type

<pre>
Arguments:
(hex_string) $previous_block_id
(block)      $previous_block
</pre>

```php
$nanoblock->setPrev($previous_block_id, $previous_block);
```

### autoPrev()
> Automatically set previous block using the last built

> ℹ️ This setting is false by default

<pre>
Arguments:
(bool) $auto
</pre>

```php
$nanoblock->autoPrev($auto);
```

### setWork()
> Set block work

> ℹ️ Work can be also added later by editing the returned block

<pre>
Arguments:
(hex_string) $work
</pre>

```php
$nanoblock->setWork($work);
```

### open()
> Build open block
<pre>
Arguments:
(hex_string) $pairing_block_id
(string)     $received_amount
(string)     $representative
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->open($pairing_block_id, $received_amount, $representative);
```
The return `block` ID is a `string` and stored in 
```php
$this->blockId
```
The return `block` is an `array` and stored in 
```php
$this->block
```

### receive()
> Build receive block
<pre>
Arguments:
(hex_string) $pairing_block_id
(string)     $received_amount
(string)     $representative   , default null: prev_set() one used
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->receive($pairing_block_id, $received_amount);
```
```php
$nanoblock->receive($pairing_block_id, $received_amount, $representative);
```
The return `block` ID is a `string` and stored in 
```php
$this->blockId
```
The return `block` is an `array` and stored in 
```php
$this->block
```

### send()
> Build send block
<pre>
Arguments:
(string) $destination
(string) $sending_amount
(string) $representative , default null: setPrev() one used
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->send($destination, $sending_amount);
```
```php
$nanoblock->send($destination, $sending_amount, $representative);
```
The return `block` ID is a `string` and stored in 
```php
$this->blockId
```
The return `block` is an `array` and stored in 
```php
$this->block
```

### change()
> Build change block
<pre>
Arguments:
(string) $representative
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->change($representative);
```
The return `block` ID is a `string` and stored in 
```php
$this->blockId
```
The return `block` is an `array` and stored in 
```php
$this->block
```

<br/>

## Examples