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
<pre>
Return:
(bool) false if fails, true if ok
</pre>

```php
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( 'private_key' );
```

<br/>

## Usage

Read detailed usage examples at https://github.com/mikerow/php4nano/wiki/tutorial-Build-blocks

<br/>

<pre>
Format for block_content:
[
    'type': 'state",
    'account': account_id,
    'previous': block_id,
    'representative': account_id,
    'balance': raw amount,
    'link': block_id / account_id,
    'signature': signature,
    'work': work
]
</pre>

### prev_set()
> Set previous (head) block

| ⚠️ Previous block informations are required in order to build next block |
| --- |
<pre>
Arguments:
(hex_string) previous block_id
(array)      previous block_content
</pre>
<pre>
Return:
(bool) false if fails, true if ok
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
<pre>
Return:
(bool) true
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
<pre>
Return:
(bool) false if fails, true if ok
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
(bool/array) false if fails, block_content if ok
</pre>

```php
$nanoblocks->open( 'block_id', 'amount', 'account_id' );
```
The block_id (hash) is a string and stored in 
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
(bool/array) false if fails, block_content if ok
</pre>

```php
$nanoblocks->receive( 'block_id', 'amount' );
```
```php
$nanoblocks->receive( 'block_id', 'amount', 'account_id' );
```
The block_id (hash) is a string and stored in 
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
(bool/array) false if fails, block_content if ok
</pre>

```php
$nanoblocks->send( 'account_id', 'amount' );
```
```php
$nanoblocks->send( 'account_id', 'amount', 'account_id' );
```
The block_id (hash) is a string and stored in 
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
(bool/array) false if fails, block_content if ok
</pre>

```php
$nanoblocks->change( 'account_id' );
```
The block_id (hash) is a string and stored in 
```php
$this->hash
```
The return block_content is an array and stored in 
```php
$this->block
```