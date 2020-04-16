## Configuration

<br/>

Include NanoRPC.php

```php
require_once 'path/to/php4nano/lib/NanoRPC.php';
```

<br/>

Include NanoRPCExtension.php

```php
require_once 'path/to/php4nano/lib/NanoRPCExtension.php';
```

<br/>

Initialize NanoRPCExtension object

```php
$nanorpc = new php4nano\lib\NanoRPCExtension\NanoRPCExtension( 'target', 'port' );
```

<br/>

If you wish to setup a SSL connection you can set an optional CA certificate or leave blank<br/>
This will set the protocol to HTTPS and some CURL flags
	
```php
$nanorpc->setSSL( 'path/to/mycertificate.cert' );
```

<br/>

## Usage

<br/>

This is an extension class, native RPC are still available

```php
$nanorpc->account_balance( ['account'=>'account_id'] );
```

<br/>

### wallet_wipe
> send all funds from wallet to destination account
<pre>
Arguments:
[
    wallet = wallet_id,
    destination = account_id,
    sort = asc/desc (default list)
]
</pre>
<pre>
Return:
[
    balances =
    [
         account_id = (source account)
         [
             block = block_id (source block)
             amount = amount (sent amount)
         ],
         ...
    ]
]

If an error occurs, an 'error' field is added
</pre>

```php
$nanorpc->wallet_wipe( ['wallet'=>'wallet_id','destination'=>'account_id','sort'=>'desc'] );
```

<br/>

### wallet_send
> send raw amount from wallet to destination account
<pre>
Arguments:
[
wallet = wallet_id,
destination = account_id,
amount = amount,
sort = asc/desc (default list)
]
</pre>
<pre>
Return:
[
    balances =
    [
         account_id = (source account)
         [
             block = block_id (source block)
             amount = amount (sent amount)
         ],
         ...
    ]
]

If an error occurs, an 'error' field is added
</pre>

```php
$nanorpc->wallet_send( ['wallet'=>'wallet_id','destination'=>'account_id','amount'=>'5000000000000000000000000','sort'=>'desc'] );
```

<br/>

### wallet_weight
> return raw weight of wallet and of every its account
<pre>
Arguments:
[
wallet = wallet_id,
sort = asc/desc (default list)
]
</pre>
<pre>
Return:
[
    weight = weight (overall wallet weight)
    weights =
    [
         account_id (in-wallet account) = weight (in-wallet account weight),
         ...
    ]
]

If an error occurs, an 'error' field is added
</pre>

```php
$nanorpc->wallet_weight( ['wallet'=>'wallet_id','sort'=>'desc'] );
```