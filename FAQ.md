### Why not use php-sodium extension?

There are two problems that prevent the use of this extension
- `sodium_crypto_sign_*` use SHA-2 instead Blake2
- `sodium_crypto_generichash_*` doen't allow output smaller than 16 bytes