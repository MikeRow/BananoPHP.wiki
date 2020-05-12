## Introduction

When you project for Nano get bigger, it is common for it to integrate the ability to send or receive funds.

The safest and most complete solution is undoubtedly to lean on your own node... but how do you do it when you don't have the possibility or the desire to manage one?

Luckily someone thought about it and the solution is called Pippin!

Pippin is basically a light wallet developed in Python by Appditto, already known for Natrium. For more informations please read this [page](https://medium.com/banano/introducing-pippin-high-performance-production-ready-developer-wallet-for-banano-and-nano-ccc90437faa2)

But how to use it? It's easy, because the developers have integrated the exact same RPCs of the Nano node

## Examples

Setup [Pippin](https://github.com/appditto/pippin_nano_wallet)

Setup [NanoRPC](https://github.com/mikerow/php4nano/wiki/lib-NanoRPC) or [NanoRPCExtension](https://github.com/mikerow/php4nano/wiki/lib-NanoRPCExtension)

Then call Pippin like you would call Nano node RPCs

```php
$pippin = new php4nano\lib\NanoRPC\NanoRPC( 'pippin_hostname', 'pippin_port' );
$pippin->account_balance( ['account'=>'account_id'] );

$pippin->account_balance( ['account'=>'account_id'] );
$nanorpc->wallet_create();
```

Ovviamente Pippin non supporta tutte le chiamate del nodo Nano, invito quindi a prendere visione dettagliatamente della [documentazione](https://github.com/appditto/pippin_nano_wallet) prima di procedere