## Introduction

When your project for Nano get bigger, it is common for it to integrate the ability to send or receive funds

The safest and most complete solution is undoubtedly to lean on your own node... but how do you do it when you don't have the possibility or the desire to manage one?

Luckily someone thought about it and the solution is called Pippin!

[Pippin](https://github.com/appditto/pippin_nano_wallet) is basically a light wallet (or external keys manager) developed in Python by Appditto, already known for Natrium. For more informations please read this [page](https://medium.com/banano/introducing-pippin-high-performance-production-ready-developer-wallet-for-banano-and-nano-ccc90437faa2)

But how to use it? It's easy, because the developers have integrated the exact same RPCs of the Nano node

## Examples

Call Pippin like you would call Nano node RPCs

### NanoRPC

Read [NanoRPC](https://github.com/mikerow/php4nano/wiki/lib-NanoRPC) documentation

```php
$pippin = new php4nano\lib\NanoRPC\NanoRPC( 'pippin_hostname', 'pippin_port' );

print_r( $pippin->account_balance( ['account'=>'account_id'] ) );
print_r( $pippin->wallet_create() );
```

### NanoRPCExtension

Read [NanoRPCExtension](https://github.com/mikerow/php4nano/wiki/lib-NanoRPCExtension) documentation

```php
$pippin = new php4nano\lib\NanoRPCExtension\NanoRPCExtension( 'pippin_hostname', 'pippin_port' );

print_r( $pippin->account_balance( ['account'=>'account_id'] ) );
print_r( $pippin->wallet_create() );
```
Obviously Pippin does not support all the calls of the Nano node, therefore I invite you to read the [documentation](https://github.com/appditto/pippin_nano_wallet) in detail before proceeding