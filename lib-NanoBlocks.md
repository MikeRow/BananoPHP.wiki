## Configuration

Include NanoBlocks.php

```php
require_once 'path/to/php4nano/lib/NanoBlocks.php';
```

Initialize NanoRPC object

```php
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( 'private_key' );
```

<br/>

## Usage

### prev_set()
> Set latest head block
<pre>
Arguments:
(hex_string) block id
(array)      block content, read format https://docs.nano.org/commands/rpc-protocol/#block_info (subtree 'content')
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
$nanoblocks->work_set( 'block_id', ['type'=>'state',...] );
```