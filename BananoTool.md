Class for node-independent Banano functions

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

## Configuration

```php
require 'path/to/vendor/autoload.php';
```
```php
use MikeRow\BananoPHP\BananoTool;
```

---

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
> convert denominated amount to raw amount
<pre>
Arguments:
(float/string) amount       , required , integer/float
      (string) denomination , required
</pre>
<pre>
Return:
(string) raw amount
</pre>

```php
BananoTool::den2raw('5000', 'BANANO');
```

### raw2den()
> convert raw amount to denominated amount
<pre>
Arguments:
(string) amount       , required , integer
(string) denomination , required
</pre>
<pre>
Return:
(string) denominated amount
</pre>

```php
BananoTool::raw2den('5000000000000000000', 'banoshi');
```

### den2den()
> convert denominated amount from source to target
<pre>
Arguments:
(float/string) amount              , required , integer/float
      (string) denomination source , required
      (string) denomination target , required
</pre>
<pre>
Return:
(string) target denominated amount
</pre>

```php
BananoTool::den2den('5', 'BANANO', 'banoshi');
```

### account2public()
> get public key from account or validate account

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) account        , required
  (bool) get public key , default true
</pre>
<pre>
Return:
if wrong        (bool) false
if ok    (bool/string) true or public key
</pre>

```php
BananoTool::account2public('ban_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw');
```
Get `true` if valid account
```php
BananoTool::account2public('ban_1xzcqzkgd7nww4tqyyxeahbpgqfrp8ep7iiuadieudathfinikh5ifp8mzsw', false);
```

### public2account()
> get account from public key

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) public key , required , hexadecimal
</pre>
<pre>
Return:
(string) account
</pre>

```php
BananoTool::public2account('DE8442318443B0A3F6F5F5AA90F0223ACBC2766EC1382194DD44E000A591A9AE');
```

### private2public()
> get public key from private key
<pre>
Arguments:
(string) private key , required , hexadecimal
</pre>
<pre>
Return:
(string) public key
</pre>

```php
BananoTool::private2public('84F476FDD2A39EEBAD8EA472AF84606D28869B696CD4D099027A5DBC87B598A7');
```

### string2burn()
> get burning account from string

> ⚠️ Funds sent to burning account are not recoverable

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

<pre>
Arguments:
(string) [1-51] string            , required    , z-base-32
(string) [1]    leading character , default '1' , '1'/'3'
(string) [1]    filling character , default '1' , z-base-32
</pre>
<pre>
Return:
(string) burning account
</pre>

```php
BananoTool::string2burn('he11o');
```
Specifying leading character and filling character
```php
BananoTool::string2burn('he11o', '3', 'a');
```

### keys()
> get private key, public key, account

> ℹ️ Blake2b derivation is used (Banano default)

