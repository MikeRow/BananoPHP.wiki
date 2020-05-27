## Index

[**Flags**](#flags)

- [raw_in](#raw_in)
- [raw_out](#raw_out)
- [json_in](#json_in)
- [json_out](#json_out)
- [call](#call)
- [cli](#cli)
- [all_decimals](#all_decimals)
- [no_confirm](#no_confirm)
- [no_log](#no_log)

[**Caller Identification**](#caller-identfication)

<br/>

## Flags

Multiple flags must be combined in the same argument
			
```
ncm wallet_info '{"wallet":"wallet_id/tag"}' flags=raw_in,raw_out,json_in,json_out,call,no_confirm,no_log
```

<br/>

### raw_in
> skip any input elaboration: tags, non-nano-raw amounts

```
ncm wallet_info wallet=wallet_id flags=raw_in
```

### raw_out
> skip any output elaboration: tags, non-nano-raw amounts, reading improvements

```
ncm wallet_info wallet=wallet_id/tag flags=raw_out
```

### json_in
> input arguments are taken as json

```
ncm wallet_info '{"wallet":"wallet_id/tag"}' flags=json_in
```

### json_out
> output is provided as json

```
ncm wallet_info wallet=wallet_id/tag flags=json_out
```

### call
> direct call to defined node connection (bypasses any ncm call override)

```
ncm account_key account=account_id/tag flags=call
```

### cli
> direct call to CLI interface (bypasses any ncm call override)

```
ncm account_key account=account_id/tag flags=cli
```

### all_decimals
> don't crop decimals when printing Nano amounts

```
ncm wallet_info wallet=wallet_id/tag flags=all_decimals
```

### no_confirm
> don't input confirmations: sending amounts, etc.

```
ncm send wallet=wallet_id/tag source=account_id/tag destination=account_id/tag amount=5 id=uniqid flags=no_confirm
```

### no_log
> don't save log regardless of what is set in config.json

```
ncm wallet_info wallet=wallet_id/tag flags=no_log
```

<br/>

## Caller Identification

### callerID

> track the executioner, actually it appears only in logs

```
ncm wallet_info wallet=wallet_id/tag callerID=linux-server
```

If not specified, it's set to 'default' value

```
ncm wallet_info wallet=wallet_id/tag
```