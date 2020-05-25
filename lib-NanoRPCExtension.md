## Configuration

Include NanoRPCExtension.php

```php
require_once 'path/to/php4nano/lib/NanoRPCExtension.php';
```

### __construct()
> initialize NanoRPCExtension object
<pre>
Arguments:
(string) hostname
(string) port
</pre>
<pre>
Return:
(bool) true
</pre>

```php
$nanorpc = new php4nano\lib\NanoRPCExtension\NanoRPCExtension( 'hostname', 'port' );
```

### SSL_set()
> setup a SSL connection 
<pre>
Arguments:
(string) path to certificate (default null)
</pre>
<pre>
Return:
(bool) true
</pre>
```php
$nanorpc->SSL_set();
```
Using optional CA certificate
```php
$nanorpc->SSL_set( 'path/to/mycertificate.cert' );
```

<br/>

## Usage

This is an extension class, native RPC calls are still available

```php
$nanorpc->account_balance( ['account'=>'account_id'] );
```

<br/>

### wallet_wipe()
> send all funds from wallet to destination account
<pre>
Arguments:
[
    wallet      = (hex_string) wallet_id,
    destination = (string)     account_id,
    sort        = (string)     asc/desc/list (default list)
]
</pre>
<pre>
Return:
[
    balances =
    [
        account_id = (string) source account_id
        [
            block  = (hex_string) source block
            amount = (string)     sent raw amount
        ],
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_wipe( ['wallet'=>'wallet_id','destination'=>'account_id','sort'=>'desc'] );
```

### wallet_send()
> send raw amount from wallet to destination account
<pre>
Arguments:
[
    wallet      = (hex_string) wallet_id,
    destination = (string)     account_id,
    amount      = (string)     raw amount,
    sort        = (string)     asc/desc/list (default list)
]
</pre>
<pre>
Return:
[
    balances =
    [
        account_id = (string) source account
        [
            block  = (hex_string) source block
            amount = (string)     sent raw amount
        ],
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_send( ['wallet'=>'wallet_id','destination'=>'account_id','amount'=>'5000000000000000000000000','sort'=>'desc'] );
```

### wallet_weight()
> return raw weight of wallet and of every its accounts
<pre>
Arguments:
[
    wallet = (hex_string) wallet_id,
    sort   = (string)     asc/desc/list (default list)
]
</pre>
<pre>
Return:
[
    weight = (string) overall wallet raw weight
    weights =
    [
        account_id = (string) in-wallet account_id raw weight,
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_weight( ['wallet'=>'wallet_id','sort'=>'desc'] );
```