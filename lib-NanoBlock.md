Class for building Nano blocks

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

[**Examples**](#examples)

- [Build and publish open block](#build-and-publish-open-block)
- [Build and publish receive block](#build-and-publish-receive-block)
- [Build and publish send block](#build-and-publish-send-block)
- [Build and publish change block](#build-and-publish-change-block)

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

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoBlock object

<pre>
Arguments:
(hex_string) $owner_private_key
</pre>

```php
$nanoblock = new php4nano\NanoBlock($owner_private_key);
```

<br/>

## Usage

### setPrev()
> Set previous block

> ⚠️ Previous block informations are required to build all block types, except for the open type

<pre>
Arguments:
(hex_string) $previous_block_id
(block)      $previous_block
</pre>

```php
$nanoblock->setPrev($previous_block_id, $previous_block);
```

### autoPrev()
> Automatically set previous block using the last built

> ℹ️ This setting is false by default

<pre>
Arguments:
(bool) $auto
</pre>

```php
$nanoblock->autoPrev($auto);
```

### setWork()
> Set block work

> ℹ️ Work can be also added later by editing the returned block

<pre>
Arguments:
(hex_string) $work
</pre>

```php
$nanoblock->setWork($work);
```

### open()
> Build open block
<pre>
Arguments:
(hex_string) $pairing_block_id
(string)     $received_amount
(string)     $representative
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->open($pairing_block_id, $received_amount, $representative);
```
The return `block` ID is a `string` and stored in 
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
(string)     $received_amount
(string)     $representative   , default null: prev_set() one used
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->receive($pairing_block_id, $received_amount);
```
```php
$nanoblock->receive($pairing_block_id, $received_amount, $representative);
```
The return `block` ID is a `string` and stored in 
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
(string) $destination
(string) $sending_amount
(string) $representative , default null: setPrev() one used
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->send($destination, $sending_amount);
```
```php
$nanoblock->send($destination, $sending_amount, $representative);
```
The return `block` ID is a `string` and stored in 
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
(string) $representative
</pre>
<pre>
Return:
(block) built block
</pre>

```php
$nanoblock->change($representative);
```
The return `block` ID is a `string` and stored in 
```php
$this->blockId
```
The return `block` is an `array` and stored in 
```php
$this->block
```

<br/>

## Examples

`NanoTool::getWork()` is used to generate work, but one of these tools is highly recommended instead
- [nanocurrency/nano-work-server](https://github.com/nanocurrency/nano-work-server)
- [nanocurrency/nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

### Build and publish open block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$open_difficulty  = 'ffffffc000000000';
$pairing_block_id = '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890';
$received_amount  = '1000000000000000000000000000000';
$representative   = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC and NanoBlock
$nanorpc    = new php4nano\NanoRPC();
$nanoblock  = new php4nano\NanoBlock($private_key);

// Generate work
$work = NanoTool::getWork($public_key, $open_difficulty);

// Build block
$nanoblock->setWork($work);
$nanoblock->open($pairing_block_id, $received_amount, $representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblock->block
           ]);
```

### Build and publish receive block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$receive_difficulty = 'ffffffc000000000';
$pairing_block_id   = '30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890';
$received_amount    = '1000000000000000000000000000000';
$representative     = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC and NanoBlock
$nanorpc   = new php4nano\NanoRPC();
$nanoblock = new php4nano\NanoBlock($private_key);

// Get previous block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']
                ]);

// Generate work
$work = NanoTool::getWork($account_info['frontier'], $receive_difficulty);

// Build block
$nanoblock->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblock->setWork($work);
$nanoblock->receive($pairing_block_id, $received_amount, $representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblock->block
           ]);
```

### Build and publish send block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$send_difficulty = 'ffffffc000000000';
$destination     = 'nano_1u9gooj6g11oamjychqem4e76hi3dfnktaansq6unhr1drr7x5paf77c39mg';
$sending_amount  = '1000000000000000000000000000000';
$representative  = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC and NanoBlock
$nanorpc    = new php4nano\NanoRPC();
$nanoblock  = new php4nano\NanoBlock($private_key);

// Get previous block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']
                ]);

// Generate work
$work = NanoTool::getWork($account_info['frontier'], $send_difficulty);

// Build block
$nanoblock->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblock->setWork($work);
$nanoblock->send($destination, $sending_amount, $representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblock->block
           ]);
```

### Build and publish change block

```php
// Owner data
$private_key = '84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7';
$public_key  = 'DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE';
$account     = 'nano_3qn6aarraixinhuhdxfck5r46gpdrbu8xibr68cftj9114ks5cfgm78igtsc';

// Block data
$change_difficulty = 'ffffffc000000000';
$representative    = 'nano_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw';

// Initialize NanoRPC and NanoBlock
$nanorpc   = new php4nano\NanoRPC();
$nanoblock = new php4nano\NanoBlock($private_key);

// Get previous block data
$account_info = $nanorpc->account_info(['account' => $account]);
$block_info   = $nanorpc->block_info([
                    'json_block' => true,
                    'hash'       => $account_info['frontier']
                ]);

// Generate work
$work = NanoTool::getWork($account_info['frontier'], $change_difficulty);

// Build block
$nanoblock->setPrev($account_info['frontier'], $block_info['contents']);
$nanoblock->setWork($work);
$nanoblock->change($representative);

// Publish block
$process = $nanorpc->process([
               'json_block' => 'true',
               'block' => $nanoblock->block
           ]);
```