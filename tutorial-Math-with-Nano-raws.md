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
// Return '3000000000000000000000000000000000000' 3 NANO
echo gmp_strval(gmp_add($raw1, $raw2));
```

### Subtraction

```php
// Return '1000000000000000000000000000000000000' 1 NANO
echo gmp_strval(gmp_sub($raw1, $raw2)); 
```

### Multiplication

```php
// Return '10000000000000000000000000000000000000' 10 NANO
echo gmp_strval(gmp_mul($raw1, '5')); 
```

### Division

```php
// Return '1000000000000000000000000000000000000' 1 NANO
echo gmp_strval(gmp_div($raw1, '2')); 
```

### Comparision

```php
// Return 1
echo gmp_cmp($raw1, $raw2);

// Return -1
echo gmp_cmp($raw2, $raw1);

// Return 0
echo gmp_cmp($raw1, $raw3);
```