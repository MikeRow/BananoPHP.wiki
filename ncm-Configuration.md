Use PHP 7 or greater, php-curl and php-gmp

<br/>

Initialize ncm

```
php PATH/php4nano/ncm/ncm.php init
```

<br/>

Create a shortcut for ncm.php in .bashrc:

```
alias ncm='php PATH/php4nano/ncm/ncm.php'
```

<br/>

Edit php4nano/ncm/data/config.json with you own parameters

<br/>

## Details for config.json

### nano

##### denomination

> default Nano input/output denomination, accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano

##### node_file

> absolute path to nano_node

##### data_dir

> absolute path to Nano folder

##### connection

> type of connection used to call nano_node

##### rpc

> parameters used for HTTP/RPC connection

<br/>

### log

##### save

> enable/disable log saving

##### privacy

> enable/disable logging for sensitive information

##### expiration

> days for which a daily log is kept (0 for no limit)

<br/>

### timezone

> timezone for displaying dates, supported: https://www.php.net/manual/en/timezones.php

<br/>

### format

##### timestamp

> timestamp format for displaying dates, supported: https://www.php.net/manual/en/function.date.php

##### decimal

> character used to divide the decimal part of a number

##### thousand

> character used to divide every thousand part of a number

<br/>

### ticker

Tickers and prices are taken from coingecko.com

#### Operations prior to enabling:

Crontab (once every 20 minutes) and run:
```
php PATH/php4nano/ncm/ncm.php ticker_update
```

##### enable

> enable/disable ticker option

##### fav_vs_currencies

> favourite versus currencies

<br/>

### tags

Tags set by you will always take precedence over those of third-party

##### enable

> enable/disable displaying tags

##### separator

> character/s used for displaying a tag and its value

<br/>

### 3tags

Third-party tags are taken from mynano.ninja

#### Operations prior to enabling:

Crontab (once every 6 hours) and run:
```
php PATH/php4nano/ncm/ncm.php 3tags_update
```

##### enable

> enable/disable third-party tags