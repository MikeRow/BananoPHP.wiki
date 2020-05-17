## Introduction

Nano uses huge integers to represent even tiny value, for example
<pre>
1 NANO = 1 Mnano = 1,000,000 nano = 10^30 raw
</pre>
Since PHP doesn't support mathematical operations with such huge integers, you need an alternative

[GNU Multiple Precision](https://www.php.net/manual/en/book.gmp.php) (GMP) is a default PHP extension that fits the job

<br/>

## Examples

```php
$raw1 = '2000000000000000000000000000000000000'; // 2 NANO
$raw2 = '1000000000000000000000000000000000000'; // 1 NANO
$raw3 = '2000000000000000000000000000000000000'; // 2 NANO
```

### Sum

```php
echo gmp_strval( gmp_add( $raw1, $raw2 ) ); // '3000000000000000000000000000000000000' 3 NANO
```

### Subtraction

```php
echo gmp_strval( gmp_sub( $raw1, $raw2 ) ); // '1000000000000000000000000000000000000' 1 NANO
```

### Multiplication

```php
echo gmp_strval( gmp_sub( $raw1, '5' ) ); // '10000000000000000000000000000000000000' 10 NANO
```

### Division

```php
echo gmp_strval( gmp_sub( $raw1, '2' ) ); // '1000000000000000000000000000000000000' 1 NANO
```

### Comparision

```php
echo gmp_cmp( $raw1, $raw2 ); // 1
echo gmp_cmp( $raw2, $raw1 ); // -1
echo gmp_cmp( $raw1, $raw3 ); // 0
```