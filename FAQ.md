### Why not use php-sodium extension?

There are two problems that prevent the use of this extension
- `sodium_crypto_sign_*` uses SHA-2 instead Blake2b
- `sodium_crypto_generichash_*` doesn't allow output smaller than 16 bytes