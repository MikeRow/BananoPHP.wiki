## Introduction

Nano uses huge integers to represent even tiny value, for example
<pre>
1 NANO = 1Mnano = 1,000,000 nano = 10^30 raw
</pre>
PHP doesn't support mathematical operations with such huge integers, therefore you need an alternative

GNU Multiple Precision (GMP) is a pre-installed PHP extension that fits the work

## Examples

```php
$raw1 = '2000000000000000000000000000000000000'; // 2 NANO
$raw2 = '1000000000000000000000000000000000000'; // 1 NANO
$raw3 = '2000000000000000000000000000000000000'; // 2 NANO
```

### Sum

```php
echo gmp_strval( gmp_add( $raw1, $raw2 ) );
```

### Subtraction

```php
echo gmp_strval( gmp_sub( $raw1, $raw2 ) );
```php

### Multiplication

```php
echo gmp_strval( gmp_sub( $raw1, '5' ) );
```

### Division

```php
echo gmp_strval( gmp_sub( $raw1, '2' ) );
```

### Comparision

```php
echo gmp_cmp( $raw1, $raw2 );
```