## Input modes

<br/>

Array input is given by separating its elements with comma

```
ncm accounts_balances accounts=account1_id/tag,account2_id/tag,account3_id/tag
```

<br/>

Amount, balance, weight, etc. input is given in 4 different ways

- default Nano denomination in config.json

```
ncm send wallet=id/tag source=id/tag destination=id/tag id=uniqid amount=5
```

- in-line Nano denomination

```
ncm send wallet=id/tag source=id/tag destination=id/tag id=uniqid amount=5-knano
```

- in ticker value, if ticker is enabled in config.json

```
ncm send wallet=id/tag source=id/tag destination=id/tag id=uniqid amount=5-USD
```

- raw Nano amount

```
ncm send wallet=id/tag source=id/tag destination=id/tag id=uniqid amount=5-raw
```

<br/>

## ncm dedicated

<br/>

### status
> print node summary informations

```
ncm status
```

<br/>

### account_info
> print account info (override regular call)
<pre>
Arguments:
account = account_id/tag
</pre>

```
ncm account_info account=account_id/tag
```

<br/>

### blockchain
> print blockchain informations
<pre>

```
ncm blockchain
```

<br/>

### block_count
> print block count (override regular call)
<pre>
Arguments:
sync = bool (default false, off) (third-party sync info are taken from mynano.ninja)
</pre>

```
ncm block_count
```
```
ncm block_count sync=true
```

<br/>

### delegators
> print account's delegators summary (override regular call)
<pre>
Arguments:
account = account_id/tag
limit = int (default 0, off)
percent_limit = float (default 100, off)
balance_min = float (default 0)
balance_max = float (default available supply)
sort = asc/desc (default desc)
</pre>

```
ncm delegators account=account_id/tag limit=100 balance_min=10000 balance_max=200000
```

<br/>

### representatives
> print representatives and their weight (override regular call)
<pre>
Arguments:
limit = int (default 0, off)
percent_limit = float (default 100, off)
weight_min = float (default 0)
weight_max = float (default available supply)
</pre>

```
ncm representatives limit=100 weight_min=10000 weight_max=200000
```

<br/>

### representatives_online
> print online representatives (override regular call)
<pre>
Arguments:
limit = int (default 0, off)
percent_limit = float (default 100, off)
weight_min = float (default 0)
weight_max = float (default available supply)
sort = asc/desc (default desc)
</pre>

```
ncm representatives_online limit=100 weight_min=10000 weight_max=200000
```

<br/>

### ticker
> print latest NANO price compared to favourite vs currencies (if ticker enabled)
<pre>
Arguments:
amount=float (default 1)
</pre>

```
ncm ticker amount=5
```
```
ncm ticker amount=5.5-USD
```

<br/>

### ticker_update
> update ticker.json

```
ncm ticker_update
```

<br/>

### tags
> print tags.json

```
ncm tags
```

<br/>

### tag_add
> add tag
<pre>
Arguments:
cat = wallet/account/block
tag = tag
value = wallet_id/account_id/block_id
</pre>

```
ncm tag_add cat=account tag=test value=account_id
```

<br/>

### tag_edit
> edit tag
<pre>
Arguments:
cat = wallet/account/block
tag = tag
value = wallet_id/account_id/block_id
</pre>

```
ncm tag_edit cat=account tag=test value=account_id
```

<br/>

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

<br/>

### tags3
> print tags3.json (if tags3 enabled)

```
ncm tags3
```

<br/>

### tags3_update
> update tags3.json

```
ncm tags3_update
```

<br/>

### version
> print node version (override regular call)
<pre>
Arguments:
updates = bool (default false, off) (updates info are taken from github.com)
</pre>

```
ncm version
```
```
ncm version updates=true
```

<br/>

### wallet_info
> print wallet summary (override regular call)
<pre>
Arguments:
wallet = wallet_id/tag
</pre>

```
ncm wallet_info wallet=wallet_id/tag
```

<br/>

### wallet_list
> print all wallets summary

```
ncm wallet_list
```

<br/>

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

<br/>

Read full RPC documentation at<br/>
https://docs.nano.org/commands/rpc-protocol/

<br/>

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

<br/>

Read full extension call documentation at<br/>
https://github.com/mikerow/php4nano/wiki/lib-NanoRPCExtension

<br/>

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