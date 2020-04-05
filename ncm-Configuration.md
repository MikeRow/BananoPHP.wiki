# Fist steps

Initialize ncm

```
php PATH/php4nano/ncm/ncm.php init
```

Create a shortcut for ncm.php in .bashrc:

```
alias ncm='php PATH/php4nano/ncm/ncm.php'
```

Edit php4nano/ncm/data/config.json with you own parameters

## Details for config.json

## nano

##### denomination

_default Nano input/output denomination, accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano_

##### node_file

_absolute path to nano_node_

##### data_dir

_absolute path to Nano folder_

##### connection

_type of connection used to call nano_node_

##### rpc

_parameters used for HTTP/RPC connection_

## log

##### save

_enable/disable log saving_

##### privacy

_enable/disable logging for sensitive information_

##### expiration

_days for which a daily log is kept (0 for no limit)_

## timezone

_timezone for displaying dates, supported: https://www.php.net/manual/en/timezones.php_

## format

##### timestamp

_timestamp format for displaying dates, supported: https://www.php.net/manual/en/function.date.php_

##### decimal

_character used to divide the decimal part of a number_

##### thousand

_character used to divide every thousand part of a number_

## ticker

Tickers and prices are taken from coingecko.com

Before enabling the ticker option, crontab 'php PATH/php4nano/ncm/ncm.php ticker_update' (I suggest execution every 20 minutes)

Also, initialize it by executing it manually the first time

##### enable

_enable/disable ticker option_

##### fav_vs_currencies

_favourite versus currencies_

## tags

Tags set by you will always take precedence over those of third-party

##### enable

_enable/disable displaying tags_

##### separator

_character/s used for displaying a tag and its value_

## 3tags

Third-party tags are taken from mynano.ninja

##### enable

_enable/disable third-party tags_