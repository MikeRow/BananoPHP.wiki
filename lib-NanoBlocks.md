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

Include NanoBlocks.php

```php
require_once 'path/to/php4nano/lib/NanoBlocks.php';
```

### __construct()
> initialize NanoBlocks object

<pre>
Arguments:
(hex_string) $owner_private_key
</pre>

```php
$nanoblocks = new php4nano\NanoBlocks($owner_private_key);
```

<br/>

## Usage

### setPrev()
> Set previous block

> ⚠️ Previous block informations are required in order to build all block types, except for the open type

<pre>
Arguments:
(hex_string) $block_id
(array)      $block
</pre>

```php
$nanoblocks->setPrev($block_id, $block);
```

### autoPrev()
> Automatically set previous block using the last built

> ℹ️ This setting is false by default

<pre>
Arguments:
(bool) $auto
</pre>

```php
$nanoblocks->autoPrev($auto);
```

### setWork()
> Set block work

> ℹ️ Work can be also added later by editing the returned block_content

<pre>
Arguments:
(hex_string) $work
</pre>

```php
$nanoblocks->work_set($work);
```

### open()
> Build open block
<pre>
Arguments:
(hex_string) $pairing_block_id
(string)     $received_raw
(string)     $representative_account
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->open($pairing_block_id, $received_raw, $representative_account);
```
The built `blockId` is a `string` and stored in 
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
(string)     $received_raw
(string)     $representative_account , default null: prev_set() one used
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->receive($pairing_block_id, $received_raw);
```
```php
$nanoblocks->receive($pairing_block_id, $received_raw, $representative_account);
```
The built `blockId` is a `string` and stored in 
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
(string) $destination_account
(string) $sent_raw
(string) $representative_account , default null: setPrev() one used
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->send($destination_account, $sent_raw);
```
```php
$nanoblocks->send($destination_account, $sent_raw, $representative_account);
```
The built `blockId` is a `string` and stored in 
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
(string) $representative_account
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->change($representative_account);
```
The built `blockId` is a `string` and stored in 
```php
$this->blockId
```
The return `block` is an `array` and stored in 
```php
$this->block
```