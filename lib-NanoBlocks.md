## Configuration

Include NanoBlocks.php

```php
require_once 'path/to/php4nano/lib/NanoBlocks.php';
```

Initialize NanoBlocks object

```php
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( 'private_key' );
```

<br/>

## Usage

Detailed usage examples in this [page](https://github.com/mikerow/php4nano/wiki/tutorial-Build-blocks)

<br/>

Functions `open()`, `receive()`, `send()`, `change()` return block hash is stored in 
```php
$this->hash
```

Functions `open()`, `receive()`, `send()`, `change()` return block content is stored in 
```php
$this->block
```

### prev_set()
> Set latest head block
<pre>
Arguments:
(hex_string) head block_id
(array)      head block content, format at https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
</pre>

```php
$nanoblocks->prev_set( 'block_id', ['type'=>'state',...] );
```

### work_set()
> Set next block work
<pre>
Arguments:
(hex_string) work
</pre>

```php
$nanoblocks->work_set( 'work' );
```

### open()
> Create open block
<pre>
Arguments:
(hex_string) pairing block_id
(string)     received raw amount
(string)     representative account_id
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->open( 'block_id', 'amount', 'account_id' );
```

### receive()
> Create receive block
<pre>
Arguments:
(hex_string) pairing block_id
(string)     received raw amount
(string)     representative account_id (default null, prev_set() one used)
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->receive( 'block_id', 'amount' );
```
```php
$nanoblocks->receive( 'block_id', 'amount', 'account_id' );
```

### send()
> Create send block
<pre>
Arguments:
(string) destination account_id
(string) sent raw amount
(string) representative account_id (default null, prev_set() one used)
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->send( 'account_id', 'amount' );
```
```php
$nanoblocks->send( 'account_id', 'amount', 'account_id' );
```

### change()
> Create change block
<pre>
Arguments:
(string) representative account_id
</pre>
<pre>
Return:
(array) block
</pre>

```php
$nanoblocks->change( 'account_id' );
```