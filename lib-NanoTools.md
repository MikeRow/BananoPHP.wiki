## Configuration

Include NanoTools.php

```php
require_once 'path/to/php4nano/lib/NanoTools.php';
```
```php
use php4nano\lib\NanoTools\NanoTools as NanoTools;
```

<br/>

## Usage

<pre>
Accepted denominations:
unano, mnano, nano, knano, Mnano, NANO, Gnano
</pre>

<br/>

### raw4
> Array containing raw value for each denomination
<pre>
Return:
(string) raw value
</pre>

```php
NanoTools::raw4['denomination'];
```

### preamble
> String containing the block preamble for state blocks
<pre>
Return:
(hex_string) block preamble
</pre>

```php
NanoTools::preamble;
```

### empty32
> String containing 64 zeros
<pre>
Return:
(hex_string) 64 zeros
</pre>

```php
NanoTools::empty32;
```

### bin_arr2str()
> convert binary array to binary string
<pre>
Arguments:
[
    (int) 0-255,
    ...
]
</pre>
<pre>
Return:
(bin_string) string
</pre>
```php
NanoTools::bin_arr2str( [0-255,...] );
```

### bin_str2arr()
> convert binary string to binary array
<pre>
Arguments:
(bin_string) string
</pre>
<pre>
Return:
[
    (int) 0-255,
    ...
]
</pre>
```php
NanoTools::bin_str2arr( 'string' );
```

### str_hex2dec()
> convert hexadecimal string to decimal string, necessary for integers > PHP_INT_MAX
<pre>
Arguments:
(hex_string) string
</pre>
<pre>
Return:
(dec_string) string
</pre>
```php
NanoTools::str_hex2dec( 'string' );
```

### str_dec2hex()
> convert decimal string to hexadecimal string, necessary for integers > PHP_INT_MAX
<pre>
Arguments:
(dec_string) string
</pre>
<pre>
Return:
(hex_string) string
</pre>
```php
NanoTools::str_dec2hex( 'string' );
```

### den2raw()
> convert denomination amount to raw amount
<pre>
Arguments:
(float/string) amount,
(string)       denomination
</pre>
<pre>
Return:
(bool/string) false if fails, raw amount if ok
</pre>

```php
NanoTools::den2raw( 'amount', 'denomination' );
```

### raw2den()
> convert raw amount to denomination amount
<pre>
Arguments:
(string) amount,
(string) denomination
</pre>
<pre>
Return:
(bool/string) false if fails, denomination amount if ok
</pre>

```php
NanoTools::raw2den( 'amount', 'denomination' );
```

### den2den()
> convert amount from a denomination to another
<pre>
Arguments:
(float/string) amount,
(string)       denomination_from,
(string)       denomination_to
</pre>
<pre>
Return:
(bool/string) false if fails, denomination amount if ok
</pre>

```php
NanoTools::den2den( 'amount', 'denomination_from', 'denomination_to' );
```

### account2public()
> get public key from account / validate account

| ℹ️ Install [php-blake2](https://github.com/strawbrary/php-blake2) for higher performances |
|---|
<pre>
Arguments:
(string) account_id
(bool)   get_public_key (default true, on)
</pre>
<pre>
Return:
(bool/hex_string) false if invalid account, public_key or true if valid
</pre>

```php
NanoTools::account2public( 'account_id' );
```
Get only true if valid account
```php
NanoTools::account2public( 'account_id', false );
```

### public2account()
> get account from public key

| ℹ️ Install [php-blake2](https://github.com/strawbrary/php-blake2) for higher performances |
|---|
<pre>
Arguments:
(hex_string) public_key
</pre>
<pre>
Return:
(bool/string) false if invalid public key, account_id if valid
</pre>

```php
NanoTools::public2account( 'public_key' );
```

### private2public()
> get public key from private key
<pre>
Arguments:
(hex_string) private_key
</pre>
<pre>
Return:
(bool/hex_string) false if invalid private key, public_key if valid
</pre>

```php
NanoTools::private2public( 'private_key' );
```

### keys()
> get random private and public keys / get seed (private key)
<pre>
Arguments:
(bool) get_account (default false, off)
</pre>
<pre>
Return:
[
    (hex_string) private_key,
    (hex_string) public_key,
    (string)     account_id
]
</pre>

```php
NanoTools::keys();
```

Include account

```php
NanoTools::keys( true );
```

### seed2keys()
> get private and public keys from seed
<pre>
Arguments:
(hex_string) seed
(int)        index
(bool)       get_account (default false, off)
</pre>
<pre>
Return:
(bool/array) false if fails, array if ok
[
    (hex_string) private_key,
    (hex_string) public_key,
    (string)     account_id
]
</pre>

```php
NanoTools::seed2keys( 'seed', index );
```

Include account

```php
NanoTools::seed2keys( 'seed', index, true );
```

### BIP39_mnem2seed()
> (BIP39) get seed from 24 mnemonic words
<pre>
Arguments:
(array) 24 BIP39 mnemonic words
</pre>
<pre>
Return:
(bool/hex_string) false if fails, seed if ok
</pre>

```php
NanoTools::BIP39_mnem2seed( [words] );
```

### BIP39_seed2mnem()
> (BIP39) get 24 mnemonic words from seed
<pre>
Arguments:
(hex_string) seed
</pre>
<pre>
Return:
(bool/array) false if fails, array of 24 BIP39 mnemonic words if ok
</pre>

```php
NanoTools::BIP39_seed2mnem( 'seed' );
```

### block_id()
> get block_id (hash)
<pre>
Arguments:
[
    (hex_string) preamble,
    (hex_string) owner public_key,
    (hex_string) previous block_id,
    (hex_string) representative public_key,
    (hex_string) balance,
    (hex_string) link
]
</pre>
<pre>
Return:
(bool/hex_string) false if fails, block_id if ok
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
(bool/hex_string) false if fails, signature if ok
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
(bool/string) false if invalid signature, proof if valid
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
(bool/hex_string) false if fails, work if ok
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
(bool) true if valid work, false if invalid
</pre>

```php
NanoTools::work_validate( 'hash', 'work', 'difficulty' );
```