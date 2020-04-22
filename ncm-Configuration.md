| ⚠️  Don't move ncm folder outside php4nano one, it requires lib and lib3 in order to work |
|--------------------------------------------------------------------------|

| ⚠️  ncm have to be installed on the same machine that hosts a node |
|--------------------------------------------------------------------------|

## First steps

<br/>

Initialize ncm

```
php path/to/php4nano/ncm/ncm.php init
```

Create a shortcut for ncm.php in .bashrc

```
alias ncm='php path/to/php4nano/ncm/ncm.php'
```

Edit config.json with you own parameters
```
php4nano/ncm/data/config.json
```

<br/>

## Details for config.json

### nano

##### denomination

> (string) default Nano input/output denomination <br/>
> accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano

##### node_file

> (string) absolute path to nano_node

##### data_dir

> (string) absolute path to Nano folder

##### connection

> (string) type of connection used to call nano_node <br/>
> accepted: rpc

##### rpc

> parameters used for RPC connection

### log

##### save

> (bool) enable/disable log saving

##### privacy

> (bool) enable/disable logging for sensitive information

##### expiration

> (int) days for which a daily log is kept (0 for no limit)

### timezone

> (string) timezone for displaying dates <br/>
> accepted: https://www.php.net/manual/en/timezones.php

### format

##### timestamp

> (string) timestamp format for displaying dates <br/>
> accepted: https://www.php.net/manual/en/function.date.php

##### decimal

> (string) character used to divide the decimal part of a number

##### thousand

> (string) character used to divide every thousand part of a number

### ticker

|  ℹ️   Tickers and prices are taken from coingecko.com |
|---------------------------------------------------|

#### Operations prior to enabling:

Crontab (*/20 * * * *) and run:
```
php path/to/php4nano/ncm/ncm.php ticker_update callerID=crontab
```

##### enable

> (bool) enable/disable ticker option

##### fav_vs_currencies

> (string) favourite versus currencies ticker comma separated

### tags

|  ℹ️   Tags set by you will always take precedence over those of third-party |
|---------------------------------------------------|

##### enable

> (bool) enable/disable displaying tags

##### separator

> (string) character/s used for displaying a tag and its value

### tags3

|  ℹ️   Third-party tags are taken from mynano.ninja |
|---------------------------------------------------|

#### Operations prior to enabling:

Crontab (5 */6 * * *) and run:
```
php path/to/php4nano/ncm/ncm.php tags3_update callerID=crontab
```

##### enable

> (bool) enable/disable third-party tags