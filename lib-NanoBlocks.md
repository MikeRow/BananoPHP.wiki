Class for building Nano blocks

Read detailed usage examples at https://github.com/mikerow/php4nano/wiki/tutorial-Build-blocks

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)

[**Data type**](#data-type)

- [block_content](#block_content)

[**Usage**](#usage)

- [prev_set()](#prev_set)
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
<pre>
Arguments:
(hex_string) owner private_key
</pre>

```php
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( 'private_key' );
```

<br/>

## Data type

### block_content

<pre>
[
    'type': 'state'
    'account': account_id
    'previous': block_id
    'representative': account_id
    'balance': raw amount
    'link': block_id / account_id
    'signature': signature
    'work': work
]
</pre>

<br/>

## Usage

### prev_set()
> Set previous (head) block

| ⚠️ Previous block informations are required in order to build next block |
| --- |
<pre>
Arguments:
(hex_string) previous block_id
(array)      previous block_content
</pre>

```php
$nanoblocks->prev_set( 'block_id', 'block_content' );
```

### prev_auto()
> Automatically set previous (head) block using the last built

| ℹ️ This setting is false by default |
| --- |
<pre>
Arguments:
(bool) automatically set previous block
</pre>

```php
$nanoblocks->prev_auto( bool );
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