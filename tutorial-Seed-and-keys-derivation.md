## Introduction

It is possible to generate seeds and keys following the different derivation methods using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools)

But first let's do a brief summary of the 3 main Nano derivation methods...

### Nano node

It generates a seed from a 32 byte entropy, accounts are derived using BLAKE2 derivation

### Natrium

It generates a seed from a 32 byte entropy, accounts are derived using BLAKE2 derivation

It is possible to save the seed in mnemonic form using BIP39 derivation or hexadecimal form, which also makes it usable in the Nano node

### Ledger / Magnum

It generates a 32 byte entropy, entropy get converted to mnemonic form using BIP39 derivation, mnemonic form get converted to a 64 byte master seed using BIP39/44 derivation, accounts are derived using BIP39/44 derivation

<br/>

## Examples

### Nano node / Natrium: hexadecimal seed and keys

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;

$keys = NanoTools::keys(); // Get random keypair
$seed = $keys[0]; // Get seed (private key is a seed)

$account0 = NanoTools::BLAKE2_seed2keys( $seed, 0, true ); // Get first account private_key, public_key, account_id
```

### Natrium: hexadecimal to mnemonic seed

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;

$seed = 'seed'; // 32 byte hexadecimal

$mnemonic = NanoTools::BIP39_hex2mnem( $seed ); // Get mnemonic seed
```

### Natrium: mnemonic to hexadecimal seed

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;

$mnem = ['word1','word2',...]; // 24 mnemonic words

$seed = NanoTools::BIP39_mnem2hex( $mnem ); // Get hexadecimal seed
```

### Ledger / Magnum: hexadecimal / mnemonic seed and keys

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;

$keys    = NanoTools::keys(); // Get random keypair
$entropy = $keys[0]; // Get 32 byte entropy

$mnem = NanoTools::BIP39_hex2mnem( $entropy ); // Get 24 words
$seed = NanoTools::BIP3944_mnem2seed( $mnem ); // Get master seed using a blank passhprase

$account0 = NanoTools::BIP3944_seed2keys( $seed, 0, true ); // Get first account private_key, public_key, account_id
```