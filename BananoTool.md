Class for node-independent Banano functions

<br/>

## Index

[**Configuration**](#configuration)

[**Usage**](#usage)

- [RAWS](#RAWS)
- [PREAMBLE_HEX](#PREAMBLE_HEX)
- [EMPTY32_HEX](#EMPTY32_HEX)
- [HARDENED](#HARDENED)

<!-- -->

- [den2raw()](#den2raw)
- [raw2den()](#raw2den)
- [den2den()](#den2den)
- [string2burn()](#string2burn)

<!-- -->

- [account2public()](#account2public)
- [public2account()](#public2account)
- [private2public()](#private2public)

<!-- -->

- [keys()](#keys)
- [seed2keys()](#seed2keys)
- [mnem2hex()](#mnem2hex)
- [hex2mnem()](#hex2mnem)
- [mnem2mseed()](#mnem2mseed)
- [mseed2keys()](#mseed2keys)

<!-- -->

- [hashHexs()](#hashHexs)

<!-- -->

- [sign()](#sign)
- [validSign()](#validSign)

<!-- -->

- [mult2diff()](#mult2diff)
- [diff2mult()](#diff2mult)
- [work()](#work)
- [validWork()](#validWork)

[**Examples**](#examples)

- [Banano/Kalium: hexadecimal seed to accounts](#bananokalium-hexadecimal-seed-to-accounts)
- [Banano/Kalium seed: hexadecimal to mnemonic](#bananokalium-seed-hexadecimal-to-mnemonic)
- [Banano/Kalium seed: mnemonic to hexadecimal](#bananokalium-seed-mnemonic-to-hexadecimal)
- [Ledger/Magnum: mnemonic seed to accounts](#ledgermagnum-mnemonic-seed-to-accounts)

---

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```
```php
use MikeRow\Bandano\BananoTool;
```

<br/>

## Usage

### RAWS
> array containing raw value for each denomination
<pre>
Return:
[
    'banoshi' =>    '1000000000000000000000000000000'
    'BANANO'  =>  '100000000000000000000000000000000'
];
</pre>

```php
BananoTool::RAWS;
```

### PREAMBLE_HEX
> hexadecimal string representing 32 byte 0x06
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000006'
</pre>

```php
BananoTool::PREAMBLE_HEX;
```

### EMPTY32_HEX
> hexadecimal string representing 32 byte 0x00
<pre>
Return:
'0000000000000000000000000000000000000000000000000000000000000000'
</pre>

```php
BananoTool::EMPTY32_HEX;
```

### HARDENED
> integer representing 0x80000000
<pre>
Return:
0x80000000
</pre>

```php
BananoTool::HARDENED;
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
BananoTool::den2raw($denomination_amount, $denomination);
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
BananoTool::raw2den($raw_amount, $denomination);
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
(string) target denomination amount
</pre>

```php
BananoTool::den2den($denomination_source_amount, $denomination_source, $denomination_target);
```

### account2public()
> get public key from account / validate account

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) $account
(bool)   $get_public_key , default true
</pre>
<pre>
Return:
if wrong (bool)            false
if ok    (bool/hex_string) true / public key
</pre>

```php
BananoTool::account2public($account);
```
Get `true` if valid account
```php
BananoTool::account2public($account, false);
```

### public2account()
> get account from public key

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
BananoTool::public2account($public_key);
```

### private2public()
> get public key from private key
<pre>
Arguments:
(hex_string) $private_key
</pre>
<pre>
Return:
(hex_string) public key
</pre>

```php
BananoTool::private2public($private_key);
```

### string2burn()
> get burning account from string

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) $string                     (max lenght 51, only lowercase alphanumeric allowed, except '0'|'2'|'l'|'v')
(string) $leading_char , default '1' (max lenght 1, only '1'|'3' allowed)
(string) $filling_char , default '1' (max lenght 1, only lowercase alphanumeric allowed, except '0'|'2'|'l'|'v')
</pre>
<pre>
Return:
(string) burning account
</pre>

```php
BananoTool::string2burn($string);
```
Custom leading character
```php
BananoTool::string2burn($string, '3');
```
Custom leading characted and filling character
```php
BananoTool::string2burn($string, '3', '9');
```

### keys()
> get private key, public key, account / get seed (private key)

> ℹ️ Blake2b derivation is used (Banano default)

<pre>
Arguments:
(bool) $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private key
    (hex_string) public key
    (string)     account
]
</pre>

```php
BananoTool::keys();
```

Get account

```php
BananoTool::keys(true);
```

### seed2keys()
> get private key, public key, account from seed

> ℹ️ Blake2b derivation is used (Nano default)

<pre>
Arguments:
(hex_string) $seed
(int)        $index       , default 0
(bool)       $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private key
    (hex_string) public key
    (string)     account
]
</pre>

```php
BananoTool::seed2keys($seed, $index);
```

Get account

```php
BananoTool::seed2keys($seed, $index, true);
```

### mnem2hex()
> get 16/20/24/28/32 byte hexadecimal string from 12/15/18/21/24 mnemonic words

> ℹ️ BIP39 derivation is used

<pre>
Arguments:
(array) $mnemonic
</pre>
<pre>
Return:
(hex_string) hexadecimal
</pre>

```php
BananoTool::mnem2hex($mnemonic);
```

### hex2mnem()
> get 12/15/18/21/24 mnemonic words from 16/20/24/28/32 byte hexadecimal string

> ℹ️ BIP39 derivation is used

<pre>
Arguments:
(hex_string) $hexadecimal
</pre>
<pre>
Return:
(array) mnemonic words
</pre>

```php
BananoTool::hex2mnem($hexadecimal);
```

### mnem2mseed()
> get master seed from mnemonic words

> ℹ️ BIP39/44 derivation is used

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
BananoTool::mnem2mseed($mnemonic, $passphrase);
```

### mseed2keys()
> get private key, public key, account from master seed

> ℹ️ BIP39/44 derivation is used

<pre>
Arguments:
(hex_string) $master_seed
(int)        $index       , default 0
(bool)       $get_account , default false
</pre>
<pre>
Return:
[
    (hex_string) private key
    (hex_string) public key
    (string)     account
]
</pre>

```php
BananoTool::mseed2keys($master_seed, $index);
```

Get account

```php
BananoTool::mseed2keys($master_seed, $index, true);
```

### hashHexs()
> hash array of hexadecimals using Blake2b
<pre>
Arguments:
(hex_array) $hex_array
</pre>
<pre>
Return:
(hex_string) hash
</pre>

```php
BananoTool::hashHexs($hex_array);
```

### sign()
> sign message
<pre>
Arguments:
(hex_string) $message
(hex_string) $private_key
</pre>
<pre>
Return:
(hex_string) signature
</pre>

```php
BananoTool::sign($message, $private_key);
```

### validSign()
> validate signature
<pre>
Arguments:
(hex_string) $message
(hex_string) $signature
(string)     $account
</pre>
<pre>
Return:
if wrong (bool)   false
if ok    (string) $message
</pre>

```php
BananoTool::validSign($message, $signature, $account);
```

### mult2diff()
> get difficulty from multiplier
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
BananoTool::mult2diff($difficulty, $multiplier);
```


### diff2mult()
> get multiplier from difficulties
<pre>
Arguments:
(hex_string) $base_difficulty
(hex_string) $difficulty
</pre>
<pre>
Return:
(float) multiplier
</pre>

```php
BananoTool::diff2mult($base_difficulty, $difficulty);
```

### work()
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
BananoTool::work($hash, $difficulty);
```

### validWork()
> validate work
<pre>
Arguments:
(hex_string) $hash
(hex_string) $difficulty
(hex_string) $work
</pre>
<pre>
Return:
if wrong (bool) false
if ok    (bool) true
</pre>

```php
BananoTool::validWork($hash, $difficulty, $work);
```

<br/>

## Examples

#### Banano/Kalium: hexadecimal seed to accounts

```php
// Hexadecimal seed
$hex = '59B1E39BB400D59B9EFD1C263DE634448751D0CAB90665E6894EB391CE158853';

// Get first private key, public key, account
$account0 = BananoTool::seed2keys($hex, 0, true);

// Get second private key, public key, account
$account1 = BananoTool::seed2keys($hex, 1, true); 
```

#### Banano/Kalium seed: hexadecimal to mnemonic

```php
// Hexadecimal seed
$hex = '59B1E39BB400D59B9EFD1C263DE634448751D0CAB90665E6894EB391CE158853';

// Get mnemonic seed
$mnem = BananoTool::hex2mnem($hex); 
```

#### Banano/Kalium seed: mnemonic to hexadecimal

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
$hex = BananoTool::mnem2hex($mnem); 
```

#### Ledger/Magnum: mnemonic seed to accounts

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
$mseed = BananoTool::mnem2mseed($mnem, '');

// Get first private key, public key, account
$account0 = BananoTool::mseed2keys($mseed, 0, true);

// Get second private key, public key, account
$account1 = BananoTool::mseed2keys($mseed, 1, true);
```