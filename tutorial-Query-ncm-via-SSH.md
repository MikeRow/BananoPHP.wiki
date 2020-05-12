## Introduction

ncm main purpose is to facilitate the node management, but it can also be used as a gateway between your scripts and the remote node

A good start is using [phpseclib](https://github.com/phpseclib/phpseclib) repository, it helps.

Once you have setup it properly, create a custom function like that

```php
function ncmCall( &$ssh, string $ncm_path, string $command, array $arguments = [], string $flags = '', string $callerID = 'remote-script' )
{
	if( $flags != '' ) $flags .= ',';
		
	$flags .= 'json_in,json_out,no_confirm';
	$return = $ssh->exec( "php $ncm_path $command '" . json_encode( $arguments ) . "' flags=$flags callerID=$callerID" . PHP_EOL );
		
	return json_decode( $return, true );
}
```

Some flags like json_in, json_out, no_confirm are set as default due to the nature of the custom function

Then call the function to query the node as you wish

## Example

### Get account details

```php
$arguments =
[
	'account' => 'nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3'
];

$ncmCall = ncmCall( $ssh, $ncm_path, 'account_info', $arguments, 'raw_in,raw_out', 'remote-script' );

print_r( $ncmCall );
```

### Get general node informations

```php
$ncmCall = ncmCall( $ssh, $ncm_path, 'status', [], 'raw_in,raw_out', 'remote-script' );

print_r( $ncmCall );
```