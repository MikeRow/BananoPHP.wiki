| :warning: Don't move nco folder outside php4nano one, it requires lib and lib3 in order to work |
|--------------------------------------------------------------------------|

| :warning: Before using nco you need to configure ncm on each node you want to monitor |
|---------------------------------------------------------------------------------------|

| :information_source: nco doesn't have to be installed on a machine that runs a node |
|---------------------------------------------------------------------------------------------|

## First steps

<br/>

Initialize nco

```
php path/to/php4nano/nco/nco.php init
```

Create a shortcut for nco.php in .bashrc

```
alias nco='php path/to/php4nano/nco/nco.php'
```

Edit config.json with you own parameters
```
php4nano/nco/data/config.json
```

Edit nodes.json with you own parameters
```
php4nano/nco/data/nodes.json
```

<br/>

## Details for config.json

### nano

##### denomination

> (string) default Nano input/output denomination <br/>
> accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano

##### decimals

> (int) decimals to display for each Nano amount

### delay

> (int) delay between each data refresh in milliseconds <br/>
> note: due to network or hardware slowness, you may experience an higher delay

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

<br/>

## Details for nodes.json

| :information_source: Authentication to the nodes occurs through the common SSH |
|--------------------------------------------------------------------------------|

#### hostname
> target address

#### username
> login username

#### password
> login password

#### key_path
> path to local private key file

#### auth_type
> accepted: password, key, protected-key

#### ncm_path
> path to remote ncm.php script

<br/>

Multiple nodes configuration example:

```json
{
    "node1-tag": {
        "hostname": "192.168.1.45",
        "username": "nano",
        "password": "",
        "key_path": "C:/Users/mikerow/ssh/node1",
        "auth_type": "key",
        "ncm_path": "/home/nano/php4nano/ncm/ncm.php"
    },
    "node2-tag": {
        "hostname": "192.168.1.95",
        "username": "nano",
        "password": "DoOneThingAndDoItWell",
        "key_path": "",
        "auth_type": "password",
        "ncm_path": "/home/nano/php4nano/ncm/ncm.php"
    },
    "node3-tag": {
        "hostname": "192.168.1.242",
        "username": "nano",
        "password": "DoOneThingAndDoItWell",
        "key_path": "C:/Users/mikerow/ssh/node3-protected",
        "auth_type": "protected-key",
        "ncm_path": "/home/nano/php4nano/ncm/ncm.php"
    }
}
```