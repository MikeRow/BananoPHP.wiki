## Index

[**Input modes**](#input-modes)

- [array](#array)
- [amount](#amount)

[**ncm dedicated**](#ncm-dedicated)

- [status](#status)
- [monitor](#monitor)
- [account_info](#account_info)
- [blockchain](#blockchain)
- [block_count](#block_count)
- [delegators](#delegators)
- [representatives](#representatives)
- [representatives_online](#representatives_online)
- [ticker](#ticker)
- [tags](#tags)
- [tag_add](#tag_add)
- [tag_edit](#tag_edit)
- [tag_remove](#tag_remove)
- [tags3](#tags3)
- [tags3_update](#tags3_update)
- [version](#version)
- [wallet_info](#wallet_info)
- [wallet_list](#wallet_list)
- [wallet_weight](#wallet_weight)

[**Node call**](#Node-call)

[**Node extension call**](#Node-extension-call)

<br/>

## Input modes

### Array

Array input is given by separating its elements with comma

```
ncm accounts_balances accounts=account1_id/tag,account2_id/tag,account3_id/tag
```

### Amount

Amount, balance, weight, etc. input is given in 4 different ways

- default Nano denomination in `config.json`

```
ncm send wallet=wallet_id/tag source=account_id/tag destination=account_id/tag id=uniqid amount=5
```

- in-line Nano denomination

```
ncm send wallet=wallet_id/tag source=account_id/tag destination=account_id/tag id=uniqid amount=5-knano
```

- raw Nano amount

```
ncm send wallet=wallet_id/tag source=account_id/tag destination=account_id/tag id=uniqid amount=5-raw
```

- in ticker value, if ticker is enabled in config.json

```
ncm send wallet=wallet_id/tag source=account_id/tag destination=account_id/tag id=uniqid amount=5-USD
```

<br/>

## ncm dedicated

### status
> print node summary informations

```
ncm status
```

### monitor
> print node summary informations in real-time

```
ncm monitor
```

### account_info
> print account info (override regular call)
<pre>
Arguments:
account = account_id/tag
</pre>

```
ncm account_info account=account_id/tag
```

### blockchain
> print blockchain summary

```
ncm blockchain
```

### block_count
> print block count (override regular call)
<pre>
Arguments:
block3 = bool , default false
</pre>

```
ncm block_count
```
Get third-party block count from mynano.ninja
```
ncm block_count block3=true
```

### delegators
> print account's delegators summary (override regular call)
<pre>
Arguments:
account       = account_id/tag
limit         = int            , default 0
percent_limit = float          , default 100
balance_min   = float          , default 0
balance_max   = float          , default available supply
sort          = asc/desc       , default desc
</pre>

```
ncm delegators account=account_id/tag limit=100 balance_min=10000 balance_max=200000
```

### representatives
> print representatives and their weight (override regular call)
<pre>
Arguments:
limit         = int   , default 0
percent_limit = float , default 100
weight_min    = float , default 0
weight_max    = float , default available supply
</pre>

```
ncm representatives limit=100 weight_min=10000 weight_max=200000
```

### representatives_online
> print online representatives (override regular call)
<pre>
Arguments:
limit         = int      , default 0
percent_limit = float    , default 100
weight_min    = float    , default 0
weight_max    = float    , default available supply
sort          = asc/desc , default desc
</pre>

```
ncm representatives_online limit=100 weight_min=10000 weight_max=200000
```

### ticker
> print latest NANO price compared to favourite vs currencies (if ticker enabled)
<pre>
Arguments:
amount = float , default 1
</pre>

```
ncm ticker amount=5
```
```
ncm ticker amount=5.5-USD
```

### ticker_update
> update ticker.json

```
ncm ticker_update
```

### tags
> print tags.json

```
ncm tags
```

### tag_add
> add tag
<pre>
Arguments:
cat   = wallet/account/block
tag   = tag
value = wallet_id/account_id/block_id
</pre>

```
ncm tag_add cat=account tag=test value=account_id
```

### tag_edit
> edit tag
<pre>
Arguments:
cat   = wallet/account/block
tag   = tag
value = wallet_id/account_id/block_id
</pre>

```
ncm tag_edit cat=account tag=test value=account_id
```

### tag_remove
> remove tag
<pre>
Arguments:
cat = wallet/account/block
tag = tag
</pre>

```
ncm tag_remove cat=account tag=test
```

### tags3
> print tags3.json (if tags3 enabled)

```
ncm tags3
```

### tags3_update
> update tags3.json

```
ncm tags3_update
```

### version
> print Nano node version (override regular call)
<pre>
Arguments:
updates = bool , default false
</pre>

```
ncm version
```
Get updates info from github.com
```
ncm version updates=true
```

### wallet_info
> print wallet summary (override regular call)
<pre>
Arguments:
wallet = wallet_id/tag
</pre>

```
ncm wallet_info wallet=wallet_id/tag
```

### wallet_list
> print all wallets summary

```
ncm wallet_list
```

### wallet_weight
> print wallet weight (override regular extension call)
<pre>
Arguments:
wallet = wallet_id/tag
</pre>

```
ncm wallet_weight wallet=wallet_id/tag
```

<br/>

## Node call

Read full RPC documentation at https://docs.nano.org/commands/rpc-protocol/

```
ncm account_balance account=account_id/tag
```
```
ncm accounts_balances accounts=account_id/tag,account_id/tag,account_id/tag
```
```
ncm send wallet=id/tag source=id/tag destination=id/tag amount=5 id=uniqid (uniqid automatically generates a uniqid() string)
```

<br/>

## Node extension call

Read full extension call documentation at https://github.com/mikerow/php4nano/wiki/lib-NanoRPCExtension

```
ncm wallet_wipe wallet=wallet_id/tag destination=account_id/tag sort=desc
```
```
ncm wallet_send wallet=wallet_id/tag destination=account_id/tag amount=5 sort=desc
```
```
ncm wallet_send wallet=wallet_id/tag destination=account_id/tag amount=5-USD sort=desc (if ticker enabled)
```
```
ncm wallet_weight wallet=wallet_id/tag sort=desc
```