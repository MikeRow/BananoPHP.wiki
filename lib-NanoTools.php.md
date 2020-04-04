```
# Configuration

Include NanoTools.php

```php
require_once 'PATH/php4nano/lib/NanoTools.php';
```

# Usage

## den2raw
<pre>convert denomination amount to raw amount</pre>

```php
echo NanoTools::den2raw( 5, 'NANO' ); // Returns '5000000000000000000000000000000'
```

## raw2den
<pre>convert raw amount to denomination amount</pre>

```php
echo NanoTools::raw2den( '5000000000000000000000000000000', 'NANO' ); // Returns 5
```

## den2den
<pre>convert amount from a denomination to other</pre>

```php
echo NanoTools::den2den( '5', 'NANO', 'knano' ); // Returns 5000
```

## account_validate
<pre>validate nano account

Requires php-blake2 extension (https://github.com/strawbrary/php-blake2) installed and enabled
</pre>

```php
echo NanoTools::account_validate( 'account_id' ); // Returns true if valid
```