Class for performing node-independent Nano functions

<br/>

## Index

[**Data type**](#data-type)

- [denomination](#denomination)

[**Configuration**](#configuration)

[**Usage**](#usage)

- [RAWS](#RAWS)
- [PREAMBLE](#PREAMBLE)
- [EMPTY32](#EMPTY32)
- [HARDENED](#HARDENED)
- [hex2dec()](#hex2dec)
- [dec2hex()](#dec2hex)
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
- [mnem2mseed()](mnem2mseed)
- [mseed2keys()](#mseed2keys)
- [getBlockId()](#getBlockId)
- [signMsg()](#signMsg)
- [validSign()](#validSign)
- [multDiff()](#multDiff)
- [getWork()](#getWork)
- [validWork()](#validWork)

<br/>

## Data type

### denomination

<pre>
'unano' / 'mnano' / 'nano' / 'knano' / 'Mnano' / 'NANO' / 'Gnano'
</pre>

<br/>

## Configuration

Include NanoTools.php

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
```
```php
use php4nano\NanoTools as NanoTools;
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
NanoTools::RAWS;
```

### PREAMBLE
> String representing 32 byte 0x06
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000006'
</pre>

```php
NanoTools::PREAMBLE;
```

### EMPTY32
> String representing 32 byte 0x00
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000000'
</pre>

```php
NanoTools::EMPTY32;
```

### HARDENED
> Integer representing 0x80000000
<pre>
Return:
0x80000000
</pre>

```php
NanoTools::HARDENED;
```

### hex2dec()
> convert hexadecimal string to decimal string, necessary for integers > PHP_INT_MAX
<pre>
Arguments:
(hex_string) $hex_string
</pre>
<pre>
Return:
(dec_string) dec_string
</pre>
```php
NanoTools::hex2dec($hex_string);
```

### dec2hex()
> convert decimal string to hexadecimal string, necessary for integers > PHP_INT_MAX
<pre>
Arguments:
(dec_string) $dec_string
</pre>
<pre>
Return:
(hex_string) hex_string
</pre>
```php
NanoTools::dec2hex($dec_string);
```

### arr2bin()
> convert integer array to binary string
<pre>
Arguments:
$int_array =
[
    0-255
    ...
]
</pre>
<pre>
Return:
(bin_string) bin_string
</pre>
```php
NanoTools::arr2bin($int_array);
```

### bin2arr()
> convert binary string to integer array
<pre>
Arguments:
(bin_string) $bin_string
</pre>
<pre>
Return:
[
    0-255
    ...
]
</pre>
```php
NanoTools::bin2arr($bin_string);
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
(string) raw_amount
</pre>

```php
NanoTools::den2raw($denomination_amount, $denomination);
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
(string) denomination_amount
</pre>

```php
NanoTools::raw2den($raw_amount, $denomination);
```

### den2den()
> convert amount from a denomination to another
<pre>
Arguments:
(float/string) $denomination_amount
(string)       $denomination_from
(string)       $denomination_to
</pre>
<pre>
Return:
(string) denomination_amount
</pre>

```php
NanoTools::den2den($denomination_amount, $denomination_from, $denomination_to);
```

### account2public()
> get public_key from account / validate account

> ℹ️ Install [php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) $account
(bool)   $get_public_key , default true
</pre>
<pre>
Return:
(bool/hex_string) false if invalid account_id / public_key or true if valid
</pre>

```php
NanoTools::account2public($account_id);
```
Get `true` if valid `account_id`
```php
NanoTools::account2public($account_id, false);
```

### public2account()
> get account_id from public_key

| ℹ️ Install [php-blake2](https://github.com/strawbrary/php-blake2) for higher performances |
|---|
<pre>
Arguments:
(hex_string) public_key
</pre>
<pre>
Return:
(string) account_id
</pre>

```php
NanoTools::public2account( 'public_key' );
```

### private2public()
> get public_key from private_key
<pre>
Arguments:
(hex_string) private_key
</pre>
<pre>
Return:
(hex_string) public_key
</pre>

```php
NanoTools::private2public( 'private_key' );
```

### keys()
> get private_key, public_key, account_id / get seed (private_key)
<pre>
Arguments:
(bool) get_account_id , default false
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
NanoTools::keys();
```

Get `account_id`

```php
NanoTools::keys( true );
```

### BLAKE2_seed2keys()
> get private_key, public_key, account_id from seed using BLAKE2 derivation (nano_node)
<pre>
Arguments:
(hex_string) seed
(int)        index          , default 0
(bool)       get_account_id , default false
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
NanoTools::BLAKE2_seed2keys( 'seed', index );
```

Get `account_id`

```php
NanoTools::BLAKE2_seed2keys( 'seed', index, true );
```

### BIP39_mnem2hex()
> get hexadecimal from mnemonic words using BIP39 derivation
<pre>
Arguments:
(array) 24 mnemonic words
</pre>
<pre>
Return:
(hex_string) seed
</pre>

```php
NanoTools::BIP39_mnem2hex( [words] );
```

### BIP39_hex2mnem()
> get mnemonic words from hexadecimal using BIP39 derivation
<pre>
Arguments:
(hex_string) seed
</pre>
<pre>
Return:
(array) 24 mnemonic words
</pre>

```php
NanoTools::BIP39_hex2mnem( 'seed' );
```

### BIP3944_mnem2seed()
> get master seed from mnemonic words using BIP39/44 derivation
<pre>
Arguments:
(array)  24 mnemonic words
(string) passphrase        , default ''
</pre>
<pre>
Return:
(hex_string) seed
</pre>

```php
NanoTools::BIP3944_mnem2seed( 'seed', 'passphrase' );
```

### BIP3944_seed2keys()
> get private_key, public_key, account_id from master seed using BIP39/44 derivation
<pre>
Arguments:
(hex_string) seed
(int)        index          , default 0
(bool)       get_account_id , default false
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
NanoTools::BIP3944_seed2keys( 'seed', index );
```

Get `account_id`

```php
NanoTools::BIP3944_seed2keys( 'seed', index, true );
```

### block_id()
> get block_id (hash)
<pre>
Arguments:
[
    (hex_string) preamble
    (hex_string) owner public_key
    (hex_string) previous block_id
    (hex_string) representative public_key
    (hex_string) balance
    (hex_string) link
]
</pre>
<pre>
Return:
(hex_string) block_id
</pre>

```php
NanoTools::block_id( ['preamble','public_key','block_id','public_key','balance','link'] );
```

### sign()
> sign block_id (hash)
<pre>
Arguments:
(hex_string) private_key
(hex_string) block_id
</pre>
<pre>
Return:
(hex_string) signature
</pre>

```php
NanoTools::sign( 'private_key', 'block_id' );
```

### sign_validate()
> validate signature
<pre>
Arguments:
(hex_string) block_id
(hex_string) signature
(string)     account_id
</pre>
<pre>
Return:
(bool/string) false if invalid signature / proof if valid
</pre>

```php
NanoTools::sign_validate( 'block_id', 'signature', 'account_id' );
```

### difficulty_multiply()
> get difficulty multiplied by multiplier
<pre>
Arguments:
(hex_string) difficulty
(float)      multiplier
</pre>
<pre>
Return:
(hex_string) multiplied difficulty
</pre>

```php
NanoTools::difficulty_multiply( 'difficulty', multiplier );
```

### work()
> generate work

| ℹ️ Install [php-blake2](https://github.com/strawbrary/php-blake2) for higher performances |
|---|

| ⚠️ Use [nano-work-server](https://github.com/nanocurrency/nano-work-server) or [nano-pow-server](https://github.com/nanocurrency/nano-pow-server) for best performances |
|---|
<pre>
Arguments:
(hex_string) hash
(hex_string) difficulty
</pre>
<pre>
Return:
(hex_string) work
</pre>

```php
NanoTools::work( 'hash', 'difficulty' );
```

### work_validate()
> validate work
<pre>
Arguments:
(hex_string) hash
(hex_string) work
(hex_string) difficulty
</pre>
<pre>
Return:
(bool) false if invalid work / true if valid
</pre>

```php
NanoTools::work_validate( 'hash', 'work', 'difficulty' );
```