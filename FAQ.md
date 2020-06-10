## Index

- [**How perform math operations with Nano raws?**](#how-perform-math-operations-with-nano-raws)
- [**Why not use libsodium extension?**](#why-not-use-libsodium-extension)

<br/>

### How perform math operations with Nano raws?

Nano uses huge integers to represent even tiny value, for example
<pre>
1 NANO = 1 Mnano = 1,000,000 nano = 10^30 raw
</pre>
Since PHP doesn't support mathematical operations with such huge integers, you need an alternative

[GNU Multiple Precision](https://www.php.net/manual/en/book.gmp.php) (GMP) is a default PHP extension that fits the job

### Why not use libsodium extension?

There are two problems that prevent the use of this extension
- `sodium_crypto_sign_*` use SHA-2 instead Blake2
- `sodium_crypto_generichash_*` don't allow output smaller than 16 bytes