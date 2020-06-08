Additional functions for NanoRPC

Read detailed RPC documentation at https://docs.nano.org/commands/rpc-protocol/

<br/>

## Index

[**Data type**](#data-type)
- [sort](#sort)

[**Configuration**](#configuration)

- [__construct()](#__construct)
- [setSSL()](#setSSL)
- [unsetSSL()](#unsetSSL)
- [setBasicAuth()](#setBasicAuth)
- [unsetBasicAuth()](#unsetBasicAuth)

[**Usage**](#usage)

- [__call()](#__call)
- [wallet_sweep()](#wallet_sweep)
- [wallet_send()](#wallet_send)
- [wallet_weight()](#wallet_weight)

<br/>

## Data type

### sort
<pre>
'desc'/'asc'/'list'
</pre>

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

### unsetSSL()
> unset SSL connection 

```php
$nanorpc->unsetSSL();
```

### setBasicAuth()
> set basic authentication
<pre>
Arguments:
(string) $username
(string) $password , default null
</pre>

```php
$nanorpc->setBasicAuth($username);
```
```php
$nanorpc->setBasicAuth($username, $password);
```

### unsetBasicAuth()
> unset basic authentication
```php
$nanorpc->unsetBasicAuth();
```

<br/>

## Usage

### __call()
> https://github.com/mikerow/php4nano/wiki/lib-NanoRPC#__call

### wallet_sweep()
> send all funds from wallet to destination
<pre>
Arguments:
[
    'wallet'      => (hex_string) $wallet
    'destination' => (string)     $destination
    'sort'        => (sort)       $sort        , default 'list'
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
$nanorpc->wallet_sweep(['wallet' => $wallet, 'destination' => $destination, 'sort' => $sort]);
```

### wallet_send()
> send amount from wallet to destination
<pre>
Arguments:
[
    'wallet'      => (hex_string) $wallet
    'destination' => (string)     $destination
    'amount'      => (string)     $sending_amount
    'sort'        => (sort)       $sort           , default 'list'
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
$nanorpc->wallet_send(['wallet' => $wallet, 'destination' => $destination, 'amount' => $sending_amount, 'sort' => $sort]);
```

### wallet_weight()
> return weight of wallet and of every its accounts
<pre>
Arguments:
[
    'wallet' => (hex_string) $wallet
    'sort'   => (sort)       $sort   , default 'list'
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
$nanorpc->wallet_weight(['wallet' => $wallet, 'sort' => $sort]);
```