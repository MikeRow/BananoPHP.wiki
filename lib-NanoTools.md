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
amount,
denomination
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
amount,
denomination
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
amount,
denomination_from,
denomination_to
</pre>
<pre>
Return:
(string) denomination amount
</pre>

```php
NanoTools::den2den( '5', 'NANO', 'knano' );
```

### account_validate
> validate nano account

Requires php-blake2 extension (https://github.com/strawbrary/php-blake2) installed and enabled

<pre>
Arguments:
account_id
</pre>
<pre>
Return:
(bool) true if valid account, false if not
</pre>

```php
NanoTools::account_validate( 'account_id' );
```