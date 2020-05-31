Class for building Nano blocks

Read detailed usage examples at https://github.com/mikerow/php4nano/wiki/tutorial-Build-blocks

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Data type**](#data-type)

- [block](#block)

[**Usage**](#usage)

- [setPrev()](#setPrev)
- [prev_auto()](#prev_auto)
- [work_set()](#work_set)
- [open()](#open)
- [receive()](#receive)
- [send()](#send)
- [change()](#change)

<br/>

## Configuration

Include NanoBlocks.php

```php
require_once 'path/to/php4nano/lib/NanoBlocks.php';
```

### __construct()
> initialize NanoBlocks object

```php
$nanoblocks = new php4nano\NanoBlocks( hex_string $private_key ) : null
```

<br/>

## Data type

### block

<pre>
[
    'type': 'state'
    'account': account
    'previous': block_id
    'representative': account
    'balance': raw amount
    'link': block_id / account
    'signature': signature
    'work': work
]
</pre>

<br/>

## Usage

### setPrev()
> Set previous block

> ⚠️ Previous block informations are required in order to build next block

```php
$nanoblocks->prev_set ( hex_string $block_id, array $block ) : null
```

### autoPrev()
> Automatically set previous block using the last built

> ℹ️ This setting is false by default

```php
$nanoblocks->autoPrev( bool $auto ) : null
```

### work_set()
> Set block work

| ℹ️ Work can be also added later by editing the returned block_content |
| --- |
<pre>
Arguments:
(hex_string) work
</pre>

```php
$nanoblocks->work_set( 'work' );
```

### open()
> Build open block
<pre>
Arguments:
(hex_string) pairing block_id
(string)     received raw amount
(string)     representative account_id
</pre>
<pre>
Return:
(array) block_content
</pre>

```php
$nanoblocks->open( 'block_id', 'amount', 'account_id' );
```
The `block_id` (hash) is a `string` and stored in 
```php
$this->hash
```
The return `block_content` is an `array` and stored in 
```php
$this->block
```

### receive()
> Build receive block
<pre>
Arguments:
(hex_string) pairing block_id
(string)     received raw amount
(string)     representative account_id , default null: prev_set() one used
</pre>
<pre>
Return:
(array) block_content
</pre>

```php
$nanoblocks->receive( 'block_id', 'amount' );
```
```php
$nanoblocks->receive( 'block_id', 'amount', 'account_id' );
```
The `block_id` (hash) is a `string` and stored in 
```php
$this->hash
```
The return `block_content` is an `array` and stored in 
```php
$this->block
```

### send()
> Build send block
<pre>
Arguments:
(string) destination account_id
(string) sent raw amount
(string) representative account_id , default null: prev_set() one used
</pre>
<pre>
Return:
(array) block_content
</pre>

```php
$nanoblocks->send( 'account_id', 'amount' );
```
```php
$nanoblocks->send( 'account_id', 'amount', 'account_id' );
```
The `block_id` (hash) is a `string` and stored in 
```php
$this->hash
```
The return `block_content` is an `array` and stored in 
```php
$this->block
```

### change()
> Build change block
<pre>
Arguments:
(string) representative account_id
</pre>
<pre>
Return:
(array) block_content
</pre>

```php
$nanoblocks->change( 'account_id' );
```
The `block_id` (hash) is a `string` and stored in 
```php
$this->hash
```
The return `block_content` is an `array` and stored in 
```php
$this->block
```