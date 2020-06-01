## Introduction

For some reasons, may arise the need of build a block to propagate it on the network at the right time, or to manage a custom wallet

Using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools) and [NanoBlocks](https://github.com/mikerow/php4nano/wiki/lib-NanoBlocks) classes is possible to build easily and quickly Nano blocks

Detailed information about Nano blocks at https://docs.nano.org/integration-guides/the-basics/#blocks-specifications

<br/>

## Examples

`NanoTools::work()` is used to generate work, but one of these tools is highly recommended instead
- [nanocurrency/nano-work-server](https://github.com/nanocurrency/nano-work-server)
- [nanocurrency/nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

### Shared code

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
require_once 'path/to/php4nano/lib/NanoBlocks.php';
require_once 'path/to/php4nano/lib/NanoRPC.php';
	
use php4nano\lib\NanoTools\NanoTools as NanoTools;
	
$nanorpc = new php4nano\lib\NanoRPC\NanoRPC();

$private_key = 'private_key'; // Owner account private key
$public_key  = 'public_key';  // Owner account public key
$account     = 'account_id';  // Owner account id
```

### Open

```php
$difficulty = 'ffffffc000000000'; // Current open difficulty

$work = NanoTools::work( $public_key, $difficulty ); // Generate work
	
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( $private_key ); // Set owner
$nanoblocks->work_set( $work ); // Set work
$nanoblocks->open( 'block_id', 'amount', 'account_id' ); // Build open block, arguments: pairing block_id, received raw amount, new representative account_id
	
$nanorpc->process( ['json_block'=>'true','block'=>$nanoblocks->block] ); // Process block
```

### Receive

```php
$difficulty   = 'ffffffc000000000'; // Current receive difficulty
$account_info = $nanorpc->account_info( ['account'=>$account] ); // Get previous (head) block_id
$block_info   = $nanorpc->block_info( ['json_block'=>true,'hash'=>$account_info['frontier']] ); // Get previous (head) block_content

$work = NanoTools::work( $account_info['frontier'], $difficulty ); // Generate work
	
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( $private_key ); // Set owner
$nanoblocks->prev_set( $account_info['frontier'], $block_info['contents'] ); // Set head block_id and block_content
$nanoblocks->work_set( $work ); // Set work
$nanoblocks->receive( 'block_id', 'amount', 'account_id' ); // Build receive block, arguments: pairing block_id, received raw amount, new representative account_id (optional)
	
$nanorpc->process( ['json_block'=>'true','block'=>$nanoblocks->block] ); // Process block
```

### Send

```php
$difficulty   = 'ffffffc000000000'; // Current send difficulty
$account_info = $nanorpc->account_info( ['account'=>$account] ); // Get previous (head) block_id
$block_info   = $nanorpc->block_info( ['json_block'=>true,'hash'=>$account_info['frontier']] ); // Get previous (head) block_content

$work = NanoTools::work( $account_info['frontier'], $difficulty ); // Generate work
	
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( $private_key ); // Set owner
$nanoblocks->prev_set( $account_info['frontier'], $block_info['contents'] ); // Set head block_id and block_content
$nanoblocks->work_set( $work ); // Set work
$nanoblocks->send( 'account_id', 'amount', 'account_id' ); // Build send block, arguments: destination account_id, sent raw amount, new representative account_id (optional)
	
$nanorpc->process( ['json_block'=>'true','block'=>$nanoblocks->block] ); // Process block
```

### Change

```php
$difficulty   = 'ffffffc000000000'; // Current change difficulty
$account_info = $nanorpc->account_info( ['account'=>$account] ); // Get previous (head) block_id
$block_info   = $nanorpc->block_info( ['json_block'=>true,'hash'=>$account_info['frontier']] ); // Get previous (head) block_content

$work = NanoTools::work( $account_info['frontier'], $difficulty ); // Generate work
	
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( $private_key ); // Set owner
$nanoblocks->prev_set( $account_info['frontier'], $block_info['contents'] ); // Set head block_id and block_content
$nanoblocks->work_set( $work ); // Set work
$nanoblocks->change( 'account_id' ); // Build change block, arguments: representative account_id
	
$nanorpc->process( ['json_block'=>'true','block'=>$nanoblocks->block] ); // Process block
```