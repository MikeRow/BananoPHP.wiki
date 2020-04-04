# Configuration

Include NanoRPC.php

```php
require_once 'PATH/php4nano/lib/NanoRPC.php';
```

Include NanoRPCExtension.php

```php
require_once 'PATH/php4nano/lib/NanoRPCExtension.php';
```

Initialize NanoRPCExtension object

```php
$nanorpc = new NanoRPCExtension( 'localhost', '7076' );
```

# Usage

## wallet_wipe
<pre>send all funds from wallet to destination account

Array:
wallet=id
destination=id
sort=asc/desc (default list)
</pre>

```php
$nanorpc->wallet_wipe(['wallet'=>'wallet_id','destination'=>'account_id','sort'=>'desc']); // Returns an array
```

## wallet_send
<pre>send raw amount from wallet to destination account

Array:
wallet=id
destination=id
amount=amount
sort=asc/desc (default list)
</pre>

```php
$nanorpc->wallet_send(['wallet'=>'wallet_id','destination'=>'account_id','amount'=>'5000000000000000000000000','sort'=>'desc']); // Returns an array
```

## wallet_weight
<pre>return raw weight of wallet and of every its account

Array:
wallet=id
sort=asc/desc (default list)
</pre>

```php
$nanorpc->wallet_weight(['wallet'=>'wallet_id','sort'=>'desc']); // Returns an array
```

This is an extension class, native RPC are still available