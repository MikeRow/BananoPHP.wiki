## Introduction

For some reasons, may arise the need of build a block to propagate it on the network at the right time, or to manage a custom wallet

Using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools) class is possible to build easily and quickly a Nano block

The following examples will show the structure of 4 types of block usable via [process](https://docs.nano.org/commands/rpc-protocol/#process) action

<br/>

## Examples

```php
$secret_key = 'secret_key'; // Owner account secret key
$difficulty = 'difficulty'; // PoW difficulty to match, hexadecimal format
$raw_signature = [];
```

These examples use NanoTools::work() to generate work, but I higly recommend to use [nano-work-server](https://github.com/nanocurrency/nano-work-server) or [nano-pow-server](https://github.com/nanocurrency/nano-pow-server) for best performances

### Open

```php
$raw_signature[] = NanoTools::preamble;
$raw_signature[] = 'account_id'; // Owner account
$raw_signature[] = NanoTools::empty32;
$raw_signature[] = 'account_id'; // Representative account to delegate weight
$raw_signature[] = 'balance'; // Raw funds received, hexadecimal format
$raw_signature[] = 'block_id'; // Pairing block's hash (block id sending funds)

$block_id = NanoTools::hash_array( $raw_signature, 64 ); // Get block id / message to sign
$signature = NanoTools::sign( $secret_key, $block_id ); // Sign the message
$work = NanoTools::work( $block_id, $difficulty ); // Generate a work
```