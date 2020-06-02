## Introduction

It is possible to generate seeds and keys following the different derivation methods using [NanoTools](https://github.com/mikerow/php4nano/wiki/lib-NanoTools)

But first let's do a brief summary of the 3 main Nano derivation methods...

### Nano node

It generates a seed from a 32 byte entropy, accounts are obtained using BLAKE2 derivation

### Natrium

It generates a seed from a 32 byte entropy, accounts are obtained using BLAKE2 derivation

It is possible to save the seed in mnemonic form using BIP39 derivation or hexadecimal form, which also makes it usable in the Nano node

### Ledger / Magnum

It generates a 16-32 byte entropy, entropy get converted to mnemonic words using BIP39 derivation, mnemonic words get converted to a 64 byte master seed using BIP39/44 derivation, accounts are obtained using BIP39/44 derivation

<br/>

## Examples

### Nano node / Natrium: hexadecimal seed and keys

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\NanoTools as NanoTools;

// Get random keypair
$keys = NanoTools::keys();
// Get seed, private_key can be used as seed
$seed = $keys[0]; 

// Get first account private_key, public_key, account
$account0 = NanoTools::seed2keys($seed, 0, true); 
```

### Natrium: hexadecimal to mnemonic seed

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\NanoTools as NanoTools;

// Hexadecimal string
$hex = '';

// Get mnemonic words
$mnemonic = NanoTools::hex2mnem($hex); 
```

### Natrium: mnemonic to hexadecimal seed

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\NanoTools as NanoTools;

// Mnemonic words
$mnem = [];

// Get hexadecimal string
$seed = NanoTools::mnem2hex($mnem); 
```

### Ledger / Magnum: seed and keys

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\NanoTools as NanoTools;

// Get random keypair
$keys    = NanoTools::keys();
// Get 16-32 byte entropy
// To get 16 byte, substr() the first 32 hexadecimal characters
$entropy = $keys[0];

// Get mnemonic words
$mnem = NanoTools::hex2mnem($entropy); 
// Get master seed using a blank passhprase
$seed = NanoTools::mnem2mseed($mnem, '');

// Get first account private_key, public_key, account
$account0 = NanoTools::mseed2keys( $seed, 0, true );
```