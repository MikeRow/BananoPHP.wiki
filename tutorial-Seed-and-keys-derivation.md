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

### Get keys from 32 byte seed

```php
require_once 'path/to/php4nano/lib/NanoTools.php';

use php4nano\lib\NanoTools\NanoTools as NanoTools;
```

