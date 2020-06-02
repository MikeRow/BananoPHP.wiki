## Introduction

For some reasons, may arise the need of build a block to propagate it on the network at the right time, or to manage a custom wallet

Using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools) and [NanoBlocks](https://github.com/mikerow/php4nano/wiki/lib-NanoBlocks) classes is possible to build easily and quickly Nano blocks

Detailed information about Nano blocks at https://docs.nano.org/integration-guides/the-basics/#blocks-specifications

<br/>

## Examples

`NanoTools::work()` is used to generate work, but one of these tools is highly recommended instead
- [nanocurrency/nano-work-server](https://github.com/nanocurrency/nano-work-server)
- [nanocurrency/nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

### Shared header

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
require_once 'path/to/php4nano/lib/NanoBlocks.php';
require_once 'path/to/php4nano/lib/NanoRPCExt.php';

use php4nano\NanoTools as NanoTools;

// Owner data
$private_key      = ''; // Owner account secret key
$public_key       = ''; // Owner account public key
$account          = ''; // Owner account
```

### Open

```php
// Block data
$difficulty       = 'ffffffc000000000'; // Open difficulty
$pairing_block_id = ''; // Pairing block_id
$received_amount  = ''; // Received amount
$representative   = ''; // Opening representative

// Initialize NanoRPC and NanoBlocks
$nanorpc    = new php4nano\NanoRPCExt();
$nanoblocks = new php4nano\NanoBlocks($private_key);

// Get external block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']       
                ]);
$work         = NanoTools::getWork($public_key, $difficulty);

// Build block
$nanoblocks->setWork($work);
$nanoblocks->open($pairing_block_id, $received_amount, $representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblocks->block
           ]);

// Results and debug
if ($nanorpc->error) {
    echo $nanorpc->error . PHP_EOL;
}

var_dump($process);
```

### Receive

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
require_once 'path/to/php4nano/lib/NanoBlocks.php';
require_once 'path/to/php4nano/lib/NanoRPCExt.php';

use php4nano\NanoTools as NanoTools;

// Owner data
$private_key      = ''; // Owner account secret key
$public_key       = ''; // Owner account public key
$account          = ''; // Owner account

// Block data
$difficulty       = 'ffffffc000000000'; // Receive difficulty
$pairing_block_id = ''; // Pairing block_id
$received_amount  = ''; // Received amount
$representative   = ''; // New representative (optional)

// Initialize NanoRPC and NanoBlocks
$nanorpc    = new php4nano\NanoRPCExt();
$nanoblocks = new php4nano\NanoBlocks($private_key);

// Get external block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']
                ]);
$work         = NanoTools::getWork($account_info['frontier'], $difficulty);

// Build block
$nanoblocks->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblocks->setWork($work);
$nanoblocks->receive($pairing_block_id, $received_amount, $representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblocks->block
           ]);

// Results and debug
if ($nanorpc->error) {
    echo $nanorpc->error . PHP_EOL;
}

var_dump($process);
```

### Send

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
require_once 'path/to/php4nano/lib/NanoBlocks.php';
require_once 'path/to/php4nano/lib/NanoRPCExt.php';

use php4nano\NanoTools as NanoTools;

// Owner data
$private_key    = ''; // Owner account secret key
$public_key     = ''; // Owner account public key
$account        = ''; // Owner account

// Block data
$difficulty     = 'ffffffc000000000'; // Send difficulty
$destination    = ''; // Destination account
$sending_amount = ''; // Sending amount
$representative = ''; // New representative (optional)

// Initialize NanoRPC and NanoBlocks
$nanorpc    = new php4nano\NanoRPCExt();
$nanoblocks = new php4nano\NanoBlocks($private_key);

// Get external block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']
                ]);
$work         = NanoTools::getWork($account_info['frontier'], $difficulty);

// Build block
$nanoblocks->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblocks->setWork($work);
$nanoblocks->send($destination, $sending_amount, $representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblocks->block
           ]);

// Results and debug
if ($nanorpc->error) {
    echo $nanorpc->error . PHP_EOL;
}

var_dump($process);
```

### Change

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
require_once 'path/to/php4nano/lib/NanoBlocks.php';
require_once 'path/to/php4nano/lib/NanoRPCExt.php';

use php4nano\NanoTools as NanoTools;

// Owner data
$private_key    = ''; // Owner account secret key
$public_key     = ''; // Owner account public key
$account        = ''; // Owner account

// Block data
$difficulty     = 'ffffffc000000000'; // Receive difficulty
$representative = ''; // New representative

// Initialize NanoRPC and NanoBlocks
$nanorpc    = new php4nano\NanoRPCExt();
$nanoblocks = new php4nano\NanoBlocks($private_key);

// Get external block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']
                ]);
$work         = NanoTools::getWork($account_info['frontier'], $difficulty);

// Build block
$nanoblocks->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblocks->setWork($work);
$nanoblocks->change($representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblocks->block
           ]);

// Results and debug
if ($nanorpc->error) {
    echo $nanorpc->error . PHP_EOL;
}

var_dump($process);
```