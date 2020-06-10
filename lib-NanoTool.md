Class for performing node-independent Nano functions

<br/>

## Index

[**Configuration**](#configuration)

[**Usage**](#usage)

- [RAWS](#RAWS)
- [PREAMBLE](#PREAMBLE)
- [EMPTY32](#EMPTY32)
- [HARDENED](#HARDENED)
- [arr2bin()](#arr2bin)
- [bin2arr()](#bin2arr)
- [den2raw()](#den2raw)
- [raw2den()](#raw2den)
- [den2den()](#den2den)
- [account2public()](#account2public)
- [public2account()](#public2account)
- [private2public()](#private2public)
- [keys()](#keys)
- [seed2keys()](#seed2keys)
- [mnem2hex()](#mnem2hex)
- [hex2mnem()](#hex2mnem)
- [mnem2mseed()](#mnem2mseed)
- [mseed2keys()](#mseed2keys)
- [getBlockId()](#getBlockId)
- [signMsg()](#signMsg)
- [validSign()](#validSign)
- [multDiff()](#multDiff)
- [getWork()](#getWork)
- [validWork()](#validWork)

[**Examples**](#examples)

- [Nano/Natrium: hexadecimal seed to accounts](#nanonatrium-hexadecimal-seed-to-accounts)
- [Nano/Natrium seed: hexadecimal to mnemonic](#nanonatrium-seed-hexadecimal-to-mnemonic)
- [Nano/Natrium seed: mnemonic to hexadecimal](#nanonatrium-seed-mnemonic-to-hexadecimal)
- [Ledger/Magnum: mnemonic seed to accounts](#ledgermagnum-mnemonic-seed-to-accounts)

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```
```php
use php4nano\NanoTool as NanoTool;
```

<br/>

## Usage

### RAWS
> Array containing raw value for each denomination
<pre>
Return:
[
    'unano' =>                '1000000000000000000'
    'mnano' =>             '1000000000000000000000'
    'nano'  =>          '1000000000000000000000000'
    'knano' =>       '1000000000000000000000000000'
    'Mnano' =>    '1000000000000000000000000000000'
    'NANO'  =>    '1000000000000000000000000000000'
    'Gnano' => '1000000000000000000000000000000000'
];
</pre>

```php
NanoTool::RAWS;
```

### PREAMBLE
> String representing 32 byte 0x06
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000006'
</pre>

```php
NanoTool::PREAMBLE;
```

### EMPTY32
> String representing 32 byte 0x00
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000000'
</pre>

```php
NanoTool::EMPTY32;
```

### HARDENED
> Integer representing 0x80000000
<pre>
Return:
0x80000000
</pre>

```php
NanoTool::HARDENED;
```

### arr2bin()
> convert integer array to binary string
<pre>
Arguments:
(int_array) $int_array
</pre>
<pre>
Return:
(bin_string) bin string
</pre>
```php
NanoTool::arr2bin($int_array);
```

### bin2arr()
> convert binary string to integer array
<pre>
Arguments:
(bin_string) $bin_string
</pre>
<pre>
Return:
(int_array) int array
</pre>
```php
NanoTool::bin2arr($bin_string);
```

### den2raw()
> convert denomination amount to raw amount
<pre>
Arguments:
(float/string) $denomination_amount
(string)       $denomination
</pre>
<pre>
Return:
(string) raw amount
</pre>

```php
NanoTool::den2raw($denomination_amount, $denomination);
```

### raw2den()
> convert raw amount to denomination amount
<pre>
Arguments:
(string) $raw_amount
(string) $denomination
</pre>
<pre>
Return:
(string) denomination amount
</pre>

```php
NanoTool::raw2den($raw_amount, $denomination);
```

### den2den()
> convert denomination amount from source to target
<pre>
Arguments:
(float/string) $denomination_source_amount
(string)       $denomination_source
(string)       $denomination_target
</pre>
<pre>
Return:
(string) denomination_target amount
</pre>

```php
NanoTool::den2den($denomination_source_amount, $denomination_source, $denomination_taget);
```

### account2public()
> get public_key from account / validate account

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) $account
(bool)   $get_public_key , default true
</pre>
<pre>
Return:
(bool/hex_string) false if invalid account / public_key or true if valid
</pre>

```php
NanoTool::account2public($account_id);
```
Get `true` if valid `account`
```php
NanoTool::account2public($account_id, false);
```

### public2account()
> get account from public_key

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(hex_string) $public_key
</pre>
<pre>
Return:
(string) account
</pre>

```php
NanoTool::public2account($public_key);
```

### private2public()
> get public_key from private_key
<pre>
Arguments:
(hex_string) $private_key
</pre>
<pre>
Return:
(hex_string) public_key
</pre>

```php
NanoTool::private2public($private_key);
```

### keys()
> get private_key, public_key, account / get seed (private_key)
<pre>
Arguments:
(bool) $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private_key
    (hex_string) public_key
    (string)     account
]
</pre>

```php
NanoTool::keys();
```

Get `account`

```php
NanoTool::keys(true);
```

### seed2keys()
> get private_key, public_key, account from seed using BLAKE2 derivation (Nano one)
<pre>
Arguments:
(hex_string) $seed
(int)        $index       , default 0
(bool)       $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private_key
    (hex_string) public_key
    (string)     account_id
]
</pre>

```php
NanoTool::seed2keys($seed, $index);
```

Get `account`

```php
NanoTool::seed2keys($seed, $index, true);
```

### mnem2hex()
> get 16/32 byte hexadecimal string from 12/24 mnemonic words
<pre>
Arguments:
(array) $mnemonic
</pre>
<pre>
Return:
(hex_string) hexadecimal
</pre>

```php
NanoTool::mnem2hex($mnemonic);
```

### hex2mnem()
> get 12/24 mnemonic words from 16/32 byte hexadecimal string
<pre>
Arguments:
(hex_string) $hexadecimal
</pre>
<pre>
Return:
(array) mnemonic words
</pre>

```php
NanoTool::hex2mnem($hexadecimal);
```

### mnem2mseed()
> get master seed from mnemonic words
<pre>
Arguments:
(array)  $mnemonic
(string) $passphrase , default ''
</pre>
<pre>
Return:
(hex_string) master seed
</pre>

```php
NanoTool::mnem2mseed($mnemonic, $passphrase);
```

### mseed2keys()
> get private_key, public_key, account from master seed
<pre>
Arguments:
(hex_string) $master_seed
(int)        $index       , default 0
(bool)       $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private_key
    (hex_string) public_key
    (string)     account
]
</pre>

```php
NanoTool::mseed2keys($master_seed, $index);
```

Get `account`

```php
NanoTool::mseed2keys($seed, $index, true);
```

### getBlockId()
> get block ID
<pre>
Arguments:
(hex_array) $hex_array
</pre>
<pre>
Return:
(hex_string) block ID
</pre>

```php
NanoTool::getBlockId($hex_array);
```

### signMsg()
> sign message
<pre>
Arguments:
(hex_string) $private_key
(hex_string) $message
</pre>
<pre>
Return:
(hex_string) signature
</pre>

```php
NanoTool::signMsg($private_key, $message);
```

### validSign()
> validate signature
<pre>
Arguments:
(hex_string) $hash
(hex_string) $signature
(string)     $account
</pre>
<pre>
Return:
(bool/string) false if invalid signature / $hash if valid
</pre>

```php
NanoTool::validSign($hash, $signature, $account_id);
```

### multDiff()
> get difficulty multiplied by multiplier
<pre>
Arguments:
(hex_string) $difficulty
(float)      $multiplier
</pre>
<pre>
Return:
(hex_string) multiplied difficulty
</pre>

```php
NanoTool::multDiff($difficulty, $multiplier);
```

### getWork()
> generate work

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

> ℹ️ Use one of these tools for best performances (recommended)
> - [nanocurrency/nano-work-server](https://github.com/nanocurrency/nano-work-server)
> - [nanocurrency/nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

<pre>
Arguments:
(hex_string) $hash
(hex_string) $difficulty
</pre>
<pre>
Return:
(hex_string) work
</pre>

```php
NanoTool::getWork($hash, $difficulty);
```

### validWork()
> validate work
<pre>
Arguments:
(hex_string) $hash
(hex_string) $work
(hex_string) $difficulty
</pre>
<pre>
Return:
(bool) false if invalid work / true if valid
</pre>

```php
NanoTool::validWork($hash, $work, $difficulty);
```

<br/>

## Examples

### Nano/Natrium: hexadecimal seed to accounts

```php
// Hexadecimal seed
$hex = '59B1E39BB400D59B9EFD1C263DE634448751D0CAB90665E6894EB391CE158853';

// Get the first private_key, public_key, account
$account_0 = NanoTool::seed2keys($hex, 0, true);

// Get the second private_key, public_key, account
$account_1 = NanoTool::seed2keys($hex, 1, true); 
```

### Nano/Natrium seed: hexadecimal to mnemonic

```php
// Hexadecimal seed
$hex = '59B1E39BB400D59B9EFD1C263DE634448751D0CAB90665E6894EB391CE158853';

// Get mnemonic seed
$mnem = NanoTool::hex2mnem($hex); 
```

### Nano/Natrium seed: mnemonic to hexadecimal

```php
// Mnemonic seed
$mnem = [
    'fluid',
    'monitor',
    'tragic',
    'gym',
    'ask',
    'soccer',
    'know',
    'phone',
    'change',
    'upset',
    'minimum',
    'math',
    'insect',
    'trick',
    'cliff',
    'camp',
    'grass',
    'crowd',
    'father',
    'grunt',
    'brother',
    'approve',
    'candy',
    'glass'
];

// Get hexadecimal seed
$hex = NanoTool::mnem2hex($mnem); 
```

### Ledger/Magnum: mnemonic seed to accounts

```php
// Mnemonic seed
$mnem = [
    'fluid',
    'monitor',
    'tragic',
    'gym',
    'ask',
    'soccer',
    'know',
    'phone',
    'change',
    'upset',
    'minimum',
    'math',
    'insect',
    'trick',
    'cliff',
    'camp',
    'grass',
    'crowd',
    'father',
    'grunt',
    'brother',
    'approve',
    'candy',
    'glass'
];

// Get master seed using a blank passhprase
$mseed = NanoTool::mnem2mseed($mnem, '');

// Get the first private_key, public_key, account
$account_0 = NanoTool::mseed2keys($mseed, 0, true);

// Get the second private_key, public_key, account
$account_1 = NanoTool::mseed2keys($mseed, 1, true);
```