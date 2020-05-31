Class extension with more functions for interfacing to Nano node RPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [SSL_set()](#ssl_set)
- [auth_set()](#auth_set)

[**Usage**](#usage)

- [__call()](#__call)
- [wallet_wipe()](#wallet_wipe)
- [wallet_send()](#wallet_send)
- [wallet_weight()](#wallet_weight)

<br/>

## Configuration

Include NanoRPCExtension.php

```php
require_once 'path/to/php4nano/lib/NanoRPCExtension.php';
```

### __construct()
> initialize NanoRPCExtension object
<pre>
Arguments:
(string)     hostname , default 'localhost'
(dec_string) port     , default '7076'
(string)     url      , default null
</pre>

```php
$nanorpc = new php4nano\lib\NanoRPCExtension\NanoRPCExtension( 'hostname', 'port', 'url' );
```

### SSL_set()
> set SSL connection 
<pre>
Arguments:
(string) path to certificate , default null
</pre>

```php
$nanorpc->SSL_set();
```
Using optional CA certificate
```php
$nanorpc->SSL_set( 'path/to/mycertificate.cert' );
```

### auth_set()
> set authentication
<pre>
Arguments:
(string) username
(string) password , default null
</pre>

```php
$nanorpc->auth_set( 'username' );
```
```php
$nanorpc->auth_set( 'username', 'password' );
```

<br/>

## Usage

### __call()
> https://github.com/mikerow/php4nano/wiki/lib-NanoRPC#__call

### wallet_wipe()
> send all funds from wallet_id to destination account_id
<pre>
Arguments:
[
    wallet      = (hex_string) wallet_id
    destination = (string)     account_id
    sort        = (string)     asc/desc/list , default 'list'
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
        ]
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_wipe( ['wallet'=>'wallet_id','destination'=>'account_id','sort'=>'desc'] );
```

### wallet_send()
> send raw amount from wallet_id to destination account_id
<pre>
Arguments:
[
    wallet      = (hex_string) wallet_id
    destination = (string)     account_id
    amount      = (string)     raw amount
    sort        = (string)     asc/desc/list , default 'list'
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
        ]
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_send( ['wallet'=>'wallet_id','destination'=>'account_id','amount'=>'5000000000000000000000000','sort'=>'desc'] );
```

### wallet_weight()
> return raw weight of wallet_id and of every its accounts
<pre>
Arguments:
[
    wallet = (hex_string) wallet_id
    sort   = (string)     asc/desc/list , default 'list'
]
</pre>
<pre>
Return:
[
    weight = (string) overall wallet raw weight
    weights =
    [
        account_id = (string) in-wallet account_id raw weight
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_weight( ['wallet'=>'wallet_id','sort'=>'desc'] );
```