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

### den2raw
> convert denomination amount to raw amount
<pre>
Arguments:
(numeric/string) amount,
(string)         denomination
</pre>
<pre>
Return:
(string) raw amount
</pre>

```php
NanoTools::den2raw( 5, 'NANO' );
```

### raw2den
> convert raw amount to denomination amount
<pre>
Arguments:
(string) amount,
(string) denomination
</pre>
<pre>
Return:
(string) denomination amount
</pre>

```php
NanoTools::raw2den( '5000000000000000000000000000000', 'NANO' );
```

### den2den
> convert amount from a denomination to another
<pre>
Arguments:
(numeric/string) amount,
(string)         denomination_from,
(string)         denomination_to
</pre>
<pre>
Return:
(string) denomination amount
</pre>

```php
NanoTools::den2den( '5', 'NANO', 'knano' );
```

### account2public
> get public key from account, can be also used to validate an account
<pre>
Arguments:
(string) account_id
</pre>
<pre>
Return:
(bool/string) false if invalid account, public key if valid
</pre>

```php
NanoTools::account2public( 'account_id' );
```

### public2account
> get account from public key
<pre>
Arguments:
(string) public_key
</pre>
<pre>
Return:
(bool/string) false if invalid public key, account if valid
</pre>

```php
NanoTools::public2account( 'public_key' );
```

### private2public
> get public key from private key
<pre>
Arguments:
(string) private_key
</pre>
<pre>
Return:
(bool/string) false if invalid private key, public key if valid
</pre>

```php
NanoTools::private2public( 'private_key' );
```

### keys
> get random private and public keys
<pre>
Arguments:
(bool) get_account (default false, off)
</pre>
<pre>
Return:
[
    (string) private_key,
    (string) public_key,
    (string) account_id
]
</pre>

```php
NanoTools::keys();
```

Including account

```php
NanoTools::keys( true );
```

### seed
> get random seed
<pre>
Return:
(string) seed
</pre>

```php
NanoTools::seed();
```

### seed2keys
> get private and public keys from seed
<pre>
Arguments:
(string) seed
(int)    index
(bool)   get_account (default false, off)
</pre>
<pre>
Return:
[
    (string) private_key,
    (string) public_key,
    (string) account_id
]
</pre>

```php
NanoTools::seed2keys( 'seed', index );
```

Including account

```php
NanoTools::seed2keys( 'seed', index, true );
```

### sign
> sign message
<pre>
Arguments:
(string) private_key
(string) message
</pre>
<pre>
Return:
(string) signed message
</pre>

```php
NanoTools::sign( 'private_key', 'message' );
```

### sign_validate
> validate signature
<pre>
Arguments:
(string) message
(string) signature
(string) account_id
</pre>
<pre>
Return:
(bool/string) false if invalid signature, true or proof if valid
</pre>

```php
NanoTools::sign_validate( 'message', 'signature', 'account_id' );
```

### work_validate
> validate work
<pre>
Arguments:
(string) hash (hex)
(string) work (hex)
(string) difficulty (hex)
</pre>
<pre>
Return:
(bool) true if valid work, false if invalid
</pre>

```php
NanoTools::work_validate( 'hash', 'work', 'difficulty' );
```