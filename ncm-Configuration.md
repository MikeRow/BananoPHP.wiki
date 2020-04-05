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

### nano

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

### log

##### save

enable/disable log saving

##### privacy

enable/disable logging for sensitive information

##### expiration

days for which a daily log is kept (0 for no limit)

### timezone

timezone for displaying dates, supported: https://www.php.net/manual/en/timezones.php