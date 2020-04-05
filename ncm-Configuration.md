# First steps

Initialize ncm

```
php PATH/php4nano/ncm/ncm.php init
```

Create a shortcut for ncm.php in .bashrc:

```
alias ncm='php PATH/php4nano/ncm/ncm.php'
```

Edit php4nano/ncm/data/config.json with you own parameters

# Details for config.json

## nano

##### denomination

default Nano input/output denomination, accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano

##### node_file

absolute path to nano_node

##### data_dir

absolute path to Nano folder

##### connection

type of connection used to call nano_node

##### rpc

parameters used for HTTP/RPC connection

## log

##### save

enable/disable log saving

##### privacy

enable/disable logging for sensitive information

##### expiration

days for which a daily log is kept (0 for no limit)

## timezone

timezone for displaying dates, supported: https://www.php.net/manual/en/timezones.php

## format

##### timestamp

timestamp format for displaying dates, supported: https://www.php.net/manual/en/function.date.php

##### decimal

character used to divide the decimal part of a number

##### thousand

character used to divide every thousand part of a number

## ticker

<span style="text-decoration:underline">Tickers and prices are taken from coingecko.com</span>

Before enabling the ticker option, crontab 'php PATH/php4nano/ncm/ncm.php ticker_update' (I suggest execution every 20 minutes)

Also, initialize it by executing it manually the first time

***

##### enable

enable/disable ticker option

##### fav_vs_currencies

favourite versus currencies

## tags

Tags set by you will always take precedence over those of third-party

***

##### enable

enable/disable displaying tags

##### separator

character/s used for displaying a tag and its value

## 3tags

<span style="text-decoration:underline">Third-party tags are taken from mynano.ninja</span>

Enable 3tags option and run 'php PATH/php4nano/ncm/ncm.php 3tags_update' to populate third-party tags

You may crontab it to keep it updated

##### enable

enable/disable third-party tags