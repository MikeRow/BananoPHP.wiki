## Introduction

For some reasons, may arise the need of build a block to propagate it on the network at the right time, or to manage a custom wallet

Using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools) class is possible to build easily and quickly a Nano block

The following examples will show the structure of 4 types of block usable via [process](https://docs.nano.org/commands/rpc-protocol/#process) action<br/>
More information about Nano blocks can be found in this [page](https://docs.nano.org/integration-guides/the-basics/#blocks-specifications)

<br/>

## Examples

`NanoTools::work()` is used to generate work, but one of these tools is highly recommended instead
- [nano-work-server](https://github.com/nanocurrency/nano-work-server)
- [nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

### Shared code

```php
$owner          = 'account_id'; // Owner account
$private_key    = 'private_key'; // Owner account private key
$public_key     = 'public_key'; // Owner account public key
$difficulty     = 'difficulty'; // PoW difficulty to match, 8 byte hexadecimal format
$representative = 'account_id'; // Representative account to delegate weight
$raw_signature  = [];
$block          = [];
```

### Open

```php
$received_balance = 'balance'; // Raw funds received, 16 byte hexadecimal format
$pairing_block    = 'block_id'; // Pairing block's hash (block id sending funds)

$raw_signature[] = NanoTools::preamble;
$raw_signature[] = $public_key; 
$raw_signature[] = NanoTools::empty32;
$raw_signature[] = NanoTools::account2public( $representative ); 
$raw_signature[] = $received_balance;
$raw_signature[] = $pairing_block;

$block_id  = NanoTools::hash_array( $raw_signature, 32 ); // Get block id / message to sign
$signature = NanoTools::sign( $private_key, $block_id ); // Sign message
$work      = NanoTools::work( $public_key, $difficulty ); // Generate work

$block =
[
    'type'           => 'state',
    'account'        => $owner,
    'previous'       => NanoTools::empty32,
    'representative' => $representative,
    'balance'        => NanoTools::str_hex2dec( $received_balance ),
    'link'           => $pairing_block,
    'signature'      => $signature,
    'work'           => $work
];
```

### Receive

```php
$previous_block   = 'block_id'; // Owner account last block id
$previous_balance = 'balance'; // Owner account raw balance, 16 byte hexadecimal format
$received_balance = 'balance'; // Raw funds received, 16 byte hexadecimal format
$new_balance      = NanoTools::str_dec2hex( gmp_strval( gmp_sum( NanoTools::str_hex2dec( $previous_balance ), NanoTools::str_hex2dec( $received_balance ) ) ) );
$new_balance      = str_repeat( '0', ( 32 - strlen( $new_balance ) ) ) . $new_balance;
$pairing_block    = 'block_id'; // Pairing block's hash (block id sending funds)

$raw_signature[] = NanoTools::preamble;
$raw_signature[] = $public_key; 
$raw_signature[] = $previous_block;
$raw_signature[] = NanoTools::account2public( $representative ); 
$raw_signature[] = $new_balance;
$raw_signature[] = $pairing_block;

$block_id  = NanoTools::hash_array( $raw_signature, 32 ); // Get block id / message to sign
$signature = NanoTools::sign( $private_key, $block_id ); // Sign message
$work      = NanoTools::work( $previous_block, $difficulty ); // Generate work

$block =
[
    'type'           => 'state',
    'account'        => $owner,
    'previous'       => $previous_block,
    'representative' => $representative,
    'balance'        => NanoTools::str_hex2dec( $new_balance ),
    'link'           => $pairing_block,
    'signature'      => $signature,
    'work'           => $work
];
```

### Send

```php
$previous_block   = 'block_id'; // Owner account last block id
$previous_balance = 'balance'; // Owner account raw balance, 16 byte hexadecimal format
$sent_balance     = 'balance'; // Raw funds sent, 16 byte hexadecimal format
$new_balance      = NanoTools::str_dec2hex( gmp_strval( gmp_add( NanoTools::str_hex2dec( $previous_balance ), NanoTools::str_hex2dec( $sent_balance ) ) ) );
$new_balance      = str_repeat( '0', ( 32 - strlen( $new_balance ) ) ) . $new_balance;
$destination      = 'account_id'; // Destination account

$raw_signature[] = NanoTools::preamble;
$raw_signature[] = $public_key; 
$raw_signature[] = $previous_block;
$raw_signature[] = NanoTools::account2public( $representative ); 
$raw_signature[] = $new_balance;
$raw_signature[] = NanoTools::account2public( $destination );

$block_id  = NanoTools::hash_array( $raw_signature, 32 ); // Get block id / message to sign
$signature = NanoTools::sign( $private_key, $block_id ); // Sign message
$work      = NanoTools::work( $previous_block, $difficulty ); // Generate work

$block =
[
    'type'           => 'state',
    'account'        => $owner,
    'previous'       => $previous_block,
    'representative' => $representative,
    'balance'        => NanoTools::str_hex2dec( $new_balance ),
    'link'           => $destination,
    'signature'      => $signature,
    'work'           => $work
];
```

### Change

```php
$previous_block     = 'block_id'; // Owner account last block id
$balance            = 'balance'; // Owner account raw balance, 16 byte hexadecimal format
$new_representative = 'account_id'; // New representative account to delegate weight

$raw_signature[] = NanoTools::preamble;
$raw_signature[] = $public_key; 
$raw_signature[] = $previous_block;
$raw_signature[] = NanoTools::account2public( $new_representative ); 
$raw_signature[] = $balance;
$raw_signature[] = NanoTools::empty32;

$block_id  = NanoTools::hash_array( $raw_signature, 32 ); // Get block id / message to sign
$signature = NanoTools::sign( $private_key, $block_id ); // Sign message
$work      = NanoTools::work( $previous_block, $difficulty ); // Generate work

$block =
[
    'type'           => 'state',
    'account'        => $owner,
    'previous'       => $previous_block,
    'representative' => $new_representative,
    'balance'        => NanoTools::str_hex2dec( $balance ),
    'link'           => NanoTools::empty32,
    'signature'      => $signature,
    'work'           => $work
];
```