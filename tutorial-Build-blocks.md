## Introduction

For some reasons, may arise the need of build a block to propagate it on the network at the right time, or to manage a custom wallet

Using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools) and [NanoBlocks](https://github.com/mikerow/php4nano/wiki/lib-NanoBlocks) classes is possible to build easily and quickly a Nano block

More information about Nano blocks can be found in this [page](https://docs.nano.org/integration-guides/the-basics/#blocks-specifications)

<br/>

## Examples

`NanoTools::work()` is used to generate work, but one of these tools is highly recommended instead
- [nano-work-server](https://github.com/nanocurrency/nano-work-server)
- [nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

### Shared code

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
require_once 'path/to/php4nano/lib/NanoBlocks.php';
require_once 'path/to/php4nano/lib/NanoRPCExtension.php';
	
use php4nano\lib\NanoTools\NanoTools as NanoTools;
	
$nanorpc = new php4nano\lib\NanoRPCExtension\NanoRPCExtension();

$private_key = 'private_key'; // Owner account private key
$public_key  = 'public_key';  // Owner account public key
$account     = 'account_id';  // Owner account id
```

### Open

```php
$difficulty = 'ffffffc000000000'; // Current open difficulty

$work = NanoTools::work( $public_key, $difficulty );
	
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( $private_key );
$nanoblocks->work_set( $work );
$nanoblocks->open( 'block_id', 'amount', 'account_id' );
	
$nanorpc->process(['json_block'=>'true','block'=>$nanoblocks->block]);
```

### Receive

```php
$difficulty = 'ffffffc000000000'; // Current receive difficulty
$account_info = $nanorpc->account_info( ['account'=>$account] ); // Get last block_id
$block_info   = $nanorpc->block_info( ['json_block'=>true,'hash'=>$account_info['frontier']] ); // Get last block_content

$work = NanoTools::work( $account_info['frontier'], $difficulty );
	
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( $private_key );
$nanoblocks->work_set( $work );
$nanoblocks->receive( 'block_id', 'amount', 'account_id' );
	
$nanorpc->process(['json_block'=>'true','block'=>$nanoblocks->block]);
```

### Send

```php

```

### Change

```php

```