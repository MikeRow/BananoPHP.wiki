## PHP version

PHP >= 7.2 (64bit)

## PHP extensions

### Required

- php-curl
- php-gmp
- php-mbstring
- php-openssl

### Recommended

- [php-blake2](https://github.com/strawbrary/php-blake2)

## Why not php-sodium?

There are two obstacles that prevent php-sodium from being used for Nano crypto functions
- sodium_crypto_generichash_* don't allow output smaller than 16 bytes
- sodium_crypto_sign_* use Ed25519 with SHA-2 (Nano uses Blake2 instead SHA-2)