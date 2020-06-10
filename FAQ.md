## Index

[**Why not use libsodium extension?**](#why-not-use-libsodium-extension)

<br/>

### Why not use libsodium extension?

There are two problems that prevent the use of this extension
- `sodium_crypto_sign_*` use SHA-2 instead Blake2
- `sodium_crypto_generichash_*` don't allow output smaller than 16 bytes