Class for interfacing to Nano node RPC additional functions

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Data type**](#data-type)
- [**sort**](#sort)

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setSSL()](#setSSL)
- [setAuth()](#setAuth)

[**Usage**](#usage)

- [__call()](#__call)
- [wallet_wipe()](#wallet_wipe)
- [wallet_send()](#wallet_send)
- [wallet_weight()](#wallet_weight)

<br/>

## Data type

### sort
<pre>
'desc' / 'asc' / 'list'
</pre>

<br/>

## Configuration

Include NanoRPCExt.php

```php
require_once 'path/to/php4nano/lib/NanoRPCExt.php';
```

### __construct()
> initialize NanoRPCExt object
<pre>
Arguments:
(string)     $hostname , default 'localhost'
(dec_string) $port     , default '7076'
(string)     $url      , default null
</pre>

```php
$nanorpc = new php4nano\NanoRPCExt($hostname, $port, $url);
```

### setSSL()
> set SSL connection 
<pre>
Arguments:
(string) $path_to_certificate , default null
</pre>

```php
$nanorpc->setSSL();
```
Using optional CA certificate
```php
$nanorpc->setSSL($path_to_certificate);
```

### setAuth()
> set authentication
<pre>
Arguments:
(string) $username
(string) $password , default null
</pre>

```php
$nanorpc->setAuth($username);
```
```php
$nanorpc->setAuth($username, $password);
```
<br/>

## Usage

### __call()
> https://github.com/mikerow/php4nano/wiki/lib-NanoRPC#__call

### wallet_wipe()
> send all funds from wallet to destination account
<pre>
Arguments:
[
    'wallet'      => (hex_string) $wallet
    'destination' => (string)     $account
    'sort'        => (string)     $sort: 'asc'/'desc' , default 'list'
]
</pre>
<pre>
Return:
[
    'balances' =>
    [
        (string) source account =>
        [
            'block'  => (hex_string) source block
            'amount' => (string)     sent raw amount
        ]
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_wipe(['wallet' => $wallet, 'destination' => $account, 'sort' => $sort]);
```

### wallet_send()
> send raw amount from wallet to destination account
<pre>
Arguments:
[
    'wallet'      => (hex_string) wallet
    'destination' => (string)     account
    'amount'      => (string)     raw amount
    'sort'        => (string)     asc/desc/list , default 'list'
]
</pre>
<pre>
Return:
[
    'balances' =>
    [
        (string) source account =>
        [
            'block'  => (hex_string) source block
            'amount' => (string)     sent raw amount
        ]
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_send(['wallet' => $wallet, 'destination' => $account, 'amount' => $amount, 'sort' => $sort]);
```

### wallet_weight()
> return raw weight of wallet and of every its accounts
<pre>
Arguments:
[
    'wallet' => (hex_string) wallet
    'sort'   => (string)     asc/desc/list , default 'list'
]
</pre>
<pre>
Return:
[
    'weight'  => (string) overall wallet raw weight
    'weights' =>
    [
        'account' => (string) in-wallet account raw weight
        ...
    ]
]
</pre>

```php
$nanorpc->wallet_weight(['wallet' => $wallet, 'sort' => $sort]);
```