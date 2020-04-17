**Setup ncm in every node you wish to monitor <br/>
[https://github.com/mikerow/php4nano/wiki/ncm-Configuration](https://github.com/mikerow/php4nano/wiki/ncm-Configuration)**

<br/>

Initialize nscm

```
php path/to/php4nano/nscm/nscm.php init
```

<br/>

Create a shortcut for nscm.php in .bashrc

```
alias nscm='php path/to/php4nano/nscm/nscm.php'
```

<br/>

Edit with you own parameters
```
php4nano/nscm/data/config.json
```

<br/>

Edit with you own parameters
```
php4nano/nscm/data/nodes.json
```

<br/>

## Details for config.json

<br/>

### nano

##### denomination

> (string) default Nano input/output denomination <br/>
> accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano

##### decimals

> (int) decimals to display for each Nano amount

<br/>

### delay

> (int) data updating time in seconds <br/>
> note: due to nano_node --wallet_list slowness, you may experience an higher delay

<br/>

### timezone

> (string) timezone for displaying dates <br/>
> accepted: https://www.php.net/manual/en/timezones.php

<br/>

### format

##### timestamp

> (string) timestamp format for displaying dates <br/>
> accepted: https://www.php.net/manual/en/function.date.php

##### decimal

> (string) character used to divide the decimal part of a number

##### thousand

> (string) character used to divide every thousand part of a number

<br/>

## Details for nodes.json

<br/>

Edit the first (default) entry with your node parameters and eventually add other nodes, example:

```json
{
    "node1-tag": {
        "hostname": "192.168.1.45",
        "username": "nano",
        "password": "",
        "key_path": "/home/nano/SSH/node1",
        "auth_type": "key",
        "ncm_path": "/home/nano/php4nano/ncm/ncm.php"
    },
    "node2-tag": {
        "hostname": "192.168.1.95",
        "username": "nano",
        "password": "DoOneThingAndDoitWell",
        "key_path": "",
        "auth_type": "pass",
        "ncm_path": "/home/nano/php4nano/ncm/ncm.php"
    }
}
```
</pre>