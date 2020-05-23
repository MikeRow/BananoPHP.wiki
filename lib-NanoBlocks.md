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

### prev_set()
> Set latest head block

| ⚠️ Previous (head) block informations are required in order to build next block |
| --- |
<pre>
Arguments:
(hex_string) head block_id
(array)      head block_content, format at https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
</pre>

```php
$nanoblocks->prev_set( 'block_id', ['type'=>'state',...] );
```

### prev_auto()
> Automatically update previous (head) block with the last built

<pre>
Arguments:
(bool) update
</pre>

Previous (head) block is automatically updated
```php
$nanoblocks->prev_auto( true );
```
Previous (head) block isn't automatically updated (default)
```php
$nanoblocks->prev_auto( false );
```

### work_set()
> Set next block work

| ⚠️ Work needs to be set manually in order to build next block |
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
(array) block_content, format at https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
</pre>

```php
$nanoblocks->open( 'block_id', 'amount', 'account_id' );
```
The return block_id is a string and stored in 
```php
$this->hash
```
The return block_content is an array and stored in 
```php
$this->block
```

### receive()
> Build receive block
<pre>
Arguments:
(hex_string) pairing block_id
(string)     received raw amount
(string)     representative account_id (default null, prev_set() one used)
</pre>
<pre>
Return:
(array) block_content, format at https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
</pre>

```php
$nanoblocks->receive( 'block_id', 'amount' );
```
```php
$nanoblocks->receive( 'block_id', 'amount', 'account_id' );
```
The return block_id is a string and stored in 
```php
$this->hash
```
The return block_content is an array and stored in 
```php
$this->block
```

### send()
> Build send block
<pre>
Arguments:
(string) destination account_id
(string) sent raw amount
(string) representative account_id (default null, prev_set() one used)
</pre>
<pre>
Return:
(array) block_content, format at https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
</pre>

```php
$nanoblocks->send( 'account_id', 'amount' );
```
```php
$nanoblocks->send( 'account_id', 'amount', 'account_id' );
```
The return block_id is a string and stored in 
```php
$this->hash
```
The return block_content is an array and stored in 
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
(array) block_content, format at https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
</pre>

```php
$nanoblocks->change( 'account_id' );
```
The return block_id is a string and stored in 
```php
$this->hash
```
The return block_content is an array and stored in 
```php
$this->block
```