## Introduction

It is possible to generate seeds and keys following the different derivation methods using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools)

But first let's do a brief summary of the 3 main Nano derivation methods...

### Nano node

It generates a seed from a 32 byte entropy, accounts are derived using BLAKE2 derivation

### Natrium

It generates a seed from a 32 byte entropy, accounts are derived using BLAKE2 derivation

It is possible to save the seed in mnemonic form using BIP39 derivation or hexadecimal form, which also makes it usable in the Nano node

### Ledger / Magnum

It generates a 32 byte entropy, entropy get converted to mnemonic form using BIP39 derivation, mnemonic form get converted to a 64 byte master seed using BIP39/44 derivation

<br/>

## Examples

### Nano node / Natrium: hexadecimal seed and keys

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;

$keys = NanoTools::keys(); // Get random key-pair
$seed = $keys[0]; // Get seed (private key can be used as seed)

$account0 = NanoTools::BLAKE2_seed2keys( $seed, 0, true ); // Get first account private_key, public_key, account_id
```

### Natrium: hexadecimal seed to mnemonic seed

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;

$seed = 'seed';

$mnemonic = NanoTools::BIP39_seed2mnem( $seed ); // Get mnemonic form seed
```

### Ledger / Magnum: hexadecimal / mnemonic seed and keys

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;


```