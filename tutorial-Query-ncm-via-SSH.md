## Introduction

ncm main purpose is to facilitate the node management, but it can also be used as a gateway between your scripts and the remote node

Start by setup a SSH connection to the remote host using [phpseclib/phpseclib](https://github.com/phpseclib/phpseclib) repository

Then proceed to create a custom call function

<br/>

## Examples

### ncm call function

```php
function ncmCall(
    &$ssh,
    string $ncm_path,
    string $command,
    array $arguments = [],
    string $flags = '',
    string $callerID = 'remote-script'
)
{
    if ($flags != '') $flags .= ',';
		
    $flags .= 'json_in,json_out,no_confirm';
    $return = $ssh->exec(
        "php $ncm_path $command '" . 
        json_encode( $arguments ) .
        "' flags=$flags callerID=$callerID" . 
        PHP_EOL
    );
		
    return json_decode($return, true);
}
```

Then query the node as you wish

### Get account details

```php
$arguments = [
    'account' => 'nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3'
];

$ncmCall = ncmCall(
    $ssh,
    $ncm_path,
    'account_info',
    $arguments,
    'raw_in,raw_out',
    'remote-script'
);

print_r($ncmCall);
```

### Get general node informations

```php
$ncmCall = ncmCall(
    $ssh,
    $ncm_path,
    'status',
    [],
    'raw_in,
    raw_out',
    'remote-script'
);

print_r($ncmCall);
```