## Introduction

It is possible to generate seeds and keys following the different derivation methods using [NanoTool](https://github.com/mikerow/php4nano/wiki/lib-NanoTool)

But first let's do a brief summary of the 3 main Nano derivation methods...

### Nano node

It generates a seed from a 32 byte entropy, accounts are obtained using BLAKE2 derivation

### Natrium

It generates a seed from a 32 byte entropy, accounts are obtained using BLAKE2 derivation

It is possible to save the seed in mnemonic form using BIP39 derivation or hexadecimal form, which also makes it usable in the Nano node

### Ledger / Magnum

It generates a 16-32 byte entropy, entropy get converted to mnemonic words, mnemonic words get converted to a 64 byte master seed, accounts are obtained using BIP39/44 derivation

<br/>

## Examples

### Nano node / Natrium: hexadecimal seed and keys

```php
require 'path/to/vendor/autoload.php';

use php4nano\NanoTool as NanoTool;

// Get random keypair
$keys = NanoTool::keys();

// Get seed, private_key can be used as seed
$seed = $keys[0]; 

// Get the first private_key, public_key, account
$account0 = NanoTool::seed2keys($seed, 0, true); 
```

### Natrium: hexadecimal to mnemonic seed

```php
require 'path/to/vendor/autoload.php';

use php4nano\NanoTool as NanoTool;

// Hexadecimal string
$hex = '';

// Get mnemonic words
$mnem = NanoTool::hex2mnem($hex); 
```

### Natrium: mnemonic to hexadecimal seed

```php
require 'path/to/vendor/autoload.php';

use php4nano\NanoTool as NanoTool;

// Mnemonic words
$mnem = [];

// Get hexadecimal string
$hex = NanoTool::mnem2hex($mnem); 
```

### Ledger / Magnum: seed and keys

```php
require 'path/to/vendor/autoload.php';

use php4nano\NanoTool as NanoTool;

// Get random keypair
$keys = NanoTool::keys();

// Get 16-32 byte entropy
// To get 16 byte, substr() the first 32 hexadecimal characters
$entropy = $keys[0];

// Get mnemonic words
$mnem = NanoTool::hex2mnem($entropy); 

// Get master seed using a blank passhprase
$mseed = NanoTool::mnem2mseed($mnem, '');

// Get the first private_key, public_key, account
$account0 = NanoTool::mseed2keys( $mseed, 0, true );
```