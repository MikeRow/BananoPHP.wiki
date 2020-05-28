| ⚠️ Before using nco you need to configure ncm on each node you want to monitor |
|---|

| ℹ️ nco doesn't need to be installed on a machine that runs a node |
|---|

<br/>

## Index

[**First steps**](#first-steps)

[**config.json**](#configjson)

- [nano](#nano)
- [wait](#wait)
- [timezone](#timezone)
- [format](#format)

[**nodes.json**](#nodesjson)

- [hostname](#hostname)
- [username](#username)
- [password](#password)
- [key_path](#key_path)
- [auth_type](#auth_type)
- [ncm_path](#ncm_path)

<br/>

## First steps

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
nano path/to/php4nano/../nco/config.json
```

Edit nodes.json with you own parameters
```
nano path/to/php4nano/../nco/nodes.json
```

<br/>

## config.json

### nano

##### - denomination

> (string) default Nano input/output denomination <br/>
> accepted: unano, mnano, nano, knano, Mnano, NANO, Gnano

##### - decimals

> (int) decimals to display for Nano amounts (-1 for no limit)

### wait
> (int) waiting between each data refresh in milliseconds <br/>

### timezone

> (string) timezone for displaying dates <br/>
> accepted: https://www.php.net/manual/en/timezones.php

### format

##### - timestamp

> (string) timestamp format for displaying dates <br/>
> accepted: https://www.php.net/manual/en/function.date.php

##### - decimal

> (string) character used to divide the decimal part of a number

##### - thousand

> (string) character used to divide every thousand part of a number

<br/>

## nodes.json

| ℹ️ Authentication to the nodes occurs through SSH |
|---|

##### - hostname
> (string) target address

##### - username
> (string) login username

##### - password
> (string) login password

##### - key_path
> (string) path to local private key file

##### - auth_type
> (string) accepted: password, key, protected-key

##### - ncm_path
> (string) path to remote ncm.php script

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
        "hostname": "mybelovednanonode.com",
        "username": "nano",
        "password": "DoOneThingAndDoItWell",
        "key_path": "C:/Users/mikerow/ssh/node3-protected",
        "auth_type": "protected-key",
        "ncm_path": "/home/nano/php4nano/ncm/ncm.php"
    }
}
```