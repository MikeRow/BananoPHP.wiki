> ⚠️ NanoRPCExt works only with RPC API `v1`

<br/>

Additional functions for NanoRPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setSSL()](#setSSL)
- [unsetSSL()](#unsetSSL)
- [setBasicAuth()](#setBasicAuth)
- [unsetAuth()](#unsetAuth)

[**Usage**](#usage)

- [__call()](#__call)
- [wallet_sweep()](#wallet_sweep)
- [wallet_send()](#wallet_send)
- [wallet_weight()](#wallet_weight)

[**Properties**](#properties)

- [response](#response)
- [responseRaw](#responseraw)
- [status](#status)
- [error](#error)

<br/>

## Configuration

```php
require 'path/to/vendor/autoload.php';
```

### __construct()
> initialize NanoRPCExt object
<pre>
Arguments:
(string)     $hostname , default 'localhost'
(int)        $port     , default 7076
(string)     $url      , default null
</pre>

```php
$nanorpcext = new php4nano\NanoRPCExt($hostname, $port, $url);
```

### setSSL()
> https://github.com/mikerow/php4nano/wiki/NanoRPC#setssl

### unsetSSL()
> https://github.com/mikerow/php4nano/wiki/NanoRPC#unsetssl

### setBasicAuth()
> https://github.com/mikerow/php4nano/wiki/NanoRPC#setbasicauth

### unsetAuth()
> https://github.com/mikerow/php4nano/wiki/NanoRPC#unsetauth

<br/>

## Usage

### __call()
> https://github.com/mikerow/php4nano/wiki/NanoRPC#__call

### wallet_sweep()
> send all funds from wallet to destination
<pre>
Arguments:
[
    'wallet'      => (hex_string) $wallet
    'destination' => (string)     $destination
    'sort'        => (string)     $sort        , 'desc'|'asc'|'list' default 'list'
]
</pre>
<pre>
Return:
[
    'balances' =>
    [
        (string) source account =>
        [
            'block'  => (hex_string) source block_id
            'amount' => (string)     sent amount
        ]
        ...
    ]
]
</pre>

```php
$nanorpcext->wallet_sweep(['wallet' => $wallet, 'destination' => $destination, 'sort' => $sort]);
```

### wallet_send()
> send amount from wallet to destination
<pre>
Arguments:
[
    'wallet'      => (hex_string) $wallet
    'destination' => (string)     $destination
    'amount'      => (string)     $sending_amount
    'sort'        => (string)     $sort           , 'desc'|'asc'|'list' default 'list'
]
</pre>
<pre>
Return:
[
    'balances' =>
    [
        (string) source account =>
        [
            'block'  => (hex_string) source block_id
            'amount' => (string)     sent amount
        ]
        ...
    ]
]
</pre>

```php
$nanorpcext->wallet_send(['wallet' => $wallet, 'destination' => $destination, 'amount' => $sending_amount, 'sort' => $sort]);
```

### wallet_weight()
> get weight of wallet and of every its accounts
<pre>
Arguments:
[
    'wallet' => (hex_string) $wallet
    'sort'   => (string)     $sort   , 'desc'|'asc'|'list' default 'list'
]
</pre>
<pre>
Return:
[
    'weight'  => (string) wallet weight
    'weights' =>
    [
        (string) wallet account => (string) wallet account weight
        ...
    ]
]
</pre>

```php
$nanorpcext->wallet_weight(['wallet' => $wallet, 'sort' => $sort]);
```

<br/>

## Properties

### response
> https://github.com/mikerow/php4nano/wiki/NanoRPC#response

### responseRaw
> https://github.com/mikerow/php4nano/wiki/NanoRPC#responseraw

### status
> https://github.com/mikerow/php4nano/wiki/NanoRPC#status

### error
> https://github.com/mikerow/php4nano/wiki/NanoRPC#error