<pre>
Arguments:
(bool) get account , default false
</pre>
<pre>
Return:
[
    (string) private key
    (string) public key
    (string) account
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
(string) seed        , required      , hexadecimal
   (int) index       , default 0
  (bool) get account , default false
</pre>
<pre>
Return:
[
    (string) private key
    (string) public key
    (string) account
]
</pre>

```php
BananoTool::seed2keys('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', 0);
```

Get account

```php
BananoTool::seed2keys('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890', 0, true);
```

### mnem2hex()
> get 16/20/24/28/32 byte hexadecimal string from 12/15/18/21/24 mnemonic words

> ℹ️ BIP39 derivation is used

<pre>
Arguments:
(array) mnemonic words , required , array of string
</pre>
<pre>
Return:
(string) hexadecimal
</pre>

```php
BananoTool::mnem2hex(['fluid','monitor','tragic',...]);
```

### hex2mnem()
> get 12/15/18/21/24 mnemonic words from 16/20/24/28/32 byte hexadecimal string

> ℹ️ BIP39 derivation is used

<pre>
Arguments:
(string) hexadecimal , required
</pre>
<pre>
Return:
(array) mnemonic words
</pre>

```php
BananoTool::hex2mnem('30A2A54EE549EDD616BF93E01FD19788CFA190AB191123E0B090C1CE1D59F890');
```

### mnem2mseed()
> get master seed from mnemonic words

> ℹ️ BIP39/44 derivation is used

<pre>
Arguments:
 (array) mnemonic words , required   , array of strings
(string) passphrase     , default ''
</pre>
<pre>
Return:
(string) master seed
</pre>

```php
BananoTool::mnem2mseed(['fluid','monitor','tragic',...], 'helloworld');
```

### mseed2keys()
> get private key, public key, account from master seed

> ℹ️ BIP39/44 derivation is used

<pre>
Arguments:
(string) master seed , required      , hexadecimal
   (int) index       , default 0
  (bool) get account , default false
</pre>
<pre>
Return:
[
    (string) private key
    (string) public key
    (string) account
]
</pre>

```php
BananoTool::mseed2keys('8378D5EBE4EA73920CDDFE08FA6988533D2ED7380728F90DF1C386129B2E8CB5DA087B3A54CED9174C3B1555076AFFCD698E813711C0C41D12E4BA1BA92EE447', 0);
```

Get account

```php
BananoTool::mseed2keys('8378D5EBE4EA73920CDDFE08FA6988533D2ED7380728F90DF1C386129B2E8CB5DA087B3A54CED9174C3B1555076AFFCD698E813711C0C41D12E4BA1BA92EE447', 0, true);
```

### hashHexs()
> hash array of hexadecimal string using Blake2b
<pre>
Arguments:
(array) array , required , array of hexadecimal strings
</pre>
<pre>
Return:
(string) hash
</pre>

```php
BananoTool::hashHexs(['A2F85C','9E5CCD','BC8C7A',...]);
```

### sign()
> sign message
<pre>
Arguments:
(string) message     , required , hexadecimal
(string) private key , required , hexadecimal
</pre>
<pre>
Return:
(string) signature
</pre>

```php
BananoTool::sign('36E778DEDF4094AD9424C28F3198150328FD33B9A08BEA88C177A11B898E156B', '0F83D2E2B768F59238783FCEA893B39105D6E0E944523B3E6B73757D7A29970C');
```

### validSign()
> validate signature
<pre>
Arguments:
(string) message   , required , hexadecimal
(string) signature , required , hexadecimal
(string) account   , required
</pre>
<pre>
Return:
if wrong (bool)   false
if ok    (string) message
</pre>

```php
BananoTool::validSign('36E778DEDF4094AD9424C28F3198150328FD33B9A08BEA88C177A11B898E156B', 'DBC3C967C01AC502FDC135EA42DDEB3072C94A0B7B0E0DA1DA5C6A73C8495F1802D643CBA5E8C97001E7FA5D3BEE267E2AC2C2754B262134F6135DDA229C3A00', 'ban_3pgkm4fcxt3ks1m5kapfuuzjjqi16a791y1dgbsbqhr5ojo4j5qokp1pczg1');
```

### mult2diff()
> get difficulty from multiplier
<pre>
Arguments:
(string) difficulty , required , hexadecimal
 (float) multiplier , required
</pre>
<pre>
Return:
(string) multiplied difficulty
</pre>

```php
BananoTool::mult2diff('ffffffc000000000', 0.125);
```


### diff2mult()
> get multiplier from difficulties
<pre>
Arguments:
(string) base difficulty , required , hexadecimal
(string) difficulty      , required , hexadecimal
</pre>
<pre>
Return:
(float) multiplier
</pre>

```php
BananoTool::diff2mult('ffffffc000000000', 'fffffe0000000000');
```

### work()
> generate work

> ℹ️ Install [strawbrary/php-blake2](https://github.com/strawbrary/php-blake2) for higher performances

> ℹ️ Use one of these tools for best performances (recommended)
> - [nanocurrency/nano-work-server](https://github.com/nanocurrency/nano-work-server)
> - [nanocurrency/nano-pow-server](https://github.com/nanocurrency/nano-pow-server)

<pre>
Arguments:
(string) hash       , required , hexadecimal
(string) difficulty , required , hexadecimal
</pre>
<pre>
Return:
(string) work
</pre>

```php
BananoTool::work('A36B0B8CC84253E57C90E959755816EA51F00FA3497B8D2C665551FAECFBD0D0', 'ffffffc000000000');
```

### validWork()
> validate work
<pre>
Arguments:
(string) hash       , required , hexadecimal
(string) difficulty , required , hexadecimal
(string) work       , required , hexadecimal
</pre>
<pre>
Return:
if wrong (bool) false
if ok    (bool) true
</pre>

```php
BananoTool::validWork('584AD2078048C96373547627197ADCE066FB9F32722037A85C5D118649B21BB7', 'ffffffc000000000', '0c388975d5ea4495');
```

---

